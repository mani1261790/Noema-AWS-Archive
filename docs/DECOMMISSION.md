# 退役手順と実施記録

## 原則

- 対象はNoema専用resourceだけ。共有の`CDKToolkit`やGitHub OIDC providerは他用途を確認せず削除しない。
- 公開アーカイブのbuild/synthと資料を確認してからlive AWSを削除する。
- S3、DynamoDB、Cognito、Logsは`RemovalPolicy.RETAIN`のためstack削除後に手動削除する。
- 利用者データは公開repoへexportしない。

## 1. 削除前inventory

```bash
export AWS_PROFILE=noema-prod
export AWS_REGION=ap-northeast-3
aws sts get-caller-identity

for stack in noema-dev noema-prod; do
  aws cloudformation describe-stacks --stack-name "$stack" --region "$AWS_REGION"
  aws cloudformation list-stack-resources --stack-name "$stack" --region "$AWS_REGION"
done
```

DynamoDB件数、S3 objects/versions/delete markers、Cognito user数、SQS残件、SSM parameter名、IAM、Logs、ECR、監視resourceも確認します。実施時の結果は [LIVE_RESOURCE_INVENTORY.md](./LIVE_RESOURCE_INVENTORY.md) に記録しました。

## 2. 書き込みを止める

1. 元repoのAWS deploy workflowsを削除
2. GitHubのAWS専用Secret/Variableを削除
3. QA queueが0であることを確認
4. `noema-learn.uk` が現行Cloudflare公開ゲートで非公開になっていることを確認

## 3. stack削除

```bash
cd infra
AWS_PROFILE=noema-prod AWS_REGION=ap-northeast-3 \
  npm run destroy -- --force -c stage=dev
AWS_PROFILE=noema-prod AWS_REGION=ap-northeast-3 \
  npm run destroy -- --force -c stage=prod
```

CloudFormationで`DELETE_COMPLETE`まで待ちます。失敗時はeventの理由を記録し、無関係なresourceを強制削除しません。

## 4. retained resource削除

stack削除前に記録したphysical IDに限定して次を削除します。

1. S3: current objects、versions、delete markersを全削除後bucket削除
2. DynamoDB: dev/prodのNoema tableとretained `noema-prod-access-logs`
3. Cognito: domain解除後User Pool削除
4. CloudWatch Logs: `/aws/lambda/noema-dev-*` / `/aws/lambda/noema-prod-*`
5. SSM: Noema専用parameter（今回 `/noema/` は0件）
6. IAM: Noema専用role/policy
7. ECR/CDK assets: active stackと参照関係を確認してからcacheを削除

`CDKToolkit`のbootstrap stack、空のasset bucket、空のECR repositoryは残します。GitHub OIDC providerはtrustしていたroleがNoema専用roleだけだったため、role削除後に削除しました。

## 5. 元GitHub repo設定削除

- workflows: `deploy-infra.yml`, `deploy-app.yml`
- Secret/Variable: `AWS_DEPLOY_ROLE_ARN`, `NOEMA_AWS_REGION`, `NOEMA_BEDROCK_*`, `NOEMA_CLOUDFRONT_*`, `NOEMA_COGNITO_*`, `NOEMA_NOTEBOOK*`, `NOEMA_SITE_BUCKET`, `NOEMA_CREATE_GITHUB_DEPLOY_ROLE`
- development EnvironmentのAWS設定

現行Cloudflare版の `CLOUDFLARE_API_TOKEN` と `deploy-vnext.yml` は削除しません。

## 6. 残存確認

CloudFormation、Lambda、API Gateway、SQS、DynamoDB、S3、Cognito、CloudFront、Logs、alarms、dashboard、SNS、SSM、IAMを再検索します。Cost Explorer / CloudTrailでも継続実行・課金がないことを後日確認します。

## 実施結果

完了日時: **2026-07-10（Asia/Tokyo）**

### 削除したもの

- CloudFormation: `noema-dev`, `noema-prod`（両方 `DELETE_COMPLETE`）
- CloudFront distributions 2、Origin Access Controls 6
- API Gateway HTTP APIs 2、Lambda functions 8、SQS queues 4と関連IAM
- S3 buckets 6（現行4 + orphan 2）。productionのversions 584件とdelete markers 1,447件を含めて空にして削除
- DynamoDB tables 13（dev 6、prod 6、orphan `noema-prod-access-logs` 1）
- Cognito User Pools 3（現行2 + orphan 1）。現行poolのusers 6件を含む
- Noema Log Groups 11
- external role `NoemaGitHubDeployRole`、stack-managed roles/policies、GitHub OIDC provider
- us-east-1の未使用ACM certificates 5件
- AppRegistry application `Noema-prod` とmanaged resource groups
- CDK asset cache: S3 161 objects（約212MB）、ECR 10 images（約19.8GB）
- CDK最新templateが直接参照していたzip 4件、container image tags 2件

質問16件、回答16件、進捗4件、Cognito users 6件は依頼どおり削除し、内容やemailは取得・公開していません。

### GitHub

- 元repoからAWS deploy workflowsと旧AWS implementationを削除
- repository/environmentのAWS専用Secrets/Variablesを削除
- AWS専用 `development` Environmentを削除
- `production`, `security-scan`, `CLOUDFLARE_API_TOKEN`, Cloudflare deploy workflowは維持

### 意図して残した共有基盤

- CloudFormation stack `CDKToolkit`
- 空のCDK asset S3 bucket
- 空のCDK ECR repository

これらはNoema application resourceではなく、account/region共通のCDK bootstrapです。現在asset countはS3 versions/delete markersとも0、ECR images 0です。

### 最終確認

次のNoema検索結果は全て0件でした。

- active CloudFormation stack、Lambda、API Gateway、SQS、DynamoDB、S3、Cognito、CloudFront/OAC
- Logs、alarms、dashboards、SNS、EventBridge、SSM、Secrets Manager
- IAM roles/policies/OIDC、ACM、Route 53、AppRegistry/resource groups
- AWS Budgets、Cost Anomaly Monitor、tagging API

CloudFormationの `DELETE_COMPLETE` 履歴や請求明細はAWSの保持期間中表示されることがありますが、稼働resourceではありません。Cost Explorerは反映が遅れるため、次回請求でもNoema由来の継続費用がないことを確認してください。

状態: **退役完了。Noema専用AWS resourceは残存scan 0件。**
