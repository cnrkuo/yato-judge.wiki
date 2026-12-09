# YATO Judge 操作手冊

第一次為課程架站，請先部署站台並建立站主帳號，再建立題目、匯入學生。正式考試前，請用學生帳號試做一題，確認能從預定的電腦登入、進入考試、提交程式並收到判題結果。

## 初次部署

- [快速部署及設定](https://github.com/cnrkuo/yato-judge/wiki/Deploy)：使用 GitHub Release 的預先建置容器映像檔，啟動站台、設定 HTTPS 並建立站主帳號。

## 課程與考試

- [上傳題目與測試資料](https://github.com/cnrkuo/yato-judge/wiki/Problems)：建立題面、設定資源限制與計分方式，再上傳測試資料。
- [匯入與管理學生帳號](https://github.com/cnrkuo/yato-judge/wiki/Students)：批次建立帳號、管理權限，並視需要限制登入來源。
- [建立與管理考試](https://github.com/cnrkuo/yato-judge/wiki/Exams)：安排時間、選擇參加方式與題目，並在考後匯出排行榜。

## 維護站台

- [更新站台與編譯器](https://github.com/cnrkuo/yato-judge/wiki/Update)：備份現有資料，換用新版發行套件與容器映像檔。
- [新增判題機器](https://github.com/cnrkuo/yato-judge/wiki/Judges)：登錄額外的判題機器，確認連線與支援的語言。
