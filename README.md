# pj-templates

完全サーバレス構成のインフラ用 CloudFormation テンプレート。

| ファイル | 内容 |
|---|---|
| `0-s3-codebucket.yml` | Lambda Web Function のコード (.zip) 置き場 |
| `1-cognito-userpool.yml` | Cognito ユーザープール (OIDC 認証) |
| `2-dsql.yml` | API 用 Aurora DSQL と接続ポリシー・ロール |
| `3-lambda-webfuction-api.yml` | API (Express) の Web Function + CloudFront + OAC |
| `4-lambda-webfuction-bff.yml` | BFF (Next.js) の Web Function + CloudFront + OAC |
| `5-s3-spa.yml` | SPA (React) の S3 + CloudFront + OAC |

作成は番号順、削除は番号の逆順 (5 → 0) で行う。

## リージョン

- 0 から 5 のすべてのスタックを、**同じリージョン**に作成する。以下の例は `ap-northeast-1` (東京) を使う。別のリージョンを使う場合は、`--region` などの値を置き換える。
  - `Export` と `Fn::ImportValue` は、リージョン内でのみ参照できる (1 → 3、4 と、2 → 3)。
  - コードバケット (0) は、Web Function (3、4) と同じリージョンに作る必要がある。
  - Web Function、Aurora DSQL、Cognito が利用できるリージョンを、事前に確認する。
- CloudFront (3、4、5) はグローバルサービスで、リージョンに依存するのは S3 バケットだけ。
- **ACM 証明書だけは、スタックのリージョンに関わらず `us-east-1` で発行する**。CloudFront (3、4、5) と、Cognito のカスタムドメイン (1) の両方で必須。以下の例で `us-east-1` と書いてあるのは、この証明書だけ。

---

## 1. スタックの削除手順 (DeletionPolicy: Delete のバケットを空にする)

次のバケットは `DeletionPolicy: Delete` (または未指定で Delete 扱い) で、**中身が残っているとスタックの削除が `DELETE_FAILED` になる**。
SPA 用バケットとコードバケットはバージョニングが有効なので、`aws s3 rm --recursive` だけでは旧バージョンと削除マーカーが残る。バージョンも含めて空にする (以下の `empty_bucket` は、バージョニング無効のログバケットにもそのまま使える)。

| スタック | バケット (既定名) |
|---|---|
| 5-s3-spa | `bucket-app1-<AccountId>` / `bucket-app1-<AccountId>-logs` |
| 4-lambda-webfuction-bff | `bucket-logs-bff1-<AccountId>` |
| 3-lambda-webfuction-api | `bucket-logs-api1-<AccountId>` |
| 0-s3-codebucket | `bucket-code-<AccountId>` |

> **注意**: 以下は元に戻せない。バケット名を必ず確認してから実行する。
> コードバケットは、Web Function の Revision が参照するオブジェクトバージョンを削除するため、
> 先に 3 と 4 のスタックを削除してから空にする。

### 1-1. バケットを空にする関数

`jq` が必要。

```bash
empty_bucket() {
  local bucket="$1"
  echo "emptying s3://${bucket} (all versions and delete markers)"
  while : ; do
    local out
    out=$(aws s3api list-object-versions --bucket "$bucket" --max-items 1000 --output json \
      --query '{Objects: [Versions, DeleteMarkers][][].{Key: Key, VersionId: VersionId}}')
    if [ "$(echo "$out" | jq '(.Objects // []) | length')" = "0" ]; then
      break
    fi
    aws s3api delete-objects --bucket "$bucket" --delete "$out" > /dev/null
  done
}
```

### 1-2. 削除の流れ (例: SPA)

```bash
export AWS_DEFAULT_REGION=ap-northeast-1   # スタックを作成したリージョン
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# 1. バケットを空にする (SPA 本体とログ)
empty_bucket "bucket-app1-${ACCOUNT_ID}"
empty_bucket "bucket-app1-${ACCOUNT_ID}-logs"

# 2. スタックを削除する
aws cloudformation delete-stack --stack-name <5 のスタック名>
aws cloudformation wait stack-delete-complete --stack-name <5 のスタック名>
```

- 手順 2 が `DELETE_FAILED` になった場合は、削除の間に CloudFront / S3 のログが書き込まれた可能性が高い。
  もう一度 `empty_bucket` を実行してから、`delete-stack` を再実行する。
- 4 (BFF) と 3 (API) は `bucket-logs-<AppName>-<AccountId>` を、0 は `bucket-code-<AccountId>` を同じ手順で空にする。

### 1-3. 削除順

1. `5-s3-spa` (SPA)
2. `4-lambda-webfuction-bff` (BFF)
3. `3-lambda-webfuction-api` (API)
4. `2-dsql` / `1-cognito-userpool` (他のスタックから参照されなくなってから)
5. `0-s3-codebucket` (コードバケット。最後)

---

## 2. SPA のデプロイとキャッシュ設定 (5-s3-spa.yml)

CloudFront は CachingOptimized を使い、オリジンの `Cache-Control` を尊重する (指定がなければ 24 時間キャッシュ)。
ファイルの種類ごとに、S3 へのアップロード時に `Cache-Control` を付ける。

| 対象 | Cache-Control | 理由 |
|---|---|---|
| `index.html` | `no-cache` | 毎回オリジンに再検証 (ETag による条件付き GET)。新しいデプロイが即時に反映される。 |
| ハッシュ付きファイル (`assets/*`) | `public, max-age=31536000, immutable` | 内容が変わるとファイル名が変わるため、長期間キャッシュしてよい。 |
| ハッシュなしの静的ファイル (`favicon.ico`, `robots.txt` など) | `public, max-age=3600` | 変更頻度が低く、1 時間程度の遅延は許容できる。 |

### デプロイコマンド例 (Vite のビルド出力 `dist/` の場合)

```bash
BUCKET=<5 の Output BucketName>
DIST_ID=<5 の Output DistributionId>

# 1. ハッシュ付きアセットを先に上げる (index.html は除外)
aws s3 sync dist/assets "s3://${BUCKET}/assets" \
  --cache-control "public,max-age=31536000,immutable"

# 2. その他の静的ファイル (index.html とアセット以外)
aws s3 sync dist "s3://${BUCKET}" \
  --exclude "assets/*" --exclude "index.html" \
  --cache-control "public,max-age=3600"

# 3. index.html を最後に上げる
aws s3 cp dist/index.html "s3://${BUCKET}/index.html" \
  --cache-control "no-cache" --content-type "text/html; charset=utf-8"

# 4. 即時に反映したい場合のみ (通常は不要)
aws cloudfront create-invalidation --distribution-id "${DIST_ID}" --paths "/index.html"
```

### 注意

- **`--delete` を付けない。** 旧バージョンの `index.html` を開いたままのブラウザは、旧ハッシュのファイルを要求する。
  すぐに消すと 404 になり、CloudFront の `CustomErrorResponses` により `index.html` (HTML) が JS として返って画面が壊れる。
  旧ファイルは数日残してから削除する。
- `index.html` は **必ず最後** に上げる。新しい `index.html` が参照するアセットが、先に揃っている状態にする。
- 存在しないパスは 403 / 404 → `/index.html` (200) に置き換わる (SPA のルーティング用)。
  存在しない JS / CSS も HTML で返るため、読み込みエラーの原因調査時に注意する。

---

## 3. スタック間の受け渡し

| 値 | 提供元 | 受け取り方 |
|---|---|---|
| Cognito の Issuer URL / JWKS URL | `1-cognito-userpool.yml` が Export (`<StackName>-IssuerURL`, `<StackName>-JwksURL`) | 3 と 4 が `Fn::ImportValue` で取得。パラメータ `CognitoStackName` に、1 のスタック名を指定する。 |
| DSQL のクラスタエンドポイント / 接続ポリシー ARN | `2-dsql.yml` が Export (`<StackName>-ClusterEndpoint`, `<StackName>-ConnectPolicyArn`) | 3 が `Fn::ImportValue` で取得。パラメータ `DSQLStackName` に、2 のスタック名を指定する。 |
| Cognito のクライアント ID | 1 の Output `UserPoolClientBFFId` | 3 と 4 のパラメータ `CognitoClientId` に手で渡す。 |
| Cognito のクライアントシークレット | 1 で作成 (Output には出さない) | 4 のパラメータ `CognitoClientSecret` に手で渡す。 |
| コードバケット名 | 0 の Output `BucketName` | 3 と 4 のパラメータ `CodeBucket`。 |

- クライアント ID は Export しない。`GenerateSecret` の変更などでクライアントが作り直されると、Export の値を更新できず、1 のスタック更新が失敗するため。
- Export されている値を参照するスタックがある間は、提供元のスタックを削除できない。削除は番号の逆順で行う (1 章)。
- クライアントシークレットの取得:
  ```bash
  aws cognito-idp describe-user-pool-client --user-pool-id <UserPoolId> --client-id <ClientId> \
    --query 'UserPoolClient.ClientSecret' --output text
  ```

---

## 4. アプリ実装・運用メモ

テンプレートでは対応できない、アプリ側と運用の注意点。

### 4-1. 待ち受けポート (Express / Next.js)

Web Function のアプリは、環境変数 `AWS_LAMBDA_HTTP_ENDPOINT` で指定された host:port で待ち受ける。`PORT` は設定されない。
形式 (`host:port` か URL か) は、実環境で `console.log(process.env.AWS_LAMBDA_HTTP_ENDPOINT)` を出力して確認すること。以下は両方に対応する例。

```js
// listen-address.js
export function listenAddress() {
  const raw = process.env.AWS_LAMBDA_HTTP_ENDPOINT ?? "127.0.0.1:3000"; // ローカル開発の既定値
  const { hostname, port } = new URL(raw.includes("://") ? raw : `http://${raw}`);
  return { host: hostname, port: Number(port) };
}
```

- **Express (API)**: `const { host, port } = listenAddress(); app.listen(port, host);`
- **Next.js (BFF)**: standalone 出力 (`output: "standalone"`) の `server.js` は `PORT` と `HOSTNAME` を読む。ZIP のルートに `index.js` を置き、設定してから起動する。
  ```js
  // index.js (package.json に "type": "module" が必要)
  import { listenAddress } from "./listen-address.js";
  const { host, port } = listenAddress();
  process.env.HOSTNAME = host;
  process.env.PORT = String(port);
  await import("./server.js");
  ```
- ファイルへの書き込みは `/tmp` のみ可能と想定する (Lambda と同様)。Next.js の画像最適化や ISR のキャッシュを使う場合は、出力先を `/tmp` にするか、機能を無効化する (`images.unoptimized: true`)。

### 4-2. セッション Cookie の大きさ (BFF)

- ブラウザの Cookie は 1 つあたり約 4 KB が上限。Cognito のアクセストークン、ID トークン、リフレッシュトークンを暗号化 (Base64 化で約 1.3 倍) して 1 つに入れると、超える可能性が高い。
- 対策 (いずれか):
  1. ID トークンを保持しない (ユーザー情報は、ログイン時に取り出して、`sub` などの必要最小限だけ保存する)。
  2. Cookie を `session.0`、`session.1` のように分割する。
  3. サーバ側にセッションを保存する (DynamoDB など。ただし「BFF は DB と通信しない」という方針とは両立しない)。
- Web Function にはセッションアフィニティがなく、リクエストが別の実行環境に届く。メモリ上のセッションは使えない。
- Cookie の属性は `HttpOnly`、`Secure`、`SameSite=Lax`、`Path=/` とし、`Domain` は指定しない (BFF のホストのみ)。

### 4-3. CSRF と CORS

- `app1.example.com` と `bff1.example.com` は同じサイト (`example.com`) なので、`SameSite=Lax` の Cookie は SPA からの `fetch` に付く。ただし、同じサイトの別サブドメインからの POST も防げない。
- BFF で、状態を変えるリクエスト (POST / PUT / PATCH / DELETE) の `Origin` ヘッダを検証し、`SPA_ORIGIN` と一致しなければ拒否する。必要なら CSRF トークンも併用する。
- BFF の CORS は、`Access-Control-Allow-Origin` を `SPA_ORIGIN` のみにし、`Access-Control-Allow-Credentials: true` とする (`*` は不可)。SPA 側は `fetch(..., { credentials: "include" })`。
- CloudFront にはレスポンスヘッダポリシーを付けていない。CORS はアプリ側で実装する。
- 1 つのドメインで `/` を SPA、`/bff/*` を BFF に振り分ける構成にすると、CORS 自体が不要になる (CloudFront のビヘイビアを分ける)。

### 4-4. Cognito のカスタムドメイン (1-cognito-userpool.yml)

- カスタムドメイン (`auth1.example.com`) を使うには、親ドメイン (`example.com`) に **A レコードが存在する必要がある**。ない場合は `UserPoolDomain` の作成が失敗する。ダミーの A レコードでよい。
- ACM 証明書は us-east-1 で発行したもので、カスタムドメインを含むこと (`*.example.com` で可)。
- 各 CNAME (`app1`、`bff1`、`api1`、`auth1`) 用の Route 53 レコードは、テンプレートの管理外。CloudFront (または Cognito) のドメインへの ALIAS / CNAME を作成する。
- `UserPoolDomain` の作成後、Cognito が割り当てる CloudFront のドメインを、`auth1` の ALIAS 先に設定する。コンソールで確認するか、`!GetAtt UserPoolDomain.CloudFrontDistribution` を Output に追加する。

### 4-5. DSQL (2-dsql.yml / 3-lambda-webfuction-api.yml)

- API のロールには `DSQLConnectPolicy` (`dsql:DbConnect`) を付ける。`admin` ユーザーで接続するには `DbConnectAdmin` が必要で、`DSQLClusterUser` が `admin` なら `DSQLConnectAdminPolicy` に切り替える。アプリ用には、DB のロールを作って IAM に紐付け、`DbConnect` を使うのが望ましい。
- Web Function は 1 実行環境で最大 64 リクエスト (既定) が並行して動く。DB の接続プールの最大数は、並行数とクラスタの接続数の上限を見て決める。`MaxConcurrencyPerEnvironment` を下げて、接続数を絞ることもできる。
- DSQL は IAM 認証トークンを使う (有効期間が短い)。トークンは接続のたびに生成し、長時間のプールには注意する。
- `DSQLSwitchRoleAccount` は、そのアカウント全体に `AssumeRole` を許可する。本番では、`aws:MultiFactorAuthPresent` の条件 (コメントアウト済み) を有効にするか、信頼先をロール単位に絞る。
