# Google Sheets 操作要點

## 目錄

- 建檔與帳號
- 寫入資料
- 公式寫法
- 格式化
- 讀回與修正

## 建檔與帳號

- 用 Google Drive 連接器的 create_file 建立試算表，`contentMimeType` 設為 `application/vnd.google-apps.spreadsheet`。回傳的 `owner` 欄位就是實際帳號，建完先確認。
- 連著多個 Google 帳號時，每個帳號的工具名稱帶不同後綴，工具描述第一行寫著帳號地址。Drive 和 Sheets 要用同一個帳號的那一組。
- 用 update_spreadsheet（batchUpdate）一次完成：`updateSpreadsheetProperties` 設 `locale: zh_TW`、`timeZone: Asia/Taipei`；把預設分頁（sheetId 0）改名為 `00 摘要`；用 `addSheet` 新增其他分頁並自行指定 sheetId（1、2、3…）。
- 之後要調整分頁位置，用 `updateSheetProperties` 改 `index`。

## 寫入資料

- update_values 會解析以 `=` 開頭的字串為公式，文字、數字、公式可以放在同一個二維陣列一次寫入。不確定時先在一格寫 `=1+1`，讀回是 `2` 就代表會解析。
- 寫入範圍的列數要和陣列列數一致；陣列多一列會報錯，錯誤訊息會說超出哪一列。
- 一次寫整個分頁比逐格寫穩定，也比較好檢查。寫之前先規劃好每一列的列號，因為其他分頁的公式要引用這些列號。
- 合併儲存格會清掉合併範圍內除左上角以外的內容，只合併原本就空白的格子。

## 公式寫法

- 跨頁引用：`'04 損益表'!D17`。名稱含空格，一定要加單引號。
- 文字組字串：`="FY2026 年底現金約 "&TEXT('05 現金流'!C17,"0")&" 百萬元"`。百分比用 `TEXT(x,"0%")`，千分位用 `TEXT(x,"#,##0")`。
- 找第一個符合條件的年度（例如首次損益平衡）：
  `=IFERROR(INDEX(C28:F28,MATCH(TRUE,ARRAYFORMULA(C17:F17>=0),0)),"未達成")`
  其中第 28 列是年度數值，第 17 列是淨利。
- 依年度判斷挑戰或承諾：`=IF(2027<'02 假設參數'!$B$53,"挑戰","承諾")`
- 陣列常數比對：`SUMPRODUCT(({2027,2028,2029}>=承諾年度)*(B26:D26<0))=0`
- 查核結果統一回傳「通過」或「不通過」，總結列用 COUNTIF 計數。

## 格式化

用 update_spreadsheet 的 requests 陣列批次處理，每個 request 指定 sheetId 與 0 起算、結尾不含的列欄索引：

- `repeatCell`：數字格式（`NUMBER` 搭配 `#,##0.0`，`PERCENT` 搭配 `0.0%`）、粗體、底色、自動換行（`wrapStrategy: WRAP`）、靠上對齊。
- `mergeCells`：標題列 `MERGE_ALL`；長文字橫跨多欄用 `MERGE_ROWS`。
- `updateDimensionProperties`：欄寬（`pixelSize`）。
- `updateSheetProperties`：凍結表頭列（`gridProperties.frozenRowCount`）。
- `setDataValidation`：狀態欄、優先級欄用 `ONE_OF_LIST`。
- `addConditionalFormatRule`：P0 標紅、「有落差」標黃、負數字變紅、「承諾」標綠。
- `updateBorders`：任務表、清單表加框線。

## 讀回與修正

- get_values 讀回的是計算後的值，公式錯誤會顯示 `#ERROR!`、`#REF!`。每寫完一頁就讀回該頁所有公式組字串的儲存格。
- 錯字或用語要全檔修正時：
  `{"findReplace": {"find": "佔", "replacement": "占", "allSheets": true, "includeFormulas": true}}`
  回傳的 `occurrencesChanged` 可確認改了幾處。
- 讀回時特別留意：輸入法選字錯誤（形近字）、簡體字、中國用語、「不是 A，是 B」句型。
