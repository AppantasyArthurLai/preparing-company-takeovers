# 修改紀錄

## v2（2026-12-15）

把接手準備第 4 到第 6 項（現場觀察、前 100 天、壓力測試與逐月現金）從骨架補成經過實作驗證的完整指引。

- `references/stage-guides.md`：第 4 到 6 節換成完整內容；共同原則新增「搬移的做法」（先比對 13、加來源欄、留去向表）與「時間要有錨點」（期限寫明起算點，用 02 預定就任日接起季度與天數）。
- `SKILL.md`：description 補上利害關係人、現場、前 100 天、現金壓力測試；進度清單把第 4 到 6 項拆開；查核迴圈加第 6 步（角色結論後回頭核對職稱、期限寫明起算點）；查核頁加項目改為「最後一項上方插列再移回」；查核 35 項改 46 項、分頁 16 個改 19 個。
- `references/workbook-structure.md`：新增 16、17、18 三頁；02 假設參數加預定就任日與 H 區；13 盡職調查清單加「來源」欄，範圍預留空列、項目數用 COUNTA；逐月頁用絕對位置引用年度數字；標題合併整列就不能凍結欄。
- `references/consistency-rules.md`：查核改為 46 項；新增承接對照表、對策指向實際存在的列、期限起算點、現金下限「任一月」、月度水位與逐月年度勾稽等檢查；常見錯誤表新增五列。
- `references/sheets-mechanics.md`：寫入前讀回確認列號、查核頁插列再 moveDimension、SUMPRODUCT 用 ABS、TEXTJOIN + FILTER、MERGE_ALL 與 frozenColumnCount 衝突。
- `references/example-parking-platform.md`：新增「接手準備 4 至 6 的結果」，分頁清單補到 19 頁。

## v1

初版：接手準備第 1 到第 3 項的完整流程、試算表結構、查核規則與範例。
