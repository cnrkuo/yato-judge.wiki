# 更新站台與編譯器

請避開考試或大量繳交的時段更新。更新網站與 API 時，容器可能重建，API 啟動時也會自動套用資料庫遷移。先備份，再沿用原本的部署目錄更新。下列步驟適用於從[正式發行包部署](https://github.com/cnrkuo/yato-judge/wiki/Deploy)的站台。

## 等待上游版本發布

從 [GitHub Releases](https://github.com/cnrkuo/yato-judge/releases) 下載目標版本的 `yato-vX.Y.Z.tar.gz`。同一發行版的 `web`、`api`、`judge` 有各自的容器映像，發行包的 Compose 設定預設使用該版的數字標籤（例如 `1.2.3`，不含 `v`）。請等上游發布該版本的發行包，以及包含 GCC、G++、Clang、libc++ 和 Python 3 的 `ghcr.io/cnrkuo/yato-judge/judge:X.Y.Z`，再更新站台和遠端評測機。若目標映像還拉不到，先保留現行容器，等可下載再繼續。更新網站不會改動已在執行的遠端評測機，也不需要到主機或舊容器內手動安裝編譯器。

## 備份資料庫、題目檔案和密鑰

備份需包含 PostgreSQL（帳號、題目、繳交紀錄、考試和設定）、API 的題目檔案（測資及附件）和 `.env.production`。在預設 Compose 部署中，題目檔案位於 `yato_api_data` 磁碟區，容器內的路徑是 `/var/lib/yato/data`。自訂 Compose 專案名稱、磁碟區或 `DATA_DIR` 時，請以實際設定為準。只備份資料庫會漏掉測資和附件。請在沒有題目或資料異動時備份，並將備份存放在部署目錄以外的受保護位置。

以下範例在現有 `yato` 目錄執行，使用預設 Compose 專案與磁碟區。`mktemp` 會建立只有目前使用者能存取的目錄，請記下最後印出的路徑，並將備份移到安全的儲存空間。

```sh
backup_dir=$(mktemp -d "$HOME/yato-backup.XXXXXXXX")
docker compose -f compose.prod.yaml --env-file .env.production exec -T postgres \
  pg_dump -U yato -d yato -Fc > "$backup_dir/postgres.dump"
docker run --rm --mount type=volume,src=yato_api_data,dst=/data,readonly \
  --mount "type=bind,src=$backup_dir,dst=/backup" \
  docker.io/library/postgres:18-alpine tar -czf /backup/api-data.tar.gz -C /data .
cp -p .env.production "$backup_dir/"
printf '%s\n' "$backup_dir"
```

確認每個備份指令都成功再繼續。評測機的快取可從 API 重新下載，不必和上述資料一併備份。

## 原地更新站台

在原有 `yato` 目錄的上一層解壓縮新發行包，讓其中的 `yato/` 疊到原部署目錄。不要刪除 `.env.production`，也不要用 `docker compose down -v`，以免移除資料磁碟區。若已在環境中或 `.env.production` 自訂 `YATO_TAG` 或 `YATO_IMAGES`，先確認這些設定不會覆寫新發行包的映像版本或來源。

```sh
tar -xzf yato-vX.Y.Z.tar.gz
cd yato
docker compose -f compose.prod.yaml --env-file .env.production pull api web judge
sh docker/prod.sh
```

把 `X.Y.Z` 換成目標版本。若 `pull` 失敗，請先查看錯誤並確認版本和映像已發布，不要繼續執行啟動腳本。先下載再啟動也適用於重拉同一標籤的新版映像，因為只重啟舊容器不會換映像。

腳本等候服務就緒。完成後，確認服務狀態、網站頁尾版本與 `/admin` 裡的評測機狀態。若啟動失敗，先查 API 和 `judge` 的紀錄。若新版已套用資料庫遷移，不要假設換回舊映像就能復原，應保留並使用更新前的資料庫及題目檔案備份。

```sh
docker compose -f compose.prod.yaml --env-file .env.production ps -a
docker compose -f compose.prod.yaml --env-file .env.production logs --tail=100 api judge
```

## 逐台更新遠端評測機

內建評測機會隨站台更新。遠端評測機要到各自的主機更新，建議一次換一台，確認上線後再換下一台：

1. 在遠端主機先拉取 `ghcr.io/cnrkuo/yato-judge/judge:X.Y.Z`，將 `X.Y.Z` 換成目標版本，避免停止舊容器後才發現拉不到映像。
2. 用 Compose 部署時，將該機評測服務的 `image` 改成目標映像，再從該機的 Compose 專案執行 `docker compose up -d <服務名稱>`，將 `<服務名稱>` 換成實際名稱。若原本用 `docker run`，先正常停止舊容器，再用原本的啟動選項及新映像重建。保留原有的 `YATO_API_URL`、該機自己的 `YATO_JUDGE_TOKEN`、沙箱安全選項與工作磁碟區掛載，並使用與新版相符的 seccomp 設定。若原本用可變標籤且映像名稱未變，仍須先拉取，再重建容器。
3. 查看新容器的啟動紀錄，確認沙箱檢查成功，並到 `/admin` 確認該機已上線、顯示預期的語言。評測機只會回報通過啟動測試的語言，所以容器執行中不代表每個編譯器都能用。若某種語言不見了，先查遠端容器的紀錄，再更新下一台。

遠端評測機的連線及權杖設定見[評測機](https://github.com/cnrkuo/yato-judge/wiki/Judges)。
