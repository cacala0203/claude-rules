# Pilot 手機 H5 規則

先遵守 `../common.md`，以下只寫 H5 的部分。
依據：Figma `Website_領航-手機版`（QWQufb6MHdZx6mAJeaQK7S）開發版，2026-12-23 讀取，2026-12-29 核對後更新。

## 1. 版面（390×844）
| 區塊 | 尺寸 |
|---|---|
| Topbar | 高 56，內距上下 8、左右 16，間距 8 |
| 內容區 | 內距 16、區塊間距 16；內容寬 FILL（358） |
| BottomNavBar | 高 HUG（現為 81，含上框線 1，不用改），內距上下 8、左右 16；五個項目平均寬 |

- 畫布尺寸（390×844）、滿版與 FILL 寬度、HUG 高度都不需要 4 的倍數（`common.md` 第 2 章例外）；固定高、內距、間距仍要是 4 的倍數。
- 內容超過一個畫面時往下延伸，長頁高度依內容，不用湊 4 的倍數。

## 2. 導覽
| 元件 | 預設 | Active |
|---|---|---|
| Menu（底部，高 64） | Text/Regular、`medium/body3-Medium` | Text/Link，Icon/Link 線 |
| 投注 Tab、Tab_Fourth（高 38） | Border/Dark 底線、Text/Regular | Primary/color 底線、Text/Link |
| 二級標籤（90×40、圓角 4） | Border/Dark 框、Text/Secondary | Primary/color-dark-1 底、Text/white |
| 三級標籤（高 32、圓角 4） | Bg/Card-White 底、Text/Secondary | Primary/color-dark-1 底、Text/white |

- `投注 Tab` 由 Element Plus 的 `Tabs/item` 組成，維持原值 38；`Tab_Fourth` 是 HUG 高度（22＋上下內距各 8），也不用改。
- 二級標籤寬度新頁面用 92。
- 投注頁左側用 `懸浮左側菜單`（收合／展開／只有 Icon）切換玩法。
- 底部五項：完整走势、方案投注、首页、投注记录、会员中心。

## 3. 按鈕與輸入
- 高 40、圓角 4、`medium/body1-Medium`。
- `Button_Primary`：Active 用 `紅色按鈕漸層` 底、Text/white；`Button`：Active 用 `霧金色` 底。
- 選中類小按鈕（`選彩種按鈕`、`快選配置`、`自動多選項`）高 32；`金額按鈕` 56×32。
- `快選配置` 選中：`選中的漸層` 底、Primary/color 框、Text/Primary。
- 停用：Disabled/Bg、Disabled/Text。
- `Input field` 高 40：預設、輸入中、Error、Disabled。

## 4. 投注
- 選項卡用 `下注選項`（高 72、圓角 8、間距 8），特碼頁一排 4 張，寬 FILL。
- 預設 Bg/Card-White 底、Border/Blank 框；選中 `選中的漸層` 底、Primary/color 框；封盤、停用用元件變體。
- 開獎資訊、倒數計時卡：圓角 8，間距 8。
- 倒數：倒數中 Primary/color、時間快到 Error/color、已封盤 Text/Secondary。
- 號碼球直徑 28，用 Guidelines「球號」元件，不手改顏色。

## 5. 表格
- 表頭 `TableHeader`：Fill/Light 底、`bold/body3-Bold`；資料 `TableContent`：`regular/body2-Regular`、Text/Primary。
- 列高 48；總計、小計列 60，Fill/Light 底。

## 6. 彈窗與提示
- `Popup_從下往上`：寬 390，用於操作與選擇。`Popup_置中`：圓角 8、Bg/Overlay 底，用於確認。
- `Toast`：364×56、全圓角、Bg/Overlay 底、`bold/body1-Bold`。

## 7. 畫面命名
- `編號_頁面-子頁-狀態`，例 `Ba01-2_六合彩_下注-快捷`。
- A 首頁、Ba 六合彩、Bb 賽車、Bc 快三、Bd 時時彩、C 投注紀錄、D 完整走勢、E 會員中心、F 方案投注與說明、Z 其他。
- 新畫面接續編號，不重複使用。

## 8. 要調整為 4 的倍數
H5 畫面尚未套用，修改到該區塊時一併改。Element Plus 組件、HUG 高度、畫布尺寸不在此表。

| 位置 | 現況 | 改為 |
|---|---|---|
| 表格列高 | 50 | 48 |
| 三級標籤、快選配置、選彩種按鈕、自動多選項高 | 30 | 32 |
| 二級標籤寬 | 90 | 92 |
| 填入區域 | 50×50，內距 9／18 | 48×48，內距 8／16 |
| 選單項目（user-list）高 | 50 | 48 |
| 個人信息_狀態高 | 50 | 48 |
| Bookmark | 26 | 28 |
| 換行、重疊用的負間距 | -1、-2 | 0，用框線處理 |

## 9. 待確認
- 暗黑版缺：賽車兩面 2 張、時時彩 4 張、方案投注-時時彩、方案投注-賽車。
- F 編號重複（例：F01 同時是遊戲協議與方案投注），是否重編。
- 本機仍有整套舊變數（`Semantics`、`Layout` 等），多數圖示與圓角還綁著。
