---
name: check-plugins
description: 檢查本機已安裝的 Claude Code plugin 是否與清單 ~/.claude/plugins/my_plugins.txt 同步——清單有但本機沒裝的，詢問使用者後安裝；本機有裝但清單沒有的，只列出不動作。只比對有沒有裝，不檢查版本。當使用者要求檢查 plugin 是否同步、依清單安裝 plugin，或呼叫 /check-plugins 時使用。
allowed-tools: Read, Bash(claude plugin list:*), PowerShell(claude plugin list:*)
---

# Check Plugins

比對清單與本機已安裝的 plugin，只看「有沒有裝」，**不比較版本**。

## 步驟

1. **讀清單**：讀取 `~/.claude/plugins/my_plugins.txt`。
   - 一行一個 `<plugin>@<marketplace>`。
   - 忽略空行與 `#` 開頭的註解行，去除前後空白。
   - 檔案不存在時，告知使用者並停止。

2. **讀本機已安裝清單**：執行 `claude plugin list`。
   - 只取「Installed plugins」區段中的 `<plugin>@<marketplace>` 名稱。
   - **忽略**「Built-in plugins」區段（`@builtin`），也忽略 `@skills-dir` 等非 marketplace 來源。
   - enabled 或 disabled 都算「已安裝」。

3. **比對**，分成三類：
   - ✅ 已同步：清單有、本機也有。
   - ⬇️ 本機缺少：清單有、本機沒有。
   - ➕ 本機多出：本機有、清單沒有。

4. **回報結果**：用簡短表格或清單列出三類。

5. **處理本機缺少的 plugin**：
   - 若有缺少，列出名稱後**先詢問使用者是否安裝**（可全部或逐一選擇），取得同意才執行：
     `claude plugin install <plugin>@<marketplace> --scope user`
   - 若安裝失敗是因為 marketplace 不存在，告知使用者並詢問是否執行 `claude plugin marketplace add <來源>`；來源不確定時請使用者提供，不可猜測。
   - 安裝完成後再執行一次 `claude plugin list` 確認，並提醒使用者需重新啟動 Claude Code 才會載入。

6. **處理本機多出的 plugin**：只列出，**不做任何動作**（不解除安裝、不修改清單）。可附一句提示：若要保留，可自行加入 `my_plugins.txt`。

## 規則

- 不修改 `my_plugins.txt`、`installed_plugins.json` 或任何設定檔。
- 不比較、不更新版本。
- 所有回覆使用繁體中文（台灣用語）。
