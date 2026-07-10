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
7. ECR/CDK assets: Noema専用と確認できるimageだけ

`CDKToolkit`、account-wide GitHub OIDC provider、共有ECR repositoryは残します。

## 5. 元GitHub repo設定削除

- workflows: `deploy-infra.yml`, `deploy-app.yml`
- Secret/Variable: `AWS_DEPLOY_ROLE_ARN`, `NOEMA_AWS_REGION`, `NOEMA_BEDROCK_*`, `NOEMA_CLOUDFRONT_*`, `NOEMA_COGNITO_*`, `NOEMA_NOTEBOOK*`, `NOEMA_SITE_BUCKET`, `NOEMA_CREATE_GITHUB_DEPLOY_ROLE`
- development EnvironmentのAWS設定

現行Cloudflare版の `CLOUDFLARE_API_TOKEN` と `deploy-vnext.yml` は削除しません。

## 6. 残存確認

CloudFormation、Lambda、API Gateway、SQS、DynamoDB、S3、Cognito、CloudFront、Logs、alarms、dashboard、SNS、SSM、IAMを再検索します。Cost Explorer / CloudTrailでも継続実行・課金がないことを後日確認します。

## 実施結果

状態: **公開アーカイブ検証後に実施予定。**

完了時に削除日時、削除resource、意図して残した共有resource、GitHub設定削除結果を追記します。
