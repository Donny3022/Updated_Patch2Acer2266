# -
2026/12/24 期交所網站改版，原「大盤檢查表.xlsm」的 Excel Web 查詢資料連線（callsAndPutsDateExcel、futContractsDateExcel 等舊接口）全數失效。  本專案以 PowerShell 腳本取代資料連線：期交所 OpenAPI＋證交所官方 JSON 抓取三大法人、融資融券、外資期貨/選擇權未平倉等籌碼資料，計算後直接寫入歷史資料區，圖表自動更新；漏跑的交易日可用 FinMind＋證交所回補，假日自動判斷跳過。
