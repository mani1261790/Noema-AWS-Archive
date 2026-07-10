# Noema AWS Archive Docs

このディレクトリは、退役済みAWS版Noemaの実装・運用・データ仕様を保存します。

## 復元と退役監査

1. [AWS_ARCHITECTURE.md](./AWS_ARCHITECTURE.md): AWSサービス、依存関係、保持ポリシー
2. [RESTORE.md](./RESTORE.md): 新しいAWS環境へ復元する手順
3. [GITHUB_ACTIONS.md](./GITHUB_ACTIONS.md): OIDC、Environment、Variables、Secretsの再設定
4. [LIVE_RESOURCE_INVENTORY.md](./LIVE_RESOURCE_INVENTORY.md): 退役前の実環境記録
5. [DECOMMISSION.md](./DECOMMISSION.md): 削除順序、残存確認、実施結果

## 実装リファレンス

- [system-architecture.md](./system-architecture.md): Next.js、static app、AWSの構成
- [openapi.yaml](./openapi.yaml): Next.js公開API
- [data-model.md](./data-model.md): MVPデータモデル
- [data-model-v2.md](./data-model-v2.md): データモデル再設計メモ
- [content-sources.md](./content-sources.md): 教材ソースとライセンス管理
- [glossary.md](./glossary.md): 用語辞書
- [noema-style-guide.md](./noema-style-guide.md): 旧UIガイド

## 旧運用資料

- [operations/aws-setup.md](./operations/aws-setup.md)
- [operations/runbook.md](./operations/runbook.md)
- [operations/dev-loop.md](./operations/dev-loop.md)
- [mvp-roadmap.md](./mvp-roadmap.md)

`openapi.yaml` はNext.js側の契約です。Lambda API（`infra/lambda/api.ts`）はOpenAPI化されていません。
