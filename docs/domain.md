# 排程與卡片狀態

## 一條規則

卡片檔案不存狀態。狀態全部由 `progress/*.jsonl` 的事件（`review`、`reset`、`suspend`、`unsuspend`）合併、依時間排序後重播算出，沒有快取。要改狀態，就寫一筆事件，不要改檔案。

## 從哪裡讀起

- `server/schedule.js`：重播事件、算出每張卡的狀態，電腦和手機都用它。
- `server/card-text.js`：卡片格式與 `schedule`（`fsrs`／`<N>d`／`none`）。
- `phone/events.js`：手機合併各裝置事件的方式。
- `public/app.js` 的 `dueStatus`：狀態怎麼變成畫面上的膠囊，規則寫在 `DESIGN.md` 的 Due status。

## 容易弄錯的地方

- `schedule` 是卡片的**設定**，`new`／到期／封存是**狀態**。膠囊只顯示狀態，設定寫在卡片的屬性文字裡。
- 三種排程讀同一批 `review`，所以換排程不會失去進度。
- 封存和 `reset` 互不影響。封存的卡不算進任何數字，也不會被練到。
- 一天從早上 4 點開始算（`DAY_START_HOUR`），不是午夜。
- FSRS 的參數寫死在程式裡，因為每台裝置必須用同一套排程。
