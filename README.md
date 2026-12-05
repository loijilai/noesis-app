# noesis

本機執行的 flashcard 練習 app。卡片是 markdown 檔，排程用 FSRS，練習紀錄是 append-only 的 log。

這個 repo 只有程式碼。卡片和練習紀錄放在另一個資料 repo，用 git 在多台裝置間同步。

## 啟動

需要 Node.js 22。資料 repo 和這個 repo clone 在同一層：

```bash
npm install
echo '{ "device": "home-mac", "dataDir": "../noesis" }' > noesis.config.json   # 每台裝置取不同名稱
npm start                                                                    # http://127.0.0.1:4173
```

## 資料 repo

- `decks/<group>/<id>.md`：一張卡片。frontmatter 的 `schedule` 是 `fsrs`（預設）、`<N>d`（N 天後到期）或 `none`（不排程）。
- `progress/<device>.jsonl`：每台裝置各寫各的練習紀錄，卡片的狀態由它重播算出（[docs/domain.md](docs/domain.md)）。

要改題庫結構（新增、搬移、封存等），用 `npm run deck -- <指令>`，`help` 列出所有指令。卡片內容可以直接改檔案。

## 同步

改了就自動同步；遇到衝突就停下來，把兩邊並排給人選。細節見 [docs/sync.md](docs/sync.md)。

- **電腦**：app 開著時會自己同步，頁首顯示待同步的數量。
- **手機**：<https://loijilai.github.io/noesis-app/>。第一次打開時輸入資料 repo 的名稱和 fine-grained token，token 只開這個 repo 的 Contents 讀寫。push 到 `master` 會自動部署。
- **雲端 agent**：改完跑 `npm run sync -- --cloud`。

## 開發

`npm test`
