## ディレクトリ構成

```
.
├── api/                # 外部インターフェース定義 (S3互換 API, gRPC定義)
├── cmd/                # 各コンポーネントの実行バイナリ
│   ├── gateway/        # API Gateway: リクエスト受付、データ分割、ノード差配
│   ├── storage-node/   # Storage Node: 各Podでの物理ディスクI/O管理
│   ├── dashboard-api/  # Dashboard API: 監視データ・監査ログの提供
│   └── load-gen/       # Load Generator: 自作負荷試験ツール
├── internal/           # コアロジック (外部非公開)
│   ├── encoder/        # Erasure Coding (消失訂正符号) 実装
│   ├── metadata/       # メタデータ管理 (DB / KVストアとの対話)
│   ├── storage/        # 各ノード上のファイルシステム操作
│   ├── monitor/        # Kubernetesリソース監視・メトリクス収集
│   └── audit/          # 監査ログの収集・永続化
├── web/                # 監視用フロントエンド (React / Next.js)
│   └── src/            # ノード状態、CPU/メモリ、性能デグレの可視化
├── deployments/        # Kubernetes マニフェスト (StatefulSet, Service, Job)
├── test/               # テスト基盤
│   ├── load/           # 負荷試験シナリオ・ベンチマーク
│   └── integration/    # 障害シミュレーション・データ復旧テスト
└── scripts/            # ビルド、デプロイ、プロファイリング補助スクリプト
```