# aws-serverless-multi-layer-template

SPA / スマホアプリ + BFF + API + Cognito + Aurora DSQL の、完全サーバレス構成のインフラ用 CloudFormation テンプレート。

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

## 構成

```
ブラウザ ─ CloudFront ─(OAC)─ S3 (SPA)                                  app1.example.com  (5)
   │
   └─ CloudFront ─(OAC)─ Web Function: BFF (Next.js)                    bff1.example.com  (4)
                            │  ログイン (OIDC / 認可コード)  → Cognito   auth1.example.com (1)
                            └─ API 呼び出し (Bearer トークン)
スマホアプリ ─ CloudFront ─(OAC)─ Web Function: API (Express) ─ Aurora DSQL   api1.example.com  (3) / (2)
```

- BFF は Cognito のクライアントシークレットを持つ機密クライアントで、トークンをサーバ側で扱い、ブラウザには暗号化した Session Cookie だけを渡す。BFF は DB と通信しない。
- API は `Authorization: Bearer <アクセストークン>` を Cognito の JWKS で検証し、DSQL に接続する。
- Web Function のエンドポイントは `IamAuth` で、SigV4 署名のないリクエストは 403 になる。CloudFront (OAC) が署名して転送するので、利用者は CloudFront 経由でアクセスする。
  - ただし、エンドポイントのドメインはインターネットから到達でき、**ポリシーで許可された IAM ユーザーやロールの署名付きリクエストは、CloudFront を経由せずに受け付ける**。強い権限 (`lambda:*` など) を持つ人は直接呼び出せ、CloudFront の WAF も通らない点に注意する。

---

## 1. デプロイ手順 (初回)

以下の例は、次の名前を使う。環境に合わせて置き換える。

| 項目 | 例 |
|---|---|
| リージョン | `ap-northeast-1` |
| スタック名 | `app1-codebucket` (0) / `app1-cognito` (1) / `app1-dsql` (2) / `app1-api` (3) / `app1-bff` (4) / `app1-spa` (5) |
| ドメイン | `app1.example.com` (SPA) / `bff1.example.com` (BFF) / `api1.example.com` (API) / `auth1.example.com` (Cognito) |
| ACM 証明書 | `*.example.com` を含む、**us-east-1** の証明書 1 枚 |

### 1-0. 共通の準備

以降のコマンドは、同じシェルで続けて実行する前提で、変数とヘルパー関数を使う。

```bash
export AWS_DEFAULT_REGION=ap-northeast-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
CERT_ARN=arn:aws:acm:us-east-1:${ACCOUNT_ID}:certificate/<id>   # us-east-1 の証明書

# スタックの Output を取得する: out <スタック名> <OutputKey>
out() {
  aws cloudformation describe-stacks --stack-name "$1" \
    --query "Stacks[0].Outputs[?OutputKey=='$2'].OutputValue" --output text
}
```

### 1-1. コードバケット (0)

```bash
aws cloudformation deploy \
  --template-file 0-s3-codebucket.yml \
  --stack-name app1-codebucket

CODE_BUCKET=$(out app1-codebucket BucketName)   # 既定は bucket-code-<AccountId>-<Region>
```

**コードバケットは、アカウントとリージョンごとに 1 つあればよい。** 複数のプロジェクト (モノリス版、マルチレイヤー版など) で共用できる。
既定名 (`bucket-code-<AccountId>-<Region>`) のバケットがすでにあると、このスタックの作成は `already exists` で失敗する。これは作成済みという意味なので、次のようにする。

1. 失敗したスタック (`ROLLBACK_COMPLETE`) を削除する (`aws cloudformation delete-stack --stack-name <スタック名>`)。既存のバケットは消えない。
2. 既存のバケット名を、以降の手順の `CodeBucket` に指定して進む。
3. 既存のバケットのポリシーで、このプロジェクトの Web Function 名が許可されているか確認する (`0-s3-codebucket.yml` のパラメータ `FunctionNamePattern`。既定は `*` = すべて許可)。

共用している間は、コードバケットのスタックを削除しない (他のプロジェクトの Revision が、バケット内のコードを参照している)。

### 1-2. Cognito (1)

```bash
aws cloudformation deploy \
  --template-file 1-cognito-userpool.yml \
  --stack-name app1-cognito \
  --parameter-overrides \
    CognitoCustomDomain=auth1.example.com \
    CognitoAcmCertificateArn=${CERT_ARN} \
    CognitoCallbackURLs=https://bff1.example.com/auth/callback \
    CognitoLogoutURLs=https://app1.example.com
```

- **コールバック URL とログアウト URL は、自分のドメインで必ず指定する。** 既定値は `https://bff1.example.com/auth/callback` と `https://app1.example.com` (サンプル)。ローカル開発でも使う検証環境だけ、`CognitoCallbackURLs=http://localhost:3000/auth/callback,https://bff1.example.com/auth/callback` のようにカンマ区切りで追加する。本番では localhost を入れない。
- `CognitoDeletionProtection` (既定 `INACTIVE`) を `ACTIVE` にすると、ユーザープールとスタックを削除できなくなる。スタックを削除すると全ユーザーが消えるため、本番では `ACTIVE` を推奨。
- カスタムドメインを使うには、親ドメイン (`example.com`) に A レコードが必要 (4-4)。
- カスタムドメインを使わない場合は、`CognitoCustomDomain=` を空にし、`CognitoDomainPrefix` に、リージョン内で一意なプレフィックスを指定する (`<prefix>.auth.ap-northeast-1.amazoncognito.com` になる)。
- SES でメールを送る場合は、`SesSourceArn`、`SesFromAddress`、`SesReplyToAddress` を指定する。

作成後、BFF と API に渡す値を取得する。

```bash
USER_POOL_ID=$(out app1-cognito UserPoolId)
CLIENT_ID=$(out app1-cognito UserPoolClientBFFId)

# カスタムドメインの DNS (1-8) の向き先 (Cognito が割り当てる CloudFront のドメイン)
aws cognito-idp describe-user-pool-domain --domain auth1.example.com \
  --query 'DomainDescription.CloudFrontDistribution' --output text
```

クライアントシークレットは Output に出していない。BFF (1-6) の作成時に、CLI で取得して直接渡す (画面やファイルに残さない)。

### 1-3. DSQL (2)

```bash
aws cloudformation deploy \
  --template-file 2-dsql.yml \
  --stack-name app1-dsql \
  --capabilities CAPABILITY_NAMED_IAM
# 管理用ロールのセッション時間などを変える場合は、末尾に次を追加する
#  --parameter-overrides DSQLConnectAdminRoleMaxSessionDuration=7200
```

| パラメータ | 既定値 | 説明 |
|---|---|---|
| `DSQLConnectAdminRoleMaxSessionDuration` | `3600` | `DSQLConnectAdminRole` (admin で接続) の最大セッション時間 (秒)。範囲は 3600〜43200 (1〜12 時間)。 |
| `DSQLConnectRoleMaxSessionDuration` | `3600` | `DSQLConnectRole` (一般ユーザーで接続。動作確認用) の最大セッション時間 (秒)。範囲は 3600〜43200。 |
| `DSQLSwitchRoleAccount` | (空) | 上の 2 つのロールを AssumeRole できるアカウント ID。空ならこのアカウント。**アカウント内で `sts:AssumeRole` を許可された全員が使える**ので、本番では信頼先を絞る。 |
| `DSQLDeletionProtection` | `false` | クラスタの削除保護。`true` の間は、クラスタとスタックを削除できない (データの誤削除を防ぐ)。本番では `true` を推奨。 |

- IAM Identity Center (SSO) でログインした人や、別のロールから AssumeRole する場合 (ロールの連鎖) は、セッション時間の設定に関わらず **最大 1 時間** になる。最大値が効くのは、IAM ユーザーの認証情報から直接 AssumeRole する場合だけ。
- 1 時間を超えて使う場合は、先に `DSQLConnectAdminRoleMaxSessionDuration` を必要な秒数以上にしてスタックを更新し、AssumeRole のときに `--duration-seconds` で指定する (パラメータの値以下)。既定値 3600 のままでは、次の例 (7200 秒) はエラーになる。
  ```bash
  aws sts assume-role --role-arn <DSQLConnectAdminRoleOutput> \
    --role-session-name "$(whoami)-dsql-admin" --duration-seconds 7200
  ```
- DB 接続用の認証トークン (`generate-db-connect-admin-auth-token`) は、ロールのセッションとは別に有効期限を持つ。接続し直すときは、トークンを作り直す。

> **注意 (検証用の設定)**: 2 つのロールの信頼ポリシーは、`Principal` をアカウント全体 (`DSQLSwitchRoleAccount`、空ならこのアカウント) にしている。
> そのため、アカウント内で `sts:AssumeRole` を許可された人 (`AdministratorAccess` などを持つ人を含む) は、誰でも `DSQLConnectAdminRole` を使って **admin で DB に接続できる**。
> このテンプレートは検証用として、この設定のまま使う。次の点に注意して扱う。
>
> - 本番データや個人情報を、このクラスタに入れない。
> - 利用者が限られた検証用アカウントで使う。多くの人がアクセスできるアカウントには作らない。
> - `DSQLSwitchRoleAccount` に別のアカウント ID を指定すると、そのアカウントの人も使えるようになる。指定する場合は、相手のアカウントを確認する。
> - 本番で使う場合は、信頼ポリシーで使える人を絞る (`aws:PrincipalArn` の条件で特定のロールやユーザーに限る、MFA を必須にするなど)。

作成後、Output を確認する。

| Output | 内容 |
|---|---|
| `DSQLClusterEndpointOutput` | クラスタのエンドポイント (`<id>.dsql.<region>.on.aws`) |
| `DSQLConnectAdminRoleOutput` | `admin` で接続するために AssumeRole するロール (マイグレーションなどの管理作業用) |

### 1-4. API のビルドと配置

ZIP のルートに、起動ファイル `index.js` と `node_modules` を置く。アプリは環境変数 `AWS_LAMBDA_HTTP_ENDPOINT` の host:port で待ち受ける (4-1)。

```bash
# API のプロジェクトで実行する
npm ci --omit=dev
zip -qr ../api1.zip . -x '.git/*'

API_VERSION=$(aws s3api put-object --bucket "${CODE_BUCKET}" \
  --key app/api1.zip --body ../api1.zip --query VersionId --output text)
echo "${API_VERSION}"
```

### 1-5. API (3)

```bash
aws cloudformation deploy \
  --template-file 3-lambda-webfuction-api.yml \
  --stack-name app1-api \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AppName=api1 \
    CodeBucket=${CODE_BUCKET} \
    CodeKey=app/api1.zip \
    CodeObjectVersion=${API_VERSION} \
    CognitoStackName=app1-cognito \
    CognitoClientId=${CLIENT_ID} \
    DSQLStackName=app1-dsql \
    DSQLClusterUser=app_user \
    AcmCertificateArn=${CERT_ARN} \
    DistributionCNAME=api1.example.com
```

- `AppName` は、関数名、IAM ロール名、ログバケット名に使う。**小文字・数字・ハイフンで 3〜20 文字** (バケット名の制約。アカウント ID とリージョン名も含めるため)。
- `DSQLClusterUser` は、1-7 で作る DB ロール名と一致させる。
- 実行環境数とリクエストレートの上限は、`EndpointMaxEnvironments` (既定 `10`。2〜10000、`0` = 上限なし、`1` は不可) と `EndpointRateLimit` (既定 `-1` = 上限なし。100〜1000 は 100 刻み、2000〜10000 は 1000 刻み、`0` = 全リクエスト拒否) で変えられる。同時に処理できるリクエスト数の上限は `EndpointMaxEnvironments × MaxConcurrencyPerEnvironment` で、DSQL の接続数の上限にもなる。BFF (4) も同じパラメータを持つ。
- ZIP を置く前にこのスタックを作ると、Revision の作成が失敗する。
- Web Function のログは、このスタックが作るロググループ `/aws/lambda/web/WebFunction-<AppName>` と、その `.local` に出力される。BFF (4) も同じ。保持期間はパラメータ `LogRetentionInDays` (既定 `30` 日) で変えられる。スタックを削除すると、ログも削除される。
- CloudFront のアクセスログは、ログバケット `bucket-<AppName>-logs-<AccountId>-<Region>` に保存され、パラメータ `LogBucketExpirationInDays` (既定 `1500` 日) を過ぎると S3 ライフサイクルで削除される。BFF (4) と SPA (5) も同じパラメータを持つ。
  - **このテンプレートの変更前に作ったスタック** を更新する場合、Lambda が自動で作った同じ名前のロググループがあるため、作成が `already exists` で失敗する。先に `aws logs delete-log-group --log-group-name /aws/lambda/web/WebFunction-<AppName>` (と `.local` を付けた名前) で削除してから更新する (それまでのログは消える)。

### 1-6. BFF のビルドと配置、BFF (4)

Next.js の `next.config.js` に `output: "standalone"` を設定してビルドし、ZIP のルートに起動ファイル `index.js` を置く (4-1)。

```bash
# BFF のプロジェクトで実行する
npm ci && npm run build

rm -rf bundle && mkdir bundle
cp -r .next/standalone/. bundle/
mkdir -p bundle/.next && cp -r .next/static bundle/.next/static
[ -d public ] && cp -r public bundle/public
cp deploy/index.js bundle/index.js      # 4-1 の起動ファイル
(cd bundle && zip -qr ../bff1.zip .)

BFF_VERSION=$(aws s3api put-object --bucket "${CODE_BUCKET}" \
  --key app/bff1.zip --body bff1.zip --query VersionId --output text)
echo "${BFF_VERSION}"
```

**初回 (スタックの作成) だけ**、`CognitoClientSecret` と `SessionSecret` を渡す。2 回目以降の手順は 1-9 を参照。

```bash
# 初回のみ。2 回目以降は、このコマンドをそのまま再実行しない (1-9 参照)
aws cloudformation deploy \
  --template-file 4-lambda-webfuction-bff.yml \
  --stack-name app1-bff \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AppName=bff1 \
    CodeBucket=${CODE_BUCKET} \
    CodeKey=app/bff1.zip \
    CodeObjectVersion=${BFF_VERSION} \
    CognitoStackName=app1-cognito \
    CognitoClientId=${CLIENT_ID} \
    CognitoUserPoolDomain=auth1.example.com \
    CognitoClientSecret=$(aws cognito-idp describe-user-pool-client \
      --user-pool-id "${USER_POOL_ID}" --client-id "${CLIENT_ID}" \
      --query 'UserPoolClient.ClientSecret' --output text) \
    SessionSecret=$(openssl rand -hex 32) \
    BffOrigin=https://bff1.example.com \
    SpaOrigin=https://app1.example.com \
    ApiBaseUrl=https://api1.example.com \
    AcmCertificateArn=${CERT_ARN} \
    DistributionCNAME=bff1.example.com
```

- `SessionSecret=$(openssl rand -hex 32)` は、実行するたびに **別の鍵** を生成する。更新時に再実行すると鍵が変わり、ログイン中の全ユーザーのセッションが無効になる。
- 鍵とクライアントシークレットを控えておく必要はない。2 回目以降は指定しなければ、スタックに保存されている前回の値がそのまま使われる (1-9)。
- `CognitoUserPoolDomain` は、Cognito のドメイン名 (`https://` なし)。カスタムドメインを使わない場合は `<prefix>.auth.ap-northeast-1.amazoncognito.com`。アプリが期待する形式は、BFF の実装で確認する。
- `CognitoClientId` と `CognitoClientSecret` は、同じクライアントのものを渡す。

### 1-7. DB ユーザーの作成 (初回のみ)

API の実行ロールは `dsql:DbConnect` だけを持つ。アプリ用の DB ロールを作り、実行ロールに紐付ける。
`admin` で接続するには、`2-dsql.yml` の `DSQLConnectAdminRole` の資格情報が必要。

```bash
# DSQLConnectAdminRole を AssumeRole した資格情報 (または、そのロールを使うプロファイル) で実行する
ENDPOINT=$(out app1-dsql DSQLClusterEndpointOutput)
export PGPASSWORD=$(aws dsql generate-db-connect-admin-auth-token --hostname "$ENDPOINT")
psql "host=$ENDPOINT port=5432 dbname=postgres user=admin sslmode=require"
```

```sql
CREATE ROLE app_user WITH LOGIN;
AWS IAM GRANT app_user TO 'arn:aws:iam::<AccountId>:role/WebFunctionRole-api1';  -- 3 の Output WebFunctionRoleOutput
-- テーブルを作成したあと、アプリ用ロールに必要な権限を付与する (スキーマ名は、実際のものに置き換える)
-- GRANT USAGE ON SCHEMA public TO app_user;
-- GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO app_user;
```

- `app_user` は、API のパラメータ `DSQLClusterUser` の値と一致させる。
- マイグレーション (テーブルの作成) は `admin` で実行する。アプリ用ロールにスキーマ変更の権限を与えない。
- DSQL の SQL の対応範囲や権限モデルは、公式ドキュメントで最新の内容を確認する。

### 1-8. SPA (5) と DNS

```bash
aws cloudformation deploy \
  --template-file 5-s3-spa.yml \
  --stack-name app1-spa \
  --parameter-overrides \
    AppName=app1 \
    AcmCertificateArn=${CERT_ARN} \
    DistributionCNAME=app1.example.com
```

SPA のファイルのアップロードは、2 章の手順で行う。

DNS レコードは、テンプレートでは作成しない。Route 53 で、次の向き先に ALIAS (A / AAAA) レコードか CNAME を作成する。

| 名前 | 向き先 |
|---|---|
| `app1.example.com` | `out app1-spa DistributionDomain` |
| `bff1.example.com` | `out app1-bff CloudFrontDistributionOutput` |
| `api1.example.com` | `out app1-api CloudFrontDistributionOutput` |
| `auth1.example.com` | 1-2 で取得した、Cognito の CloudFront のドメイン |

### 1-9. 更新 (2 回目以降のデプロイ)

API と BFF は、新しい ZIP を `put-object` で上げ、**変えるパラメータだけ** を指定してスタックを更新する。

```bash
# API。2 回目以降
API_VERSION=$(aws s3api put-object --bucket "${CODE_BUCKET}" \
  --key app/api1.zip --body ../api1.zip --query VersionId --output text)
aws cloudformation deploy \
  --template-file 3-lambda-webfuction-api.yml \
  --stack-name app1-api \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    CodeObjectVersion=${API_VERSION}

# BFF。2 回目以降。CognitoClientSecret と SessionSecret は指定しない (前回の値が使われる)
BFF_VERSION=$(aws s3api put-object --bucket "${CODE_BUCKET}" \
  --key app/bff1.zip --body bff1.zip --query VersionId --output text)
aws cloudformation deploy \
  --template-file 4-lambda-webfuction-bff.yml \
  --stack-name app1-bff \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    CodeObjectVersion=${BFF_VERSION}
```

- `aws cloudformation deploy` は、既存のスタックを更新するとき、`--parameter-overrides` に書かなかったパラメータに **前回の値** を使う (テンプレートの既定値には戻らない)。そのため、変えないパラメータは書かなくてよい。
- 初回のコマンド (1-6) をコピーして使う場合は、必ず `SessionSecret` と `CognitoClientSecret` の行を消す。コンソールから更新する場合は、この 2 つで「既存の値を使用」を選ぶ。
- 鍵を意図的に変える (ローテーションする) ときだけ、`SessionSecret=$(openssl rand -hex 32)` を付けて更新する。全ユーザーが再ログインになるので、利用者に周知してから行う。
- Revision は不変なので、`CodeObjectVersion` を変えないと新しいコードは反映されない。
- **Cognito のクライアントが作り直された場合** (`GenerateSecret` の変更など): クライアント ID とシークレットが変わるため、`CognitoClientId` を API と BFF の両方に、`CognitoClientSecret` を BFF に、新しい値で明示的に渡して更新する。この場合も、既存のトークンとセッションは使えなくなる。

### 1-10. 独自ドメインを使わない場合

各 CloudFront のドメイン (`xxxx.cloudfront.net`) はスタックの作成後に決まるため、2 段階で作成する。

1. 1-2 から 1-8 を、`CognitoCustomDomain=`、`AcmCertificateArn=`、`DistributionCNAME=` を空にして実行する。BFF の `BffOrigin`、`SpaOrigin`、`ApiBaseUrl` も空にする。
2. 3、4、5 の Output から、各 CloudFront のドメインを確認する。
3. Cognito (1) を、`CognitoCallbackURLs=https://<BFF のドメイン>/auth/callback`、`CognitoLogoutURLs=https://<SPA のドメイン>` で更新する。
4. BFF (4) を、`BffOrigin`、`SpaOrigin`、`ApiBaseUrl` に `https://<各ドメイン>` を指定して更新する (`SessionSecret` と `CognitoClientSecret` は指定しない)。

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
- Export されている値を参照するスタックがある間は、提供元のスタックを削除できない。削除は番号の逆順で行う (5 章)。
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
  - 上の `listen-address.js` は ESM (`export`) で書いている。API のプロジェクトが CommonJS の場合は、`export function` を `function` にし、末尾に `module.exports = { listenAddress };` を付ける。
- **Next.js (BFF)**: standalone 出力 (`output: "standalone"`) の `server.js` は `PORT` と `HOSTNAME` を読む。ZIP のルートに、次の `index.js` (1-6 の `deploy/index.js`) を置き、設定してから `server.js` を起動する。
  ```js
  // index.js (CommonJS。package.json に "type": "module" を付けない)
  const raw = process.env.AWS_LAMBDA_HTTP_ENDPOINT ?? "127.0.0.1:3000"; // ローカル開発の既定値
  const { hostname, port } = new URL(raw.includes("://") ? raw : `http://${raw}`);
  process.env.HOSTNAME = hostname;
  process.env.PORT = port;
  require("./server.js");
  ```
  - **CommonJS で書き、BFF の `package.json` に `"type": "module"` を付けない。** standalone 出力の `server.js` は CommonJS (`require`) で生成され、`package.json` も `.next/standalone/` にそのままコピーされる。`"type": "module"` があると、`server.js` が ESM として読まれて `require is not defined in ES module scope` で起動に失敗する。
  - `listen-address.js` を `import` しない。1-6 の手順では `.next/standalone/` と `index.js` だけを ZIP に入れるため、`listen-address.js` は ZIP に含まれず、`ERR_MODULE_NOT_FOUND` になる。
  - 動作確認 (Next.js 16.5.0, Node.js 26): `AWS_LAMBDA_HTTP_ENDPOINT` が `127.0.0.1:<port>` と `http://127.0.0.1:<port>` のどちらでも起動し、200 を返すことを確認済み。Web Function の実環境では未確認。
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

---

## 5. スタックの削除手順 (DeletionPolicy: Delete のバケットを空にする)

次のバケットは `DeletionPolicy: Delete` (または未指定で Delete 扱い) で、**中身が残っているとスタックの削除が `DELETE_FAILED` になる**。
SPA 用バケットとコードバケットはバージョニングが有効なので、`aws s3 rm --recursive` だけでは旧バージョンと削除マーカーが残る。バージョンも含めて空にする (以下の `empty_bucket` は、バージョニング無効のログバケットにもそのまま使える)。

| スタック | バケット (既定名) |
|---|---|
| 5-s3-spa | `bucket-app1-<AccountId>-<Region>` / `bucket-app1-logs-<AccountId>-<Region>` |
| 4-lambda-webfuction-bff | `bucket-bff1-logs-<AccountId>-<Region>` |
| 3-lambda-webfuction-api | `bucket-api1-logs-<AccountId>-<Region>` |
| 0-s3-codebucket | `bucket-code-<AccountId>-<Region>` (他のプロジェクトと共用している場合は削除しない) |

> **注意**: 以下は元に戻せない。バケット名を必ず確認してから実行する。
> 削除保護 (`DSQLDeletionProtection=true` や `CognitoDeletionProtection=ACTIVE`) を有効にしている場合は、先にそのパラメータを無効にしてスタックを更新してから削除する。
> コードバケットは、Web Function の Revision が参照するオブジェクトバージョンを削除するため、
> 先に 3 と 4 のスタックを削除してから空にする。

### 5-1. バケットを空にする関数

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

### 5-2. 削除の流れ (例: SPA)

```bash
export AWS_DEFAULT_REGION=ap-northeast-1   # スタックを作成したリージョン
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# 1. バケットを空にする (SPA 本体とログ)
empty_bucket "bucket-app1-${ACCOUNT_ID}-${AWS_DEFAULT_REGION}"
empty_bucket "bucket-app1-logs-${ACCOUNT_ID}-${AWS_DEFAULT_REGION}"

# 2. スタックを削除する
aws cloudformation delete-stack --stack-name app1-spa
aws cloudformation wait stack-delete-complete --stack-name app1-spa
```

- 手順 2 が `DELETE_FAILED` になった場合は、削除の間に CloudFront / S3 のログが書き込まれた可能性が高い。
  もう一度 `empty_bucket` を実行してから、`delete-stack` を再実行する。
- 4 (BFF) と 3 (API) は `bucket-<AppName>-logs-<AccountId>-<Region>` を、0 は `bucket-code-<AccountId>-<Region>` を同じ手順で空にする。

### 5-3. 削除順

1. `5-s3-spa` (SPA)
2. `4-lambda-webfuction-bff` (BFF)
3. `3-lambda-webfuction-api` (API)
4. `2-dsql` / `1-cognito-userpool` (他のスタックから参照されなくなってから)
5. `0-s3-codebucket` (コードバケット。最後)
