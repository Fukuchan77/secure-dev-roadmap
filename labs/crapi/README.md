# OWASP crAPI（API セキュリティの演習環境）

crAPI（completely ridiculous API）は、BOLA、BFLA、マスアサインメント、JWT の検証不備、過剰なデータ露出、レート制限の欠如などを安全に試せる、意図的に脆弱な API です。

## 起動（2026-10 時点の公式手順）

docker-compose.yml を単体でダウンロードする旧手順から、**リポジトリの zip を取得して `deploy/docker` で起動する**手順に変わりました。docker compose 1.27.0 以上が必要です。

```bash
curl -L -o /tmp/crapi.zip https://github.com/OWASP/crAPI/archive/refs/heads/main.zip
unzip -q /tmp/crapi.zip -d /tmp && cd /tmp/crAPI-main/deploy/docker
docker compose pull
docker compose -f docker-compose.yml --compatibility up -d
# Web: http://127.0.0.1:8888   メール（MailHog）: http://127.0.0.1:8025
```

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
