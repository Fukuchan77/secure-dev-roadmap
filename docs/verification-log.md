# 検証ログ（2026-10-11）

旧版の各記載がどう判定されたか、そして**何を一次情報で確認し、何が未確認か**を記録しています。

## 判定の一覧

| 旧版の記載 | 判定 | 対応 |
|---|---|---|
| JPCERT-AT-2026-0030 の引用 | ✅ 実在する。表現は一部修正 | 正式タイトルとケース A〜D に合わせた。「ハードコードされた API キー」は原文の表現に修正し、「窃取した API キーの使用」を追記 |
| 金融庁「ITレジリエンスに関する分析レポート」 | ⚠ 名称を修正。要点の一部は確認できず | 正式名称に修正。「データ保有の最小化」と「ネットワーク分離」は同レポート内に確認できなかったため、JPCERT の推奨として記載 |
| Black Hat Python 2nd の章構成 | ✅ おおむね正しい | 全章の対応表に拡充した |
| OWASP Top 10（2021） | ❌ 古い | 2025年版に全面改訂 |
| OWASP API Security Top 10 | ✅ 2023年版が最新 | API6〜API10 を追記 |
| `pnpm.overrides`（package.json） | ❌ v11 以降は読まれない | `pnpm-workspace.yaml` に移した |
| `pnpm audit` のオプション | ✅ 有効 | `--fix=update`、`--ignore`（GHSA ID）、`audit.level` と `audit.ignore` を追記 |
| `pip-audit` のオプション | ✅ 有効 | `-s osv` と、`uv audit` との併用を追記 |
| `actions/checkout@v4`、`pnpm/action-setup@v3`、`setup-python@v5`、`zaproxy/action-baseline@v0.12.0` | ❌ 古く、タグ参照 | 最新版を**コミット SHA で固定** |
| OWASP ZAP、`owasp/zap2docker` | ❌ 名称とイメージが古い | ZAP、`ghcr.io/zaproxy/zaproxy:stable` に変更 |
| OWASP Top 10 for LLM | ✅ 2025年版 | Agentic Top 10 2026 を追加 |
| Microsoft Agent Governance Toolkit | ✅ 実在する（MIT、v4.0.0） | 機能と注意点を記載 |
| 思考過程（CoT）を監査ログに保存 | ⚠ 推奨しない | 入力・ツール呼び出し・結果・承認の記録に変更 |
| Nginx の `listen ... http2` | ❌ 非推奨の書式 | `http2 on;` に変更 |
| UA による攻撃ツールの検知 | ⚠ 補助にとどまる | 振る舞いの検知を主軸にした |
| crAPI の起動手順 | ⚠ 手順が変更された | zip を取得して `deploy/docker` で起動する手順に更新 |

## Claude が直接確認したこと（2026-10-11）

- **GitHub Actions の SHA**：`git ls-remote` で各リポジトリの最新リリースタグを取得しました。注釈付きタグは `^{}` で参照先のコミットまでたどっています。
- **Action の入力パラメータ**：`zaproxy/action-baseline`、`zizmor-action`、`harden-runner`、`pnpm/action-setup` の `action.yml` を読み、入力名と既定値を確認しました。ZAP の Action は `--network="host"` で起動するため、サービスコンテナに `localhost` で届くことも確認しています。
- **pnpm**：pnpm.io で 12.x のドキュメント（`audit.level`、`audit.ignore`、`minimumReleaseAge` など）と、12.0 の破壊的変更を確認しました。npm の `latest` タグはまだ 11 系を指しています。
- **参考リポジトリ**：すべてのリポジトリが存在することを確認し、最終コミット日を取得しました。PyRIT と damn-vulnerable-llm-agent の移転、Agent Governance Toolkit が MIT ライセンスであること、ASVS 5.0 のタグがあることも確認しています。
- **実装例**：`examples/` のテストをローカルで実行し、すべて通ることを確認しました（Python 3.13 で17件、Node.js 22 で20件）。
- **Nginx 設定**：nginx 1.31.7 をソースからビルドし、`config/nginx/api.conf` を読み込ませて動作を確認しました。`nginx -t` の構文チェックに加え、次の挙動を実際のリクエストで確かめています。
  - `/.env` と `*.sql` は 404
  - `/admin/` と `/metabase/` は 403
  - ログインは6回目の後、7回目から 429
  - HTTP から HTTPS への 301 リダイレクト
  - セキュリティヘッダーの付与
- **検知 SQL**：PostgreSQL 16 にテストデータを投入して `detection/queries/*.sql` を実行し、想定した行だけが検出されることを確認しました。管理者による正規の操作や、無害なクエリは検出されません。
- **ワークフロー**：actionlint 1.7.12 の指摘はゼロです。zizmor 1.30.1（offline）も既定の設定では指摘ゼロです。pedantic の設定では、DAST のサービスイメージがダイジェストで固定されていないという指摘が1件だけ残ります（Docker Hub に接続できずダイジェストを取得できなかったため。コメントで明記しています）。

## 二次情報のみ、または未確認のもの（教材に載せる前に一次情報で確認してください）

- OWASP Agentic Top 10 v2.01（2026-06）への更新
- Checkmarx 関連の Action への TeamPCP による侵害
- GitHub ホストランナーでの Node 20 廃止の正確な日付
- 国内企業のランサムウェア被害事例の詳細（各社の適時開示で確認）
- 金融庁 2026年版レポートの数値（第2編の一次 PDF で確認）
- Black Hat Python 日本語版の章題
- nginx、RFC 8725、RFC 9700 の各節（確立した仕様ですが、今回は公式ページを再取得していません）

## SHA の更新手順

```bash
# 例：checkout の最新タグとコミット SHA
git ls-remote --tags --sort=-v:refname https://github.com/actions/checkout | grep -E 'refs/tags/v[0-9]+\.[0-9]+\.[0-9]+(\^\{\})?$' | head -2
```

通常は Dependabot（`.github/dependabot.yml`）の PR に任せてください。手で書き換えるのは、Dependabot が対応していないときだけにします。
