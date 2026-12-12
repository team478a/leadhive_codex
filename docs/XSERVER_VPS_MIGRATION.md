# RenderからXServer VPSクラウドへの移行

Ubuntu 24.04のVPS 1台で、Caddy、Web、API、PostgreSQL 16をDocker Composeで運用します。通常ワーカーとブラウザーワーカーは、それぞれ必要になった段階で起動できます。公開ドメインは現行の `app.leadhive.work` を引き継ぐ想定です。

## 購入後に揃える情報

- VPSの公開IPv4、SSHユーザー名、SSH公開鍵を登録できる管理画面。Ubuntu 24.04と[Dockerセットアップ](https://vpscloud.xserver.ne.jp/support/manual/man_setupscript_docker.php)を選ぶと、Composeも入ります。
- RenderのWeb・API・ワーカー・DBを管理できる権限。Dashboardで稼働中のコミット、PostgreSQLのメジャーバージョン、ディスク使用量、現在の環境変数と機能フラグを確認します。PostgreSQLが16以外なら、復元先のイメージとクライアントのバージョンを先に合わせます。
- `app.leadhive.work` のDNS編集権限。既存レコードの種類・値・TTLと、メール配信サービスなどのWebhook登録先を控えます。
- Renderの `SETTINGS_ENCRYPTION_KEY` と、環境変数で管理しているAPIキーやメール設定。値はVPS上で入力し、アクセス制限した保管先にも控えます。

## VPSの準備とリハーサル

SSH鍵でログインし、XServerのパケットフィルターでSSHを作業元IPに絞ります。切り替え時にはTCP 80・443を公開できるようにします。Composeがホストに公開するのはCaddyの80・443です。DBとAPIはコンテナ内ネットワークで接続します。

Renderの稼働版を基準に、このVPS用ファイルを含むデプロイ対象コミットを決め、VPSに配置します。アプリも更新する場合は、先に復元コピーでAlembicの更新を確認します。以降のVPSコマンドはリポジトリ直下のBashで実行します。

```bash
umask 077
cp -n deploy/vps/vps.env.example .env.vps.rehearsal
chmod 600 .env.vps.rehearsal
openssl rand -hex 32
```

`.env.vps.rehearsal` を編集し、`COMPOSE_PROJECT_NAME=leadhive-vps-rehearsal`、`VPS_DOMAIN=localhost`、`VPS_BIND_IP=127.0.0.1` を設定します。`POSTGRES_PASSWORD` には生成した16進数の値、`SETTINGS_ENCRYPTION_KEY` にはRenderの既存キーを入れます。`WORKER_PAUSED=true` と `OUTBOUND_ENABLED=false` を使います。`$` を含む秘密値は、Composeによる変数展開を避けるため一重引用符で囲みます。

```bash
export VPS_ENV_FILE=.env.vps.rehearsal
export LEADHIVE_GIT_COMMIT="$(git rev-parse HEAD)"
dc() { docker compose --env-file "$VPS_ENV_FILE" -f compose.vps.yaml "$@"; }
dc --profile '*' config --quiet
dc build api web
dc up -d --wait db
```

### DBバックアップの転送と復元

Render Postgresの **Recovery → Create export** から論理バックアップを作成し、ダウンロードします。保存先には作業者だけがアクセスできる領域を使い、SSHでVPSに転送します。Render Dashboardのエクスポートはディレクトリ形式です。エクスポートできない場合はRenderの公式手順で `pg_dump -Fc` を使い、外部接続を許可するIPはエクスポート元に限定します。 [Renderのバックアップ・復元手順](https://render.com/docs/postgresql-backups)

Render Dashboardで取得した `.dir.tar.gz` は、VPS上で展開します。`<展開先>` は `toc.dat` が入っているディレクトリの実パスに置き換えます。

```bash
umask 077
mkdir -p "$HOME/leadhive-restore"
tar -xzf "$HOME/leadhive-render.dir.tar.gz" -C "$HOME/leadhive-restore"
dc cp '<展開先>' db:/tmp/render-export
dc exec -T db pg_restore -U leadhive -d leadhive --no-owner --no-privileges \
  --single-transaction --exit-on-error --format=directory /tmp/render-export
```

`pg_dump -Fc` で取得した `.dump` の場合は、展開の代わりに次を実行します。

```bash
dc exec -T db pg_restore -U leadhive -d leadhive --no-owner --no-privileges \
  --single-transaction --exit-on-error --format=custom < "$HOME/leadhive-render.dump"
```

どちらも空のDBが対象です。成功した復元をやり直す場合は、別のComposeプロジェクト名を使って新しいDBで試します。エラーが出た場合は解消してからアプリを起動します。

```bash
dc run --rm migrate
dc up -d --wait
dc ps
```

手元から `ssh -N -L 443:127.0.0.1:443 <SSHユーザー>@<VPSのIP>` を開くと、リハーサルを `https://localhost` で確認できます。Caddyが発行するローカル証明書のCAは、VPS上で `dc cp edge:/data/caddy/pki/authorities/local/root.crt ./localhost-ca.crt` で取得できます。SSHで手元にコピーし、APIの疎通は `curl --cacert localhost-ca.crt https://localhost/api/health` で確認します。Windowsでは `curl.exe` を使えます。ブラウザーでログインを試す場合は、このCAを検証用の信頼ストアに登録します。

- `/api/health` で `status` と `database` が `ok`、`api_commit` が対象コミットの先頭7文字であることを確認します。
- 既存ユーザーでログインし、案件、会社データ、履歴、管理画面の保存済み設定と権限を確認します。主要データの件数はRenderと比較します。
- 使用する場合は、`dc --profile browser build browser-worker` でブラウザーワーカーも切り替え前にビルドできます。確認中はワーカーを止めた状態で、VPSのメモリとディスク使用量を `docker stats --no-stream` と `df -h` で確認します。
- VPS本体からPyPIに接続でき、Docker内での取得だけがタイムアウトする場合は、ビルド時だけ `docker build --network host --build-arg "LEADHIVE_GIT_COMMIT=$LEADHIVE_GIT_COMMIT" -f backend/browser_worker/Dockerfile -t leadhive-vps-rehearsal-browser-worker .` を使えます。本番用にビルドする場合はイメージ名を `leadhive-vps-browser-worker` にします。
- リハーサル確認後は `dc down` でポートを解放します。復元済みのデータはリハーサル専用ボリュームに残ります。

## 本番切り替え

1. `deploy/vps/vps.env.example` から `.env.vps` を作り、権限を `600` にします。`COMPOSE_PROJECT_NAME=leadhive-vps`、`VPS_DOMAIN=app.leadhive.work` として、DB用の新しいパスワードと既存の暗号化キーを入れます。Render側で管理していた必要な設定をVPSへ入力します。`export VPS_ENV_FILE=.env.vps` で切り替え、リハーサルと同じコードで `dc build api web migrate`、`dc up -d --wait db` を実行します。
2. 利用停止時間を確保します。Render側で送信を停止し、実行中の収集・送信・ブラウザージョブが落ち着いたことを確認します。Render Dashboardで旧Web・全ワーカー・APIを一時停止し、DBを稼働させた状態で、Webhookを含む書き込み元が残っていないことを確認してから最終DBバックアップを取得します。停止したサービス、機能フラグ、保留中ジョブを控えます。 [Renderサービスの一時停止と再開](https://render.com/changelog/suspend-and-resume-services-in-bulk-from-the-render-dashboard)
3. 最終バックアップを本番用の空DBへ復元し、`dc run --rm migrate` を実行します。`dc up -d --wait api web` で起動し、`dc exec -T web wget -qO- http://127.0.0.1:8080/api/health` で転送とDB接続を確認します。ホストに向けた公開は次の工程です。
4. VPSのTCP 80・443を開け、`app.leadhive.work` のDNSをVPSのIPへ切り替えます。Renderを指すCNAMEや未使用の古いAAAAを残さないよう既存レコードを確認します。`dc up -d edge` でCaddyを起動し、`dc logs --tail=100 edge` と `curl -fsS https://app.leadhive.work/api/health` で証明書発行とHTTPSを確認します。ログイン・主要画面を確認した後に利用を再開します。 [Caddyの自動HTTPS](https://caddyserver.com/docs/automatic-https)
5. 保留ジョブを見直し、必要になった時点で `.env.vps` の `WORKER_PAUSED=false` を反映し、`dc --profile jobs up -d --wait api web edge worker` を実行します。ブラウザーワーカーが必要な場合は、稼働版の設定に合わせて `dc --profile browser up -d --wait api web edge browser-worker` を実行します。送信やWebhookは個別に確認して再開します。ログイン後の `/api/runtime-info` で必要なワーカーのハートビートとコミットを確認します。

### 切り戻しとバックアップ

- VPSで利用を再開する前なら、VPSの公開とワーカーを止め、元のDNSレコードとRender側の稼働状態へ戻せます。VPSで更新が始まった後は、両環境の書き込みを止め、VPS側で増えたデータと外部送信の履歴を照合してから切り戻しを判断します。
- 本番を安定運用できることとバックアップを復元できることを確認してから、旧Renderリソースの停止・解約を判断します。
- 定期運用では、次のようにDBの論理バックアップを取得し、VPSとは別の保存先にも暗号化して保管します。暗号化キーと必要な環境変数も別途保管します。取得したバックアップは別DBへの復元で定期的に確認します。

```bash
umask 077
mkdir -p backups
stamp=$(date -u +%Y%m%dT%H%M%SZ)
dump="backups/leadhive-$stamp.dump"
dc exec -T db pg_dump -U leadhive -d leadhive -Fc > "$dump.partial" &&
  mv "$dump.partial" "$dump"
```
