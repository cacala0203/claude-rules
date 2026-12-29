# Pilot 手機 H5 規則

先遵守 `../common.md`，以下只寫 H5 的部分。
依據：Figma `Website_領航-手機版`（QWQufb6MHdZx6mAJeaQK7S）設計版、開發版、暗黑版，2026-12-29 套用規範後更新。

**三頁同步：** 設計版、開發版、暗黑版的同名畫面要一起改，尺寸、變數、文字樣式保持一致；暗黑版只有顏色模式不同。設計版的「Idea」草稿除外，沒有套用規範，不要當成依據。

## 1. 版面（390×844）
| 區塊 | 尺寸 |
|---|---|
| Topbar | 高 56，內距上下 8、左右 16，間距 8 |
| 內容區 | 內距 16、區塊間距 16；內容寬 FILL（358） |
| BottomNavBar | 高 HUG（現為 81，含上框線 1，不用改），內距上下 8、左右 16；五個項目平均寬 |

- 畫布尺寸（390×844）、HUG 和 FILL 的寬高都不需要 4 的倍數（`common.md` 第 2 章例外）；固定高、內距、間距仍要是 4 的倍數。
- 內容超過一個畫面時往下延伸，長頁高度依內容，不用湊 4 的倍數。

## 2. 導覽
| 元件 | 預設 | Active |
|---|---|---|
| Menu（底部，高 64） | Text/Regular、`medium/body3-Medium` | Text/Link，Icon/Link 線 |
| 投注 Tab、Tab_Fourth（高 38） | Border/Dark 底線、Text/Regular | Primary/color 底線、Text/Link |
| 二級標籤（92×40、圓角 4） | Border/Dark 框、Text/Secondary | Primary/color-dark-1 底、Text/white |
| 三級標籤（高 32、圓角 4） | Bg/Card-White 底、Text/Secondary | Primary/color-dark-1 底、Text/white |

- 二級標籤預設框線一律跟元件主體用 Border/Dark，畫面上不另外改色。
- `投注 Tab` 由 Element Plus 的 `Tabs/item` 組成，維持原值 38；`Tab_Fourth` 是 HUG 高度（22＋上下內距各 8），也不用改。
- 投注頁左側用 `懸浮左側菜單`（收合／展開／只有 Icon）切換玩法。
- 底部五項：完整走势、方案投注、首页、投注记录、会员中心。

## 3. 按鈕與輸入
- 高 40、圓角 4、`medium/body1-Medium`。
- `Button_Primary`：Active 用 `紅色按鈕漸層` 底、Text/white；`Button`：Active 用 `霧金色` 底。
- 選中類小按鈕（`選彩種按鈕`、`快選配置`、`自動多選項`）高 32；`金額按鈕` 56×32。`選彩種按鈕` 寬 112，一列三顆。
- `快選配置` 選中：`選中的漸層` 底、Primary/color 框、Text/Primary。
- 停用：Disabled/Bg、Disabled/Text。
- `Input field` 高 40：預設、輸入中、Error、Disabled。

## 4. 投注
- 選項卡用 `下注選項`（高 72、圓角 8、間距 8），特碼頁一排 4 張，寬 FILL。
- 預設 Bg/Card-White 底、Border/Blank 框；選中 `選中的漸層` 底、Primary/color 框；封盤、停用用元件變體。
- 開獎資訊、倒數計時卡：圓角 8，間距 8。
- 倒數：倒數中 Primary/color、時間快到 Error/color、已封盤 Text/Secondary。
- 號碼球直徑 28，內距因放不下用 2px，綁 `Space/2`；用 Guidelines「球號」元件，不手改顏色。走勢表的球為 24×24。

## 5. 表格
- 表頭 `TableHeader`：Fill/Light 底、`bold/body3-Bold`；資料 `TableContent`：`regular/body2-Regular`、Text/Primary。
- 表頭、資料列高 48；總計、小計列 60，Fill/Light 底。

## 6. 彈窗與提示
- `Popup_從下往上`：寬 390，用於操作與選擇。`Popup_置中`：圓角 8、Bg/Overlay 底，用於確認。
- `Toast`：364×56、全圓角、Bg/Overlay 底、`bold/body1-Bold`。

## 7. 變數、陰影與會員中心
- 缺少的變數補建在 H5 檔的「Theme 補充（H5）」集合，命名沿用 `Size/數值`、`Space/數值`、`Border/數值`。
- 因放不下用 2px：號碼球、單選鈕內距，綁 `Space/2`。
- 陰影預設用 `Shadow/Card`；朝上用 `Shadow/Card-Up`，發光用 `Shadow/Glow-Primary`、`Glow-Success`、`Glow-Gold`，金色按鈕用 `Shadow/Button-Gold`。
- 會員中心的會員名稱用 `bold/Headline1-Bold`（20/28）。
- 首頁最後一列彩種卡片不足三張時，用透明的「占位（維持三欄等寬）」補滿，開發時可忽略。
- 號碼球顏色用元件庫變數：紅、藍球底色 `Lottery/Light/Red`、`Lottery/Light/Blue`，車號色 `Lottery/1`～`Lottery/10`。
- 選擇彩種的分類線：線寬綁 `Border/4`；顏色元件庫沒有，用「Theme 補充（H5）」的 `Lottery/Mark6`、`SSC`、`Racing`、`K3`、`Daily`、`Happy`。
- 共用元件（表格、選彩種按鈕、號碼球等）主體的寬高不綁變數，在畫面的實例上綁（見 `common.md` 第 2 章例外）。號碼球主體要保持鎖定比例，解開後實例會變成橢圓。
- 圖示顏色：開獎資訊「+」號、鉛筆與刷子圖示用 Icon/Regular，步驟打勾圖示用 Icon/Secondary。
- 沒有對應變數，維持原樣：球的漸層、Banner 底色與標語文字。
- `選彩種按鈕`、`表格類型`、`頁底`、`user-list` 是外部檔的元件，部分內層仍綁舊變數，要到來源檔改，不在 H5 檔改。

## 8. 畫面命名
- `編號_頁面-子頁-狀態`，例 `Ba01-2_六合彩_下注-快捷`。
- A 首頁、Ba 六合彩、Bb 賽車、Bc 快三、Bd 時時彩、C 投注紀錄、D 完整走勢、E 會員中心、F 方案投注與說明、Z 其他。
- 新畫面接續編號，不重複使用。

## 9. 調整為 4 的倍數的尺寸
設計版（94 個畫面，「Idea」草稿除外）、開發版、暗黑版都已於 2026-12-29 套用，新畫面直接用「改為」的值。Element Plus 組件、HUG 和 FILL 的寬高、畫布尺寸不在此表。

| 位置 | 原本 | 改為 |
|---|---|---|
| 表格列高 | 50 | 48 |
| 三級標籤、快選配置、選彩種按鈕、自動多選項高 | 30 | 32 |
| 二級標籤寬 | 90 | 92 |
| 選彩種按鈕寬 | 114 | 112 |
| 完整走勢表格第一欄寬 | 70 | 72 |
| 一般間距 | 10 | 8 |
| 填入區域 | 50×50，內距 9／18 | 48×48，內距 8／16 |
| 選單項目（user-list）高 | 50 | 48 |
| 個人信息_狀態高 | 50 | 48 |
| Bookmark | 26 | 28 |
| 換行、重疊用的負間距 | -1、-2 | 0，用框線處理 |

## 10. 待確認
- 暗黑版缺：賽車兩面 2 張、時時彩 4 張、方案投注-時時彩、方案投注-賽車。
- F 編號重複（例：F01 同時是遊戲協議與方案投注），是否重編。
