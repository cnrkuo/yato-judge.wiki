# 新增判題機器

[部署站台](https://github.com/cnrkuo/yato-judge/wiki/Deploy)時，Compose 預設會啟動一台內建判題機，每台判題機會依序處理提交，一次處理一筆。如果一台不敷使用，可在其他 Linux 主機啟動更多判題機。遠端判題機只需主動連到站台的 API，不需要開放入站連接埠，也不需要連 PostgreSQL 或 RabbitMQ。

## 登錄遠端判題機

在「Administration」找到「Judge machines」，在「New judge name」輸入尚未使用的名稱，例如 `judge-01`，按「Register judge」。立即將顯示的權杖存到該判題機的設定，畫面只會顯示一次。每台機器應使用自己的權杖，不要共用主站 `.env.production` 的 `JUDGE_TOKEN`，也不要將權杖寫入版本庫。若遺失或洩漏，請刪除該機器的登錄，重新登錄並換用新權杖。

## 設定遠端判題連線

正式部署預設把 API 繫結在主站的 `127.0.0.1:3001`。若主站有 HTTPS 反向代理，可保留這個繫結，在代理上設定判題專用的 HTTPS 網址，將 `/judge/` 原樣轉送到 `http://127.0.0.1:3001`。以下是放在 Nginx HTTPS `server` 區段內的轉送範例。請使用判題機信任的憑證，並在防火牆或代理上只允許判題主機的來源位址。

```nginx
location /judge/ {
    proxy_pass http://127.0.0.1:3001;
    proxy_set_header Authorization $http_authorization;
    proxy_read_timeout 60s;
    client_max_body_size 16m;
}
```

代理須保留 `Authorization` 標頭，不可把請求導向登入頁。判題機不會跟隨重新導向，請直接填寫最終的 HTTPS 網址。長輪詢預設等待 25 秒，API 最長允許 30 秒，代理的讀取逾時須留有餘裕，也須容許判題報告和測試資料傳輸。

如果沒有 HTTPS 代理而使用受控的加密私有網路，例如 VPN，可在主站的 `.env.production` 將 `API_BIND` 設為主站的私有網路 IP，視需要指定 `API_PORT`（預設 `3001`），再執行 `sh docker/prod.sh` 套用。只允許判題主機連入這個連接埠。不要在公網開放未加密的 API，判題機會在請求中傳送權杖。

## 使用發行版映像檔啟動

在遠端主機安裝 Docker 與 Compose，準備支援使用者命名空間與 cgroup v2 的 Linux 環境。若使用 Ubuntu 24.04 或更新版本，請先依[快速部署及設定](https://github.com/cnrkuo/yato-judge/wiki/Deploy)完成判題主機的 AppArmor 設定。從與主站相同版本的 [GitHub Releases](https://github.com/cnrkuo/yato-judge/releases) 下載並解開發行套件，在含有 `judge/seccomp.json` 的 `yato/` 目錄新增 `compose.judge.yaml`：

```yaml
services:
  judge:
    image: ghcr.io/cnrkuo/yato-judge/judge:${YATO_TAG:?set YATO_TAG}
    restart: unless-stopped
    env_file: judge.env
    cap_drop: [ALL]
    cap_add: [SYS_ADMIN, CHOWN, SETUID, SETGID, SETPCAP]
    security_opt:
      - no-new-privileges:true
      - seccomp=./judge/seccomp.json
      - apparmor=unconfined
      - systempaths=unconfined
    mem_limit: 4g
    pids_limit: 1024
    volumes:
      - judge_work:/var/lib/yato-judge

volumes:
  judge_work:
```

同目錄建立僅自己可讀寫的 `judge.env`，填入 `YATO_API_URL` 和 `YATO_JUDGE_TOKEN`。`YATO_API_URL` 是 API 基底網址，例如 `https://judge-api.example.org` 或經 VPN 存取的 `http://10.9.0.1:3001`，不要加 `/judge` 或 `/judge/fetch`。`YATO_JUDGE_TOKEN` 填剛登錄的權杖。另在同目錄的 `.env` 設定 `YATO_TAG` 為主站發行版版本號，映像檔標籤不含 `v`。如果主站升級，請依[更新站台與編譯器](https://github.com/cnrkuo/yato-judge/wiki/Update)換用同版映像檔與 seccomp 設定檔。

```sh
docker compose -f compose.judge.yaml pull judge
docker compose -f compose.judge.yaml up -d judge
docker compose -f compose.judge.yaml logs -f judge
```

保留以上正式部署使用的 capability 清單及自訂 seccomp 設定，不要改用 `privileged: true`、`seccomp=unconfined`，也不要掛載宿主機的 Docker socket。`apparmor=unconfined` 與 `systempaths=unconfined` 是本專案支援的容器設定，判題仍由 nsjail 隔離。容器入口程式短暫以 root 初始化工作目錄並委派 cgroup v2，再卸除 capabilities，以非特權使用者執行判題程式。若無法委派 cgroup，日誌會警告，判題仍可透過其他資源限制執行，但超出記憶體的程式可能判為 RE，而非 MLE。不應把有此警告的機器直接用於正式考試，請先修正主機的 cgroup 設定。

## 確認上線與支援語言

回到「Judge machines」，看該列的「Status」是否為「Online」，再檢查「Languages」與「Last seen」。判題程式啟動時會先測試 nsjail，再在沙箱內編譯並執行各語言的範例。工具鏈探測失敗的語言不會回報給 API，這台機器也不會收到該語言的提交。若「Languages」缺少預期的語言，先看容器日誌中的探測錯誤，再用該語言試交一題確認結果。

「Offline」表示 API 超過約 30 秒未收到判題機的取件請求。若一直無法上線，先看日誌，確認 API 網址、網路與 HTTPS 憑證，再檢查權杖與登錄狀態。若顯示「Disabled」，請用「Enable」重新開放該權杖。要暫停一台機器，可用「Disable」阻止它再通過驗證，若要維護主機，請停止容器。永久移除時，點「Delete」並確認「Delete judge」，原權杖便無法再驗證。未完成的提交可由系統重新排入佇列。

## 視需要調整設定

預設映像檔可直接使用，不需要另外建立判題設定檔。若要調整語言指令、工作目錄或輪詢時間，可將可讀取的 JSON 設定檔唯讀掛載到容器內，再於服務設定中指定 `command: ["yato-judge", "--config", "/etc/yato-judge/config.json"]`。設定檔允許註解，載入順序為內建預設值、設定檔，再由環境變數 `YATO_API_URL`、`YATO_JUDGE_TOKEN`、`YATO_CGROUP_ROOT` 覆寫相應欄位。自訂 `languages` 中的某項語言時，要提供該語言完整的設定，系統不會把個別欄位與預設值合併。一般容器部署應讓入口程式決定 `YATO_CGROUP_ROOT`。
