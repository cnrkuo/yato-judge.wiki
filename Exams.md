# 建立與管理考試

先[準備題目與測試資料](https://github.com/cnrkuo/yato-judge/wiki/Problems)，並[建立學生帳號](https://github.com/cnrkuo/yato-judge/wiki/Students)。學生擁有站台帳號後，仍須報名個別考試，或由管理員加入名單。

## 排定時間、報名與計分規則

用管理員帳號開啟「Contests」→「New contest」。填寫「Title」，可在「Description」用 Markdown 撰寫考試說明。任何能開啟考試頁的人都看得到說明，請勿在此放考試密碼或未公開的題目內容。

在「Starts」與「Ends」填寫開始及結束時間，以表單顯示的站台時區為準（例如 `Asia/Taipei`），結束時間必須晚於開始時間。考試頁會依時間自動從「Upcoming」切到「Running」，再切到「Ended」，無須手動開考或收卷。

| 欄位 | 如何設定 |
| --- | --- |
| 「Rules」 | `ICPC — solved count, then penalty time` 先比較解題數，解題數相同才比較罰時。`IOI — sum of best scores` 將每題最高得分相加，適合計入部分分數。 |
| 「Penalty per rejected attempt (minutes)」 | 只用於 ICPC。每道解出的題目以開考至首次 AC 的時間，加上該題先前每次失敗嘗試的罰時，新考試預填 20 分鐘。 |
| 「Allowed languages」 | 至少勾選一種語言。全選表示不限語言，之後新增的語言也可使用。限制適用於考試期間該計分的提交，即使學生從站台題庫進入，而非從考試頁開題。 |
| 「Submission cooldown (seconds)」 | 兩次提交之間的最短等待秒數，`0` 表示不必等待，留白沿用站台設定（預設 60 秒）。管理員不受等待時間限制。 |
| 「Scoreboard freeze (minutes before the end)」 | 指定結束前幾分鐘開始封榜，新考試預填 60 分鐘。若不需封榜，填 `0`。 |

若同一筆提交同時計入多場進行中的考試，語言須獲得每場考試允許，等待時間則取其中最長的秒數。

用「Registration」選擇報名方式：

| 選項 | 學生如何加入 |
| --- | --- |
| `Open to every user` | 登入後在考試頁按「Register」，立即加入。 |
| `Requires the contest password` | 登入後輸入「Contest password」並按「Register」。請在建立考試時填寫密碼，再另行通知學生。 |
| `Requires approval by an administrator` | 登入後按「Register」送出申請，須等管理員核准。 |
| `Closed — administrators add participants` | 學生無法自行報名，由管理員逐一加入。 |

## 排列題目與分配變體

在「Problems」選擇題位後，可用題名、標籤或題號搜尋題目，選取結果即可加入。已有題目的題位也會提示標籤相近的題目。若已知道題號，可直接輸入，每行寫 `題位 題號 [狀態]`，例如：

```text
A 12
A 15
B 20
C 9 readonly
```

排行榜依題位首次出現的順序排列，每個題位佔一欄，同一題號只能在同一場考試出現一次。省略狀態時，學生在考試期間可以閱讀並提交。加上 `readonly`，考試只開放閱讀，不另授予提交權限。若題目本身已開放考試之外提交，學生仍可依題目原有權限提交，因此唯讀考題也應關閉題目本身的提交開關。`hidden` 則不讓學生從考試中看到該題，但仍佔一個變體位置。考前應檢查題目的可見範圍及考試之外的提交開關，不要把考試設定當成收回題庫權限的方式。

上例的 A 題位有兩個變體，學生只會分到其中一題，排行榜也只計入分到的那題。系統從學生帳號的第一個允許位址取得主機編號，IPv4 取最後一段，IPv6 取最後一組。若設定的是網段，取網段的起始位址，與學生當下登入的 IP 無關。

系統以主機編號除以變體數的餘數分配，餘數 `0` 對應第一個變體。因此，若[帳號允許的位址](https://github.com/cnrkuo/yato-judge/wiki/Students)分別是 `192.168.222.26` 和 `192.168.222.27`，兩人會分到第 12 題和第 15 題。沒有設定允許位址時，一律分到第一個變體。若學生分到標記 `hidden` 的變體，該題位對這名學生不顯示，也不計分。

核對時間、報名方式和題序，再按「Create contest」。從考試頁按「Edit」可回到設定，改動後按「Save contest」。

## 開考前核對名單及學生畫面

在考試頁按「Edit」，到「Participants」核對名單。待審核的學生顯示為「Pending approval」，將該列的「State」改成「Accepted」後按該列的「Save」。若須手動加入，在「Add a user by id」填學生帳號的數字 ID，再按「Add as accepted」。

「Accepted」、「Unofficial」及「Hidden (test account)」都能參加考試。「Unofficial」會列在榜上並標記為非正式參賽者，「Hidden (test account)」的列只對該帳號本人與管理員顯示。「Pending approval」、「Rejected」與「Disqualified」無法以參賽者身分進入考試。

正式考試前，另開一場短測試，用學生帳號在預定的教室電腦試一次登入、報名、開題和提交。管理員可以提早看到考題，且不受提交等待時間限制，不能只用管理員帳號確認設定。若有變體或登入來源限制，請用不同座位的學生帳號確認分題及登入結果。

## 考試當天開題、提交與看榜

1. 請學生登入站台並開啟考試頁。開考前可以報名，但未開始時不會對學生顯示考試題目。狀態轉為「Running」後，已取得參賽資格的學生即可從考試頁的「Problems」開題。若看不到題目，先核對時間、報名狀態及題目變體，再檢查帳號與允許位址。
2. 學生在題目的「Submit a solution」選擇允許的語言，貼上程式後按「Submit」，即可在提交頁查看排隊、判題中及判定結果，也可從考試頁的「My submissions」查看自己的紀錄。若多名學生的提交一直停在排隊，請先[檢查判題機器](https://github.com/cnrkuo/yato-judge/wiki/Judges)是否上線並支援考試指定的語言。
3. 點「Scoreboard」監看成績，考試期間每 20 秒更新一次。ICPC 以首次 AC 為準，IOI 以每題最高得分為準，首次 AC 之後對同題的提交不再計入。排隊中、判題中、編譯錯誤（CE）、判題錯誤（JE）和計分錯誤（SE）都不算嘗試次數。排行榜自開考後對訪客開放，即使報名採密碼或邀請制也是如此。

## 考後解封與匯出成績

結束時間一到，系統停止計入新提交。若題目本身未向學生開放，考試結束後學生也不能再靠參賽資格開啟題面。先等最後一批提交完成判題，有重判的話，也等重判結果出來再確認成績。

封榜後，非管理員的排行榜不計入封榜期間提交的結果，但學生仍能看自己的提交結果，管理員也能看完整成績。考試結束不會自動解封。要公布最後成績，請在「Edit」把「Scoreboard freeze (minutes before the end)」改為 `0`，按「Save contest」，再以非管理員身分查看公布的榜單。

回到「Scoreboard」按「Download CSV」即可下載供試算表使用的成績。匯出內容依下載者的可見權限而定，管理員版可能包含 `Hidden (test account)` 的成績，封榜時由非管理員下載的版本則不含封榜期間的成績。對外提供檔案前，請確認下載版本和榜單一致。
