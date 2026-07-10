# GitHub Actions再設定

## 安全設計

AWSデプロイworkflowは `workflow_dispatch` のみです。Secrets/Variablesを設定しても、pushだけではAWSへ変更しません。

## Environment

`development` と `production` を作成し、可能ならrequired reviewerを設定します。

### Secrets

両Environmentに次を登録します。

- `AWS_DEPLOY_ROLE_ARN`: GitHub OIDCからassumeするIAM Role ARN

必要な場合だけ `NOEMA_ADMIN_EMAILS` をSecretとして登録します。

### Variables

| 名前 | development例 | production例 |
| --- | --- | --- |
| `NOEMA_AWS_REGION` | `ap-northeast-3` | `ap-northeast-3` |
| `NOEMA_STACK_STAGE` | `dev` | `prod` |
| `NOEMA_FRONTEND_URL` | CloudFront origin | 復元先origin |
| `NOEMA_COGNITO_DOMAIN_PREFIX` | 一意なdev prefix | 一意なprod prefix |
| `NOEMA_CREATE_GITHUB_DEPLOY_ROLE` | `true` | `true`または外部role利用時`false` |
| `NOEMA_GITHUB_REPO` | `mani1261790/Noema-AWS-Archive` | 同左 |
| `NOEMA_GITHUB_REF_PATTERN` | `refs/heads/main` | `refs/heads/main` |
| `NOEMA_GITHUB_ENVIRONMENT_NAME` | `development` | `production` |
| `NOEMA_QA_MODEL_PROVIDER` | `mock` / `bedrock` / `openai` | 同左 |
| `NOEMA_BEDROCK_REGION` | `us-east-1` | `us-east-1` |
| `NOEMA_BEDROCK_MODEL_SMALL` | `amazon.nova-micro-v1:0` | 同左 |
| `NOEMA_SITE_BUCKET` | CDK output | CDK output |
| `NOEMA_NOTEBOOK_BUCKET` | CDK output | CDK output |
| `NOEMA_NOTEBOOKS_TABLE` | CDK output | CDK output |
| `NOEMA_CLOUDFRONT_DISTRIBUTION_ID` | CDK output | CDK output |

OpenAIを使う場合はSSM SecureStringを作り、`NOEMA_OPENAI_API_KEY_SSM_PARAMETER` にはparameter名だけを設定します。

## OIDC trust

IAM Roleのtrust policyは次を満たす必要があります。

- provider: `token.actions.githubusercontent.com`
- audience: `sts.amazonaws.com`
- repository: `mani1261790/Noema-AWS-Archive`
- subject: `repo:mani1261790/Noema-AWS-Archive:environment:development` または `production`

旧 `mani1261790/Noema` をsubjectに残したままでは、このアーカイブからassumeできません。

## 実行順

1. `Deploy Infra` を対象Environmentで手動実行
2. CloudFormation outputsからbucket/table/distribution値を取得
3. Environment Variablesへ出力値を登録
4. `Deploy Static Assets` を手動実行
5. CloudFront URLで認証、catalog、notebook、QAを確認

元repoの `security-scan` EnvironmentとClearwing SecretsはAWS復元に不要なため移していません。
