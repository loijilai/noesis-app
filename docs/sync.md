# 同步

## 兩條規則

1. 改了就自動同步上去，不管是誰在哪裡改的。
2. 遇到衝突就停下來，把兩邊並排給人選。不自動合併，不 force push。

## 各端的做法

- **電腦**：`server/auto-sync.js` 在 app 開著時自動同步，時機和手機相同（`public/sync-moments.js`）。git 操作在 `server/git-sync.js`。手動同步跑 `npm run sync`。
- **手機**：`phone/store.js` 把改動先存在手機，再用一個 commit 寫到 GitHub。每張卡記著開始改它時的版本（`cardVersion`），GitHub 上的版本變了就算衝突。
- **雲端 agent**：沒有 app 在跑，改完要跑 `npm run sync -- --cloud`，推到資料 repo 的預設分支。

## 不寫在程式裡的事

- 每台裝置只寫自己的 `progress/<device>.jsonl`，所以練習紀錄不會衝突。會衝突的只有卡片和順序檔。
- 雲端 session 如果同時放了多個 repo，Claude Code 讀不到資料 repo 的 `.claude/settings.json`。所以要靠資料 repo 的 `AGENTS.md` 叫 agent 跑 sync，不能只靠 hook。只放資料 repo 的 session 可以另外掛 Stop hook：

  ```json
  { "hooks": { "Stop": [{ "hooks": [{ "type": "command", "command": "[ -z \"$CLAUDE_CODE_REMOTE\" ] || { cd \"$CLAUDE_PROJECT_DIR\" && { [ -d node_modules/noesis-app ] || npm install --silent >/dev/null 2>&1; } && npx --no-install noesis-sync --hook; }" }] }] } }
  ```
