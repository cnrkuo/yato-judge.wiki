# 快速部署及設定

在一台 Linux 伺服器上部署時，Docker Compose 會啟動網站（`web`）、API、PostgreSQL、RabbitMQ 和內建評測機（`judge`）。以下指令在伺服器上執行。請先安裝 Docker 與 Docker Compose，確認目前帳號能使用 Docker，並準備指向伺服器的網域名稱及 HTTPS 反向代理。

## 下載正式發行包

到 [GitHub Releases](https://github.com/cnrkuo/yato-judge/releases) 選擇版本，下載附件 `yato-vX.Y.Z.tar.gz`，不要下載 GitHub 自動產生的原始碼壓縮檔。發行包只有 Compose 設定、啟動腳本與評測機需要的 seccomp 設定等檔案，啟動時才會向 GitHub Container Registry 下載容器映像。

評測需要上游發布的 `ghcr.io/cnrkuo/yato-judge/judge:X.Y.Z` 映像，裡面已包含 GCC、G++、Clang、libc++ 和 Python 3，不必在主機上另裝編譯器。版本標籤出現不代表發布已完成。請等正式發行附件與相同版本的 `judge` 映像都可下載再部署。如果拉取映像時回報找不到標籤且發布尚未完成，等上游發布後再試，不要用其他版本的映像替代。已有站台請按[更新與備份](https://github.com/cnrkuo/yato-judge/wiki/Update)的步驟操作。

## 準備評測主機並啟動

Ubuntu 24.04 及之後的版本預設透過 AppArmor 限制非特權使用者命名空間，評測沙箱無法啟動。若主機使用這些版本，先由主機管理員套用下列系統設定。此變更影響整台主機，有遠端評測機時也要在需要的評測主機上設定。

```sh
echo 'kernel.apparmor_restrict_unprivileged_userns = 0' | sudo tee /etc/sysctl.d/99-yato.conf
sudo sysctl --system
```

在預定長期存放站台的目錄解壓縮，將 `X.Y.Z` 換成下載的版本號，再啟動：

```sh
tar -xzf yato-vX.Y.Z.tar.gz
cd yato
sh docker/prod.sh
```

第一次執行會下載映像，並建立僅擁有者可讀寫的 `.env.production`，其中有資料庫和訊息佇列的密碼、網站工作階段與代理所需的密鑰，以及內建評測機的權杖。請妥善備份，不要公開或提交到版本控制。日後啟動會沿用這份檔案，若檔案遺失而資料庫磁碟區仍存在，腳本會拒絕產生一組新密碼。

## 設定加密反向代理

預設網站只發布在 `127.0.0.1:3000`。保留 `COOKIE_SECURE=true`，讓瀏覽器只透過 HTTPS 傳送登入 Cookie。以下是反向代理與 Docker 位於同一台伺服器時的 Caddy 範例，請換成自己的網域：

```caddyfile
yato.example.net {
    request_body {
        max_size 256MB
    }

    reverse_proxy 127.0.0.1:3000
}
```

代理需轉送訪客 IP，登入頻率限制與 IP 限制才會按訪客判斷。同一台主機上的 Caddy 搭配預設 `WEB_BIND=127.0.0.1`，不必另設 `TRUSTED_PROXIES`。如果代理在別台主機或另一個容器，或你改用較寬的 `WEB_BIND`，請在 `.env.production` 設定 `TRUSTED_PROXIES` 為代理的 IP 或網段，並再次執行 `sh docker/prod.sh`。代理若在別台主機，請只讓代理能連到網站的發布連接埠。不要將資料庫或 RabbitMQ 對外公開，有外部評測機時只開通必要的 API 路徑，見[評測機](https://github.com/cnrkuo/yato-judge/wiki/Judges)。

## 調整站台設定

首次啟動後，可在 `.env.production` 調整下列設定，存檔後在 `yato` 目錄重新執行 `sh docker/prod.sh`。設定網站名稱或時區時，保留腳本產生的密碼與權杖。

| 設定 | 預設值 | 用途 |
| --- | --- | --- |
| `SITE_NAME` | `YATO Judge` | 網站顯示名稱。 |
| `SITE_TIMEZONE` | `Asia/Taipei` | 考試表單解讀日期與時間的時區。 |
| `WEB_BIND`、`WEB_PORT` | `127.0.0.1`、`3000` | 反向代理要連線的網站位址與連接埠。 |
| `MAX_UPLOAD_MB` | `256` | 題目上傳的大小上限，反向代理也需允許相應的請求大小。 |

## 確認服務並註冊站台擁有者

在解壓後的 `yato` 目錄執行：

```sh
docker compose -f compose.prod.yaml --env-file .env.production ps -a
docker compose -f compose.prod.yaml --env-file .env.production logs --tail=50 judge
```

確認五項服務都在執行，並在 `judge` 啟動紀錄查看沙箱檢查結果與可用語言。若評測機不在執行，先從同一份紀錄找原因，不要略過沙箱檢查。

開啟 `https://你的網域/register` 註冊，第一個註冊帳號會成為站台擁有者，請在把網址交給學生前完成。登入後開啟 `/admin`，確認內建評測機已上線，再開始[新增學生](https://github.com/cnrkuo/yato-judge/wiki/Students)或[建立題目](https://github.com/cnrkuo/yato-judge/wiki/Problems)。
