# OWASP crAPI（API セキュリティの演習環境）

crAPI（completely ridiculous API）は、BOLA、BFLA、マスアサインメント、JWT の検証不備、過剰なデータ露出、レート制限の欠如などを安全に試せる、意図的に脆弱な API です。

## 起動（2026-10 時点の公式手順）

docker-compose.yml を単体でダウンロードする旧手順から、**リポジトリの zip を取得して `deploy/docker` で起動する**手順に変わりました。docker compose 1.27.0 以上が必要です。

```bash
# サブシェルで実行する。途中で失敗したら、そこで止まり、元のディレクトリで docker compose を動かさない
(
  set -eu
  # 可変の main ブランチではなく、確認済みのコミットを取得して SHA-256 を照合する（サプライチェーン対策）
  CRAPI_SHA=700f03d12a392d9e408260b4beae72ed02a4a1a4
  CRAPI_ZIP_SHA256="<初回に取得して確認した値を記入>"   # 下の注を参照
  case "$CRAPI_ZIP_SHA256" in *[!0-9a-f]* | "") echo "CRAPI_ZIP_SHA256 が未記入です。下の注を参照" >&2; exit 1;; esac
  work="$(mktemp -d)"   # 予測可能な /tmp/crapi.zip ではなく、実行ごとの専用ディレクトリを使う
  curl -fsSL -o "$work/crapi.zip" "https://github.com/OWASP/crAPI/archive/${CRAPI_SHA}.zip"
  echo "${CRAPI_ZIP_SHA256}  $work/crapi.zip" | sha256sum -c -
  unzip -q "$work/crapi.zip" -d "$work"
  cd "$work/crAPI-${CRAPI_SHA}/deploy/docker"
  docker compose pull
  docker compose -f docker-compose.yml --compatibility up -d
)
# Web: http://127.0.0.1:8888   メール（MailHog）: http://127.0.0.1:8025
```

- **固定したコミット**: `700f03d`（2026-12-10 時点の `main` の先頭）。上流を更新するときは、差分を確認してから `CRAPI_SHA` と `CRAPI_ZIP_SHA256` を一緒に更新します。
- **ハッシュの記入**: 初回は、そのコミットの zip を取得して `sha256sum` の値をこのファイルに記入します。記入した値と一致しないアーカイブは使わず、未記入のままでは起動しません。
- **イメージの固定**: compose が取得するイメージのタグは、起動前に `deploy/docker/` の compose と `.env`（`VERSION` など）を確認し、`latest` ではなくリリース版に固定してください。

- **固定したコミット**: `700f03d`（2026-12-10 時点の `main` の先頭）。上流を更新するときは、差分を確認してから `CRAPI_SHA` と `CRAPI_ZIP_SHA256` を一緒に更新します。
- **ハッシュの記入**: 初回は、そのコミットの zip を取得して `sha256sum` の値をこのファイルに記入します。記入した値と一致しないアーカイブは使わないでください。
- **イメージの固定**: compose が取得するイメージのタグは、起動前に `deploy/docker/` の compose と `.env`（`VERSION` など）を確認し、`latest` ではなくリリース版に固定してください。

- 既定ではローカルホストにバインドされます。**`LISTEN_IP="0.0.0.0"` は、隔離されたネットワークの中でだけ**使ってください。
- 停止するとき：`docker compose -f docker-compose.yml --compatibility down --volumes`
- 最新の手順は https://github.com/OWASP/crAPI/blob/develop/docs/setup.md で確認してください。

## 演習の進め方（docs/09 の第2週）

| 演習 | crAPI での再現 | 修正パターン |
|---|---|---|
| BOLA（API1） | 車両 ID を書き換えて他人の位置情報を取得する | `examples/` の `get_document()`（所有者とテナントで検索） |
| BOPLA（API3） | 注文の更新で `status` や `quantity` を不正に変更する | `apply_profile_update()`（許可リスト、未知のキーは 400） |
| BFLA（API5） | 一般ユーザーで管理者向け API を呼び出す | `requires_role()`（fail-closed） |
| API4 | 大量のリクエストやページング上限の欠如 | `clamp_limit()` と `config/nginx/api.conf` のレート制限 |
| API2 | JWT の検証不備 | docs/07（alg の固定、`iss`・`aud`・`exp` の検証） |
