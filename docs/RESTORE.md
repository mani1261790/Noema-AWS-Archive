# 復元手順

空のAWS account、または既存Noemaと衝突しないstageへ旧AWS版を再構築する手順です。元の利用者データは公開アーカイブに含まれません。

## 1. 前提

- Node.js 20、npm、Python 3.12、Docker
- AWS CLI v2
- CloudFormation、IAM、S3、Lambda、API Gateway、Cognito、DynamoDB、SQS、CloudFront、Logs、利用するLLMを管理できる認証
- 主region `ap-northeast-3`

```bash
git clone https://github.com/mani1261790/Noema-AWS-Archive.git
cd Noema-AWS-Archive
npm ci
cd infra && npm ci && cd ..
```

## 2. 検証

```bash
npm run check:catalog
npm run check:assessment-integrity
npm run check:notebook-code
npm run build:notebooks
npm run typecheck
npm run build

cd infra
npm run build
AWS_REGION=ap-northeast-3 AWS_DEFAULT_REGION=ap-northeast-3 \
  CDK_DEFAULT_ACCOUNT=123456789012 CDK_DEFAULT_REGION=ap-northeast-3 \
  npm run synth -- -c stage=dev -c frontendUrl=https://example.com
cd ..
```

## 3. CDK bootstrap

```bash
export AWS_PROFILE=your-profile
export AWS_REGION=ap-northeast-3
ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export CDK_DEFAULT_ACCOUNT="$ACCOUNT_ID"
export CDK_DEFAULT_REGION="$AWS_REGION"
npx --prefix infra cdk bootstrap "aws://${ACCOUNT_ID}/${AWS_REGION}"
```

`CDKToolkit` はaccount共有基盤です。既存なら再利用します。

## 4. インフラ作成

最初は外部LLMを呼ばない `mock` を推奨します。

```bash
cd infra
CDK_DEFAULT_ACCOUNT="$ACCOUNT_ID" CDK_DEFAULT_REGION="$AWS_REGION" \
  npm run deploy -- --require-approval never \
  -c stage=dev \
  -c frontendUrl=https://example.com \
  -c cognitoDomainPrefix=your-unique-noema-dev-auth \
  -c qaModelProvider=mock
cd ..
```

Bedrockを使う場合:

```bash
cd infra
CDK_DEFAULT_ACCOUNT="$ACCOUNT_ID" CDK_DEFAULT_REGION="$AWS_REGION" \
  npm run deploy -- --require-approval never \
  -c stage=prod \
  -c frontendUrl=https://example.com \
  -c cognitoDomainPrefix=your-unique-noema-prod-auth \
  -c qaModelProvider=bedrock \
  -c bedrockRegion=us-east-1 \
  -c bedrockModelSmall=amazon.nova-micro-v1:0
cd ..
```

OpenAIはAPI keyをSSM SecureStringへ入れ、`-c qaModelProvider=openai -c openAiApiKeySsmParameter=/your/path` を追加します。keyをGit、CloudFormation parameter、workflow inputへ直接入力しないでください。

## 5. Outputs保存

```bash
aws cloudformation describe-stacks \
  --stack-name noema-dev \
  --region ap-northeast-3 \
  --query 'Stacks[0].Outputs' \
  --output table
```

必要な出力は `CloudFrontDomainName`、`CloudFrontDistributionId`、`SiteBucketName`、`NotebookBucketName`、`NotebooksTableName`、`HttpApiUrl`、`CognitoUserPoolId`、`CognitoUserPoolClientId`、`CognitoDomain`、`QaQueueUrl`、`QaDeadLetterQueueUrl` です。

## 6. サイトと教材を配置

`Deploy Static Assets` workflowを使うか、`.github/workflows/deploy-app.yml` のコマンドをローカルで実行します。workflowは次を行います。

1. assessment整合性検査
2. notebook HTMLとNext.js静的サイト生成
3. Cognito client/domainを `public/auth-config.js` へ反映
4. site/notebook bucketsへ同期
5. assessment JSONを同期
6. `scripts/sync-notebooks-aws.ts` でDynamoDB metadata/chunksを同期
7. CloudFront invalidation

必要な値:

```bash
export NOEMA_SITE_BUCKET=...
export NOEMA_NOTEBOOK_BUCKET=...
export NOEMA_NOTEBOOKS_TABLE=...
export NOEMA_CLOUDFRONT_DISTRIBUTION_ID=...
```

## 7. DNSとcustom domain

CDKはCloudFront既定domainを出力しますが、`noema-learn.uk` の証明書やalternate domain nameを管理しません。custom domainにはus-east-1のACM証明書、CloudFront alias、DNSを別途構成します。現行NoemaのCloudflare DNSや公開ゲートは変更しないでください。

## 8. 動作確認

- CloudFront `/` が200を返す
- Cognito callback/logoutが復元先originだけを許可する
- catalog、notebook、assessment APIがJWT付きで動く
- QAをSQS workerが処理してanswersへ保存する
- Python runnerの安全性検査が通る
- S3 public access blockとCloudFront経由アクセスを確認する
- Logへ秘密値が出ていないことを確認する

## 9. 本番化前

- PITR、bucket versioning、監視、budget alarmを再検討
- Bedrock/OpenAI利用上限を設定
- GitHub Environmentにrequired reviewerを設定
- OIDC roleを対象repo/environmentに限定
- WAF、データ保持、個人情報の設計を現行要件で見直す

このアーカイブは当時の再現用です。新規本番採用前に依存関係とsecurity設計を更新してください。
