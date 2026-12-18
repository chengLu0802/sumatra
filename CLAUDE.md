# Claude 在這個 repo 的工作規則

這是 Sumatra（科學計算實驗紀錄工具）的 fork，用於課程期末報告的 GitHub Actions + AI Agent 示範。

## 回覆
- 在 issue / PR 留言一律使用繁體中文。
- 說明改了哪些檔案、為什麼這樣改、怎麼驗證。

## 程式碼
- 主程式在 `sumatra/`，單元測試在 `test/unittests/`。
- 輸出格式（formatter）在 `sumatra/formatting/__init__.py`，用 `@component` 註冊；
  `smt list -f` 可選的格式清單在 `sumatra/commands.py`。
- 新功能必須附上對應的單元測試。
- 保持既有程式風格，不要做與任務無關的重構。

## 驗證
- 修改後在 repo 根目錄執行：`pytest -q test/unittests/test_formatting.py test/unittests/test_commands.py`
- 測試沒過就不要 commit，先修正。
