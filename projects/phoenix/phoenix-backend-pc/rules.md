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
| 選取列 | Table/Selected（TableCell 狀態＝選中） |
| 一般列 | Fill/Blank |
| 小計／總計 | Fill/Base |

### 列底色（變數模式）
- 列底色用變數集合「列底色」切換，不為 `TableCell` 加變體。模式：一般（Fill/Blank）、賠錢（Primary/color-8）、強調（Primary/color-9）、合計（Fill/Base）。
- 整列選模式；「公司总盈亏」「公司盈亏上缴」的格子單獨選「強調」，不被整列覆蓋。
- 模式只換底色；負數文字另外改 Error/color。
- 選取列、停押、Hover 用 `TableCell` 的狀態，不用變數模式。
- 目前只在 Figma Guidelines 頁「列底色範例」手動綁定，`TableCell` 主組件尚未綁。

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

## 後台組件（Figma Guidelines 頁「後台組件」）
後台導航用以下組件，不套用 `common.md` 第 5 章的前台導航。文字從組件屬性改，不直接改圖層。

### AdminHeader（1920×52）
- 底色 Header/Start，左側 Logo 區底色 Header/End。
- 選單用 `AdminNavTab`，間距 4；右側為帳號與「退出」，間距 16，右內距 40。
- 帳號、「退出」用 Text/white；「退出」用 `AdminNavItem`（左右排列），圖示 `log-out` 綁 `Icon/white`。

### AdminNavTab（64×32）
| 狀態 | 底色 | 文字（`bold/body3-Bold`） |
|---|---|---|
| 預設 | 金咖漸層（Color Style） | Text/white |
| Hover | Header/Button-Hover | Primary/color |
| Active | 淺咖漸層（Color Style） | Primary/color |

- 圓角例外：下方左右 Radius/Base（4），上方 0，不套全域「頁籤 Radius/None」。

### AdminGameNav（1920×40）
- 底色 Primary/color-dark-3；彩種用 `AdminNavItem`，分隔線 1×40、Primary/color。
- 右側工具間距 8：在線人數（Text/white）、快速开盘（Button 次要）、快速关盘（Button 主要）、在线客服（Button 客服）、网络测速（`AdminNavItem`）。

### AdminNavItem（最小寬 124、高 40）
| 狀態 | 底色 | 文字（`regular/body3-Regular`） | 圖示 |
|---|---|---|---|
| 預設 | 無 | Text/white | Icon/white |
| Hover | 無 | Header/Text-Hover | Header/Text-Hover |
| Active | Fill/Base | Text/Primary | Icon/Primary |

- 沒有「按下」狀態。
- 排列：上下（文字＋數量，彩種用）、左右（文字，可開左／右圖示 16，間距 4）。
- 更換圖示後要重新綁色，和文字同色系；深色底不可用 Icon/Secondary。

### AdminSidebar（寬 124）
- 底色 Fill/Lighter、右線 Border/Base；由上到下為標題、選單項目、在線人數。
- 在線人數：Text/Red、`regular/body3-Regular`，內距 8、行距 4。

### AdminSideMenuItem（124×24）
| 狀態 | 底色 | 文字 | 數量 |
|---|---|---|---|
| 標題 | Table/Header | Text/Primary | Text/Red 粗體 |
| 預設 | 淺咖漸層（Color Style） | Text/Regular | Text/Red |
| Hover | 深咖漸層（Color Style） | Text/Regular | Text/Red |
| Active | Primary/color | Text/white | Text/white |

- 左內距 8、右內距 12，底線 Border/Base；文字 `bold/body4-Bold`，數量 `regular/body4-Regular`。

### StatusDot（12×12，圓點 8）
- 灰 Info/color、橘 Warning/color、綠 Success/color。

## 後台彩種列（AdminGameNav，淺色版）
後台彩種列用淺色版，不套前台 `GameNav` 的深紅樣式。
- 整列：高 40、底 Fill/Lighter、下框 Border/Lighter 1px；分隔線 Border/Light。
- `AdminNavItem` 狀態：
  - 預設：透明底、文字 Text/Primary、icon Icon/Primary。
  - 選中（Active）：Fill/Glow-End 底、Text/Primary。
  - 滑過（Hover）：文字與 icon 用 Primary/color。
- 最左邊放系列下拉（`Select`，預設樣式、寬 160）。
- 例外：`AdminHeader` 的「退出」在深紅底上，文字 Text/white、icon Icon/white。
