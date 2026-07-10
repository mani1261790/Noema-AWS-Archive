# AWS構成

## 全体像

```mermaid
flowchart TD
  Browser["利用者ブラウザ"] --> CF["CloudFront"]
  CF --> Site["S3 site bucket"]
  CF --> Notebook["S3 notebook bucket"]
  Browser --> Cognito["Cognito User Pool"]
  Browser --> HttpApi["API Gateway HTTP API"]
  HttpApi --> Api["Lambda API"]
  Api --> DDB["DynamoDB tables"]
  Api --> Queue["SQS QA queue"]
  Api --> Runner["Python runner Lambdas"]
  Queue --> Worker["Lambda QA worker"]
  Worker --> Bedrock["Bedrock Runtime"]
  Worker --> OpenAI["OpenAI API optional"]
```

CDKエントリポイントは `infra/bin/noema-infra.ts`、スタック定義は `infra/lib/noema-stack.ts` です。スタック名は既定で `noema-{stage}` です。

## リソース

| 分類 | リソース | 用途 | 退役時の注意 |
| --- | --- | --- | --- |
| 配信 | CloudFront distribution | site、notebook、Colab一時ファイル | stack削除対象 |
| 保存 | S3 site bucket | Next.js静的出力 | `RETAIN`。version/delete markerを含め手動削除 |
| 保存 | S3 notebook bucket | notebook、assessment、`colab-temp/` | `RETAIN`。`colab-temp/`は2日で失効 |
| 認証 | Cognito User Pool/client/domain | JWT認証 | User Poolは`RETAIN` |
| API | API Gateway HTTP API | Lambda APIとJWT authorizer | stack削除対象 |
| 計算 | Node.js API Lambda | catalog、教材、課題、QA受付 | ARM64、512MB、29秒 |
| 計算 | Node.js QA worker | SQSからLLM質問処理 | ARM64、1024MB、120秒 |
| 計算 | Python runner Lambdas | notebookコード実行 | x86_64、120秒、2GB一時領域 |
| DB | questions / answers | 質問と回答 | PAY_PER_REQUEST、`RETAIN` |
| DB | question-cache / rate-limits | TTL付きキャッシュと制限 | `RETAIN` |
| DB | notebooks / user-progress | 教材metadataと進捗 | `RETAIN` |
| DB | access-logs（任意） | 監査ログ | TTL、`RETAIN` |
| Queue | QA queue / DLQ | 非同期QA | 保持4日 / 14日 |
| Logs | API / worker log groups | Lambdaログ | 7日、`RETAIN` |
| 監視 | SNS、alarms、dashboard（任意） | 障害通知 | contextで有効化 |
| IAM | Lambda roles、GitHub deploy role | 実行・OIDC | stack管理と外部管理が混在し得る |

## リージョン

- 主スタック: `ap-northeast-3`
- Bedrock Runtime既定: `us-east-1`
- 元環境のAWS account: `437089831576`（記録目的。別accountへ復元可能）

## 保持とバックアップ

低コスト優先の既定ではS3 versioning、DynamoDB PITR、監視は無効です。S3、DynamoDB、Cognito、主要Log Groupには `RemovalPolicy.RETAIN` が設定されています。`cdk destroy` は入口と計算資源を消しますが、保存データを消しません。

公開アーカイブに利用者データや秘密値は含めません。データごと移行する場合は、削除前にS3、DynamoDB、Cognitoのデータを暗号化された非公開保管先へexportしてください。
