# github-rag-mcp

Cloudflare Workers + Vectorize による、GitHub issue/PR/release/docs のセマンティック検索 MCP サーバー。

[github-webhook-mcp](https://github.com/Liplus-Project/github-webhook-mcp)（プッシュ型通知）の対となるプロジェクト。両者を組み合わせることで、AI に GitHub プロジェクトの完全な状態を提供する。

## アーキテクチャ

```
┌──────────────────────────────────────────────────────────────┐
│  Cloudflare Workers                                          │
│                                                              │
│  ┌───────────┐  ┌──────────────────┐  ┌───────────────┐     │
│  │ MCP Server│  │ Webhook Receiver │  │ OAuth Provider│     │
│  │ (tools)   │  │ (real-time)      │  │ (GitHub App)  │     │
│  └─────┬─────┘  └────────┬─────────┘  └───────────────┘     │
│        │                 │                                    │
│        │        ┌────────▼─────────┐  ┌────────────┐        │
│        │        │ Embedding        │  │ Cron Poller│        │
│        │        │ Pipeline         │  │ (hourly    │        │
│        │        │                  │  │  fallback) │        │
│        │        └────────┬─────────┘  └─────┬──────┘        │
│        │                 │                  │                │
│  ┌─────▼─────────────────▼──────────────────▼──────┐        │
│  │              Durable Object                     │        │
│  │           (issue/PR state store)                │        │
│  └─────┬──────────────┬───────────────────────────┘        │
│        │              │                                      │
│  ┌─────▼─────┐  ┌────▼──────┐                              │
│  │ Vectorize │  │Workers AI │                              │
│  │ (search)  │  │ (BGE-M3)  │                              │
│  └───────────┘  └───────────┘                              │
└──────────────────────────────────────────────────────────────┘
         ▲               ▲                    ▲
         │ MCP protocol  │ Webhook POST       │ GitHub API
         │               │                    │
    Claude Code /   GitHub webhook       GitHub App
    liplus-desktop  delivery             Installation
```

- **Webhook Receiver** は GitHub からの webhook イベントをリアルタイムで受信し、即座にエンベディングパイプラインを通じてインデックスを更新する。
- **Cron Poller** は 1 時間ごとのフォールバックとして動作し、webhook 配信漏れや一時障害時のデータ整合性を保証する。
- **MCP Server** は MCP プロトコル上でセマンティック検索と構造化クエリを OAuth 2.1 認証付きで提供する。
- **Durable Object** は issue/PR メタデータを SQLite に格納し、高速な構造化検索を実現する。

## MCP ツール

| ツール | 説明 |
|--------|------|
| `search_issues` | セマンティック検索 + 構造化フィルタ（repo, state, labels, type 等） |
| `get_issue_context` | issue/PR の詳細 + 関連 PR・CI ステータス・サブ issue |
| `list_recent_activity` | トラッキング中リポジトリの最近の変更一覧 |

## インストール

[[インストールガイド|Installation-ja]] で完全なセットアップガイドを参照:

- Cloudflare リソースの作成（Vectorize, KV）
- GitHub App の登録と設定
- Worker のデプロイとシークレット設定
- Webhook セットアップ

## サポート

- GitHub Issues: https://github.com/Liplus-Project/github-rag-mcp/issues
- [[要件仕様|Requirements-ja]]

## 関連プロジェクト

- [github-webhook-mcp](https://github.com/Liplus-Project/github-webhook-mcp) — リアルタイム GitHub Webhook 通知 MCP
- [liplus-language](https://github.com/Liplus-Project/liplus-language) — Li+ 言語仕様

---

## Pages

- Installation: [[EN|Installation]] / [[JA|Installation-ja]]
- Requirements: [[EN|Requirements]] / [[JA|Requirements-ja]]
- Memory Philosophy: [[EN|Memory-Philosophy]] / [[JA|Memory-Philosophy-ja]]
