# 後台 PC 規則

先遵守 `../common.md`。

## 停押（只用於六合彩即時注單）
- 格子底色 Info/color-8、框線 Disabled/Border。
- 賠率、占成、+／−、左側分類欄維持原樣，仍可調整賠率。

## 報表表格顏色
| 項目 | 變數 |
|---|---|
| 正數與 0 | Text/Primary |
| 負數 | Error/color |
| 賠錢列整列 | Primary/color-8 |
| 公司总盈亏、公司盈亏上缴兩欄 | Primary/color-9（不被整列色覆蓋） |
| 選取列 | Primary/color-7 |
| 一般列 | Fill/Blank |
| 小計／總計 | Fill/Base |

### 例外
- 玩法明細彈窗：「輸」列不變底色，只有文字用 Error/color。
- 會員注單明細：会员奖金、会员退水、会员结果、您的结果、下注结果的正數（贏）用 Success/color；底色一律 Fill/Blank。
- 會員注单明细：下注金额、盘口、退水(%)、各級代理佔成與賠率用 Text/Primary。
- 投注选项：玩法文字 Text/Blue，賠率數字 Error/color。
- 六合彩盈虧統計：號碼文字依波色顯示。

## 補貨狀態按鈕（六合彩）
- 成功／失敗／處理中，後面帶計數，例「成功 (0)」。

## 待確認
- 「賠錢列整列上色」是依現有畫面判讀。
- 即时注单的賠率、注額、盈虧彩色數字是否列為例外。

## SideMenu（後台側選單，在 Figma「後台」區）
- `SideMenu/Header`：寬 130、高 24，Table/Header 底、Text/Primary 粗體 11px，左內距 9、右內距 11。
- `SideMenu/Item`：寬 130、高 24，同上內距、粗體 11px。
  - 預設（State=Default）：漸層底、Text/Regular。
  - 選中（State=Active）：Primary/color 底、Text/white。
