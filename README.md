# Noema AWS Archive

これは、2026年7月に退役した Noema の旧AWS版を、再現可能な形で保存する公開アーカイブです。現在の Noema 本体や `noema-learn.uk` の配信元ではありません。

このリポジトリには次を保存しています。

- Next.jsによるノートブック学習サイト
- 教材、課題、生成済み公開アセット
- Lambda、API Gateway、Cognito、DynamoDB、SQS、S3、CloudFrontを構築するAWS CDK
- Bedrock / OpenAIを使う質問応答処理とPython実行Lambda
- AWSへ復元するための手動GitHub Actions
- 元環境の設定記録、復元手順、退役手順

## 重要事項

- `Deploy Infra` と `Deploy Static Assets` は安全のため手動実行専用です。pushではAWSへ変更しません。
- GitHub Secrets、APIキー、Cognito利用者、DynamoDBの利用者データ、S3の実行時生成物は公開していません。
- CDKの一部リソースは `RemovalPolicy.RETAIN` でした。スタック削除だけでは完全退役にならないため、[退役記録](docs/DECOMMISSION.md)も参照してください。
- 同じリソース名やCognitoドメインを再利用できない場合は、復元時に別の `stage` / `cognitoDomainPrefix` を指定してください。
- 依存関係は当時の再現用に固定されており、既知のsecurity advisoryがあります。新しい本番環境へ復元する前にdependency更新とsecurity reviewが必須です。

## 最初に読むもの

1. [AWS構成](docs/AWS_ARCHITECTURE.md)
2. [復元手順](docs/RESTORE.md)
3. [GitHub Actions設定](docs/GITHUB_ACTIONS.md)
4. [退役前リソース記録](docs/LIVE_RESOURCE_INVENTORY.md)
5. [退役手順と結果](docs/DECOMMISSION.md)

## ローカル検証

```bash
npm ci
npm run check:catalog
npm run check:assessment-integrity
npm run typecheck
npm run build

cd infra
npm ci
npm run build
AWS_REGION=ap-northeast-3 AWS_DEFAULT_REGION=ap-northeast-3 \
  CDK_DEFAULT_ACCOUNT=123456789012 CDK_DEFAULT_REGION=ap-northeast-3 \
  npm run synth -- -c stage=dev -c frontendUrl=https://example.com
```

詳しい教材・API・データモデルの資料は [docs/README.md](docs/README.md) にあります。
