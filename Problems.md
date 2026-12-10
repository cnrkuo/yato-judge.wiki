# 上傳題目與測試資料

用管理員帳號開啟站台的「Problems」，輸入題目名稱，按「Create problem」。系統會開啟編輯頁，新題目預設不公開，也不開放一般學生提交。先填寫題面、上傳測試資料，再用參考解答確認結果。

## 撰寫題面與上傳附件

在「Statement and settings」填寫「Title」與「Statement」，在題面交代輸入格式、輸出格式、資料範圍及範例。題面支援 GitHub 風格的 Markdown、TeX 數學式（如 `$a+b$`）及程式碼區塊的語法醒目提示，但不支援直接嵌入原始 HTML。按「Save」儲存，再按「View problem」查看題面。

在「Attachments」選取檔案並按「Upload」，就能用相對檔名在題面引用，例如 `![示意圖](figure.png)` 或 `[下載範例](sample.txt)`。同名上傳會取代原附件。單檔上限為 32 MiB，檔名最多 64 個字元，只能使用英文字母、數字、`.`、`_` 和 `-`，且不能以 `.` 開頭。PNG、JPEG、GIF、WebP、PDF 與 TXT 可在瀏覽器內顯示，其他格式會下載。附件的可見範圍和題面相同，正式測試資料應放在「Testcases」，不要放在附件。

「Tags」可填逗號分隔的標籤，例如 `loops, easy`。只有管理員能看見標籤，可用來在題庫篩選題目，或在編輯考試時尋找相近的題目。

## 打包、上傳及核對測試資料

每筆測試資料是一對同名檔案：`<名稱>.in` 是輸入，`<名稱>.ans` 或 `<名稱>.out` 是預期輸出。將所有檔案打成一個 ZIP，再到「Testcases」選取該 ZIP，按「Upload testcases」。例如以下壓縮檔包含 3 筆測試資料，判題順序為 `1`、`2`、`10`：

```text
testdata.zip
├── 1.in
├── 1.ans
├── 2.in
├── 2.ans
├── 10.in
└── 10.out
```

- 系統忽略資料夾路徑，請讓每筆測試資料的名稱在整份 ZIP 中保持唯一。沒有配對的檔案會略過，若同名的 `.ans` 和 `.out` 同時存在，以 `.ans` 為準。找不到任何一對時，上傳會失敗。
- 上傳會合併資料，同名的測試資料會被取代，ZIP 中未列出的舊資料仍會保留。若要整批換掉，先備妥新版 ZIP，再按「Remove all」，確認「Remove all testcases」後立即上傳新版。沒有測試資料時，提交會得到 Judge Error（JE），請在開放學生作答前完成更換。
- 核對「Testcases」的筆數與順序，點選名稱預覽「Input」和「Answer」。預覽每個文字檔的前 64 KiB，若內容遭截斷，或檔案不是文字，請按「Download」下載完整檔案。

站台的上傳請求預設上限為 256 MiB，ZIP 解壓後不得超過上傳上限的 4 倍。若大檔上傳失敗，請一併檢查[反向代理](https://github.com/cnrkuo/yato-judge/wiki/Deploy)的請求大小上限。

## 設定執行限制與計分方式

「Time limit (ms)」和「Memory limit (MB)」分別限制每筆測試的 CPU 時間和記憶體，預設為 1000 ms 和 256 MiB（畫面填 `256`）。超過限制會分別得到 Time Limit Exceeded（TLE）或 Memory Limit Exceeded（MLE）。

「Scoring」有兩種模式：

| 模式 | 計分方式 |
| --- | --- |
| `Per testcase — 100 × passed ÷ total` | 預設模式。以 Accepted（AC）的筆數除以總筆數，再乘以 100。單筆測試只拿到部分分數時，不計入通過筆數。 |
| `Subtasks — a group scores only if all its testcases pass` | 分組計分，至少要設定一組。每組的得分是該組配分乘以組內最低的單筆得分比例。因此，使用能給部分分數的 Checker 時，即使未全數通過，也可能拿到該組的部分分數。未分到任何組的測試資料不計分。 |

選擇分組計分後，在「Subtasks」逐行填寫 `配分 筆數`。例如 `40 2` 和 `60 1` 分別佔一行，就會把上例的 `1`、`2` 分到 40 分組，把 `10` 分到 60 分組。分組依判題順序連續切分，不會依檔名中的前綴分組。新增或重新命名測試資料後，請再次核對分組界線及總筆數。

### 選擇如何比對輸出

未設定「Checker」時，系統會比對程式輸出與答案檔。「Exact output」預設勾選，空白與換行都必須相符，但 Windows 的 CRLF 與 LF 視為相同。取消勾選後，行尾空白和輸出末尾的空白行會忽略。若內容按空白切開後相同、只有排列格式不同，且未被上述規則忽略，會得到 Presentation Error（PE）。內容不同則是 Wrong Answer（WA）。

若題目接受多種正確答案、需要比較浮點誤差或要給部分分數，可在「Checker」填入 C++ 檢查程式，通常會使用 `testlib.h`。系統以 `checker <input> <output> <answer>` 執行，依序傳入測試輸入、學生輸出與預期輸出的檔案。用 `quitp` 可給單筆測試 0 到 1 的得分比例，若要讓部分得分計入題目總分，請用分組計分。判題結果可能顯示 Checker 的訊息，請勿在訊息中寫出答案或未公開的測試內容。若檢查程式本身失敗，結果會顯示 JE。

## 試判、開放提交與重判

1. 儲存題面及設定，並核對測試資料。到「View problem」以具備編輯權限的帳號提交參考解答，確認各筆判定及總分符合預期。若有自訂 Checker 或分組計分，也用可預期只拿部分分數或應判錯的程式各試一次。
2. 若供一般練習，在「Statement visible to」選「Everyone」，勾選「Open for submissions outside contests」，再按「Save」。題面若只供管理員查看，可選「Administrators」或更嚴格的「Only me and higher-ranked administrators」。用「Submitted source code visible to」另行設定程式碼是否公開，例如考題可保留預設的「Only its author and administrators」。
3. 若只供考試，保留題面不公開、考試之外不開放提交，接著到[建立與管理考試](https://github.com/cnrkuo/yato-judge/wiki/Exams)安排題目。考試進行期間，具參賽資格的學生可閱讀分配給自己的題目，並可提交未設為唯讀的題目。

若更新測試資料、資源限制、比對方式、Checker 或計分設定，需要讓舊提交套用新規則時，請在儲存及上傳完成後按「Rejudge all submissions」。這會把該題所有提交重新排入判題佇列，請等新結果出來再核對分數或匯出考試成績。
