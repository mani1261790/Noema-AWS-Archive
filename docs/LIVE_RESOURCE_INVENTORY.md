# 退役前リソース記録

記録日: 2026-07-10

## 実環境

| 項目 | development | production |
| --- | --- | --- |
| AWS account / region | `437089831576` / `ap-northeast-3` | 同左 |
| stack | `noema-dev` | `noema-prod` |
| stack status | `UPDATE_COMPLETE` | `UPDATE_ROLLBACK_COMPLETE` |
| CloudFront | `EYKAZ1BBZ0D5D` / `d8mpxq2nx10ai.cloudfront.net` | `EYAIF4NWSV4WR` / `d3pmiu5bfojf4p.cloudfront.net` |
| HTTP API | `nq38thrtbj` | `52d3l83li2` |
| Cognito User Pool | `ap-northeast-3_MFlBBX6Fv` | `ap-northeast-3_ry0BzlJOL` |
| Cognito client | `ph7ib32mkk1ktim5nh4fono5p` | `1tkarvhnc0bmo9ikn598afmg9` |
| Cognito domain | `noema-dev-auth` | `noema-437089831576-auth` |
| site bucket | `noema-dev-sitebucket397a1860-oqhwlf5voylr` | `noema-prod-sitebucket397a1860-ftfo13hnoy1m` |
| notebook bucket | `noema-dev-notebookbucketf2f218e5-wjf9ilbekcck` | `noema-prod-notebookbucketf2f218e5-jfrbjxdokqpm` |
| notebooks table | `noema-dev-notebooks` | `noema-prod-notebooks` |

Bedrock Runtimeの設定regionは `us-east-1`、modelは `amazon.nova-micro-v1:0` でした。

## データ件数

本文、email、API keyなどの値は取得・保存していません。

| データ | development | production |
| --- | ---: | ---: |
| Cognito users | 1 | 5 |
| questions | 9 | 7 |
| answers | 9 | 7 |
| user-progress | 1 | 3 |
| notebooks metadata/chunks | 58 | 58 |
| question-cache | 0 | 0 |
| rate-limits | 0 | 0 |
| access-logs | tableなし | 0（stack外のretained table） |
| QA queue / DLQ messages | 0 / 0 | 0 / 0 |

## S3

| bucket | current objects | bytes | versioning | old versions | delete markers |
| --- | ---: | ---: | --- | ---: | ---: |
| dev site | 205 | 4,016,570 | 無効 | 0 | 0 |
| dev notebook | 182 | 2,295,810 | 無効 | 0 | 0 |
| prod site | 205 | 4,016,579 | Suspended | 342 | 1,158 |
| prod notebook | 185 | 2,297,725 | Suspended | 242 | 289 |

## stack内resource数（各stage）

- CloudFront distribution 1、Origin Access Control 3
- Cognito User Pool/client/domain 各1
- API Gateway HTTP API 1、route 29
- Lambda function 4、event source mapping 1
- DynamoDB table 6
- S3 bucket 2
- SQS queue 2
- 明示Log Group 2
- IAM role: dev 5、prod 4

## stack外またはretained候補

- external GitHub deploy role: `arn:aws:iam::437089831576:role/NoemaGitHubDeployRole`
- account-wide GitHub OIDC provider: `token.actions.githubusercontent.com`
- retained table: `noema-prod-access-logs`
- 過去のcustom resource / Python runner由来と思われるLog Groups
- orphan Cognito pool `ap-northeast-3_Xms5y9tLJ`（users 0）
- orphan dev buckets `noema-dev-notebookbucketf2f218e5-lawfme2mfysw`, `noema-dev-sitebucket397a1860-g0qq5qymlpv9`（objects 0）
- us-east-1の未使用ACM certificates 5件（`noema-learn.uk` / `*.noema-learn.uk`）
- AppRegistry application `Noema-prod`
- `CDKToolkit`とCDK asset cache

SSM `/noema/` parameter、Noema名のalarm/dashboard/SNS topic、Noema専用ECR repositoryは確認時点で0件でした。

## GitHub側に存在した設定名

Repository Secrets: `AWS_DEPLOY_ROLE_ARN`, `CLOUDFLARE_API_TOKEN`, `NOEMA_ADMIN_EMAILS`, `NOEMA_FRONTEND_URL`。

Environment Secrets:

- development: `AWS_DEPLOY_ROLE_ARN`
- production: `NOEMA_ADMIN_EMAILS`
- security-scan: `CLEARWING_API_KEY`, `CLEARWING_BASE_URL`, `CLEARWING_MODEL`

秘密値は記録していません。Cloudflare/Clearwing設定はAWS復元対象ではありません。

## 退役後の補足

stack削除後のscanで上記orphan resourcesを発見し、全て削除しました。共有 `CDKToolkit` のS3/ECRにはactive stackがない状態で旧assetが残っていたため、S3 161 objects（約212MB）とECR 10 images（約19.8GB）を空にしました。bootstrap stackと空の共有bucket/repositoryだけは将来のCDK利用を壊さないため残しています。

状態: **2026-07-10 退役完了。Noema専用AWS resourceは残存scan 0件。**
