# 前台 PC 規則

先遵守 `../rules.md`。

## RightPanel 卡片
- NoticeCard、QuickBetCard、ZodiacCard：寬 188，卡片間距 8。
- 標題列 Table/Header、卡片底 Fill/Blank、框 Border/Light 1px、Radius/None。
- NumberCell（28×16）是投注選號格，不是開獎球；選中為 Header/Accent 底加框。

## 投注表格
- NumberTable：5 欄並排、欄間距 4、高 304。
- SideBetTable：4 欄、欄間距 4；紅／藍／綠色文字用 Lottery 色。
- 表格內號碼球一律用 Ball_Six。

## Stats（下注狀況）
- 「遺漏」與「長龍」兩張表，間距 4，各有外框。
- 第一格寬 112，其餘平均分配；直接用 TableCell 排列。

## 待確認
- NumberCell 的 Hover。
- 「更多」改為文字按鈕。
