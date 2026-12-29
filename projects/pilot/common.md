# Pilot（領航）共用規範

後台、前台、手機都要遵守。各端另有自己的 `rules.md`，先看本檔，再看各端檔案；兩邊衝突時以本檔為準。
依據：Element Plus 2.14.10 官方樣式變數、Figma `Theme` 變數（2026-12-23 讀取）。

| 端 | 規則檔 | Figma |
|---|---|---|
| 後台 PC | `bill-pilot-backend-pc/rules.md` | Website_領航_後台（gPGfFLYFQPEc1KWv9iR272） |
| 前台 PC | `bill-pilot-frontend-pc/rules.md` | Website_領航_前台（XfD9GK5UpuIk5tD8pYKVMj） |
| 手機 H5 | `bill-pilot-frontend-h5/rules.md` | Website_領航-手機版（QWQufb6MHdZx6mAJeaQK7S） |

## ⚠️ 必守：所有數值綁變數，且是 4 的倍數
**間距、內距、圓角、寬高、最小高、字級、行高、線寬、陰影，所有數值一律綁變數，而且必須是 4 的倍數。不可寫死，不可漏綁。**

**HUG 和 FILL 的寬高不需要 4 的倍數，也不綁變數：** 適用所有畫面和所有元件，不只共用元件。以下規則說的寬高，都只指固定（Fixed）的寬高。

**放不下時可以用 2px：** 只有用 4 的倍數真的放不下時才可以，不能只為了好看或省事；2px 一樣要綁變數（例：`Space/2`，沒有就補建），回報時要註明「因放不下用 2px」。

**原本沒綁的數值：** 用最接近的變數綁；會跑版的先問使用者，不要直接改。

每次新增或修改畫面、元件，回報完成前一定要全部檢查一遍，有漏就先補好：
- [ ] 間距、內距綁 `Space/*`，包括 Header、Footer 左右內距（用到 240 時綁 `Space/240`）。
- [ ] 圓角四個角都綁 `Radius/*`。
- [ ] 固定寬、固定高、最小高綁 `Size/*`（HUG、FILL 不用）；icon 尺寸綁 `Size/Icon/*`。
- [ ] 線寬、1px 分隔線綁 `Border/*`。
- [ ] 文字套 text style；字級、行高由樣式綁好的變數決定。
- [ ] 陰影套 `Shadow/Card`（各端 `rules.md` 另外列出的陰影樣式除外）。
- [ ] 元件主體、所有 variant、頁面上直接改過的 instance 都要看，不能只看頁面。
- [ ] 沒有對應變數時先補建（值必須是 4 的倍數，放不下用的 2px 和第 2 章「例外」除外）再綁，不可先寫死。
- [ ] 比對修改前後的版面，確認沒有跑版。
- [ ] 回報時列出沒有綁、或不是 4 的倍數的項目和原因；HUG、FILL 的寬高不算，不用列。

只有第 2 章「例外」列出的項目可以不照做；其他例外要先問使用者。

## 1. 基本原則
- 所有數值綁變數，且是 4 的倍數，HUG、FILL 的寬高除外（見最前面「必守」與第 2 章）。
- 元件的尺寸、狀態、結構依 Element Plus；顏色換成領航的 `Theme` 變數。
- 主色為酒紅 Primary/color。
- 顏色綁 `Theme` 變數，不寫死色碼。漸層用 Color Styles，不手調。
- 變數與文字樣式一律用元件庫 `Element Plus_領航版`（lFsqOhTzRkGqmORvNbvzXH）的 `Theme` 變數和文字樣式；元件庫沒有的，才在各檔案的「Theme 補充（…）」集合補建。補建前先查元件庫有沒有同名或同用途的變數。
- 畫面上的實例跟著元件主體的樣式，不要覆寫成舊樣式。
- 新增或修改的圖層不再綁舊變數集合（`Semantics`、`Color`、`Layout`、`Typography`、`Visuals`）。舊集合沒有深色模式。號碼球的顏色例外，用元件庫 `Color` 集合的 `Lottery/*`。
- 元件用實例（Guidelines 頁或 `Element Plus_領航版`），不另外手畫、不攤平。

## 2. 尺寸：4 的倍數
適用於固定寬、固定高、最小高、內距、間距、圓角、陰影、位置。

**例外（可以不是 4 的倍數）**
- 撐滿容器（FILL）的寬高：所有畫面和元件都不需要 4 的倍數，不綁變數。
- 由內容撐開（HUG）的寬高：所有畫面和元件都不需要 4 的倍數，不綁變數，也不要為了湊整數去改。
- 置中：因置中產生的位置數值。
- 畫布（畫面外框）尺寸：不需要 4 的倍數，維持原尺寸，例：PC 1920×919、H5 390×844；長頁高度依內容。
- H5 跟著裝置寬度的滿版寬度。
- Element Plus 組件的尺寸（寬、高、內距、內部間距）：維持原值，不改成 4 的倍數，仍要綁變數，沒有就依原值補建（例：`Size/38`）。見下方「Element Plus 組件維持原值」。
- 會發布給其他檔案用的共用元件：主體的寬、高不綁變數，數字維持不變；綁了發布後會蓋掉各畫面自訂的寬高。最大寬、最小高、內距、間距、圓角、線寬仍要綁；畫面上固定大小的實例，寬高在實例上各自綁。目前適用 H5 的共用元件，前台的共用元件待確認（見第 9 章）。
- 字級、行高：依文字樣式（例：14/22、13/22），仍要套樣式。
- 1px 線寬、分隔線：綁 `Border/1`。
- 2px：只有放不下時可用，要綁變數並在回報註明（見「必守」）。

**不列入計算**
- 文字圖層本身的寬度。自製（非 Element Plus）的按鈕、標籤設固定寬高時要取 4 的倍數；HUG、FILL 不用。

**可用的變數**
| 類別 | 使用 | 不再使用 |
|---|---|---|
| 間距 Space | 0、4、Small-8、Default-12、Large-16、20、24、28、32、36、40 | 6（Element Plus 組件原值除外）；2 只有放不下時可用 |
| 圖示 Size/Icon | 8、12、16、20、24、28、32、48、64、104、128 | 10、14、18（Element Plus 組件原值除外） |
| 按鈕、輸入框 | Small 24、Default 32、Large 40 | — |

### Element Plus 組件維持原值
原值不是 4 的倍數也不改。設計稿裡的組件以原本的數值為準。

| 組件 | 原值 |
|---|---|
| Tabs（`Tabs/item`）高 | 前台、H5 38；後台 32 |
| Tag 左右內距／內部間距 | Default 10／6（高 HUG，現為 22）；Small 8／6（高 HUG，現為 20） |
| 按鈕寬（設計稿現有） | 122 |
| 表單標籤 寬／間距（設計稿現有） | 110／70 |
| 表單項目 寬（設計稿現有） | 250、790 |
| Checkbox、Radio 方框／圓框 | 14 |
| Select 選項高 | 34 |
| Menu 子項目高 | 50 |
| Message 內距（上下／左右） | 11／15 |
| Popover 大內距（上下／左右） | 18／20 |
| Badge 高、左右內距 | 18、6 |

### 現有設計稿要調整的尺寸
新頁面直接用調整後的值；舊頁面修改到該區塊時一併改。

| 位置 | 現況 | 改為 |
|---|---|---|
| 彩種卡上下內距 | 2 | 4 |
| 通知圖示內部間距 | 10 | 8 |
| 表格列間距 | 1 | 0，用底線分隔 |

各端自己的項目寫在各端 `rules.md`。

## 3. 色彩（Theme 變數）
| 變數 | Light | Dark |
|---|---|---|
| Primary/color | #8B0836 | #AE5272 |
| Primary/color-3 | #AE5272 | #670B2C |
| Primary/color-5 | #C5849B | #500E25 |
| Primary/color-7 | #DCB5C2 | #38111E |
| Primary/color-8 | #E8CED7 | #2C121B |
| Primary/color-9 | #F3E6EB | #201317 |
| Primary/color-dark-1 | #7D0731 | #97214A |
| Primary/color-dark-2 | #6F062B | #A2395E |
| Primary/color-dark-3 | #610626 | #670B2C |
| Primary/color-dark-4 | #530520 | #500E25 |
| Success/color | #00BC7D | #00BC7D |
| Success/color-9 | #E6F8F2 | #12241C |
| Warning/color | #E6A23C | #E6A23C |
| Warning/color-9 | #FCF6EC | #292218 |
| Error/color | #E11D48 | #E11D48 |
| Error/color-9 | #FCE8ED | #1C1315 |
| Info/color | #909399 | #909399 |
| Info/color-9 | #F4F4F5 | #202121 |

| 文字變數 | Light | Dark |
|---|---|---|
| Text/Primary | #303133 | #E5EAF3 |
| Text/Regular | #606266 | #CFD3DC |
| Text/Secondary | #909399 | #A3A6AD |
| Text/Placeholder | #A8ABB2 | #8D9095 |
| Text/Disabled | #C0C4CC | #6C6E72 |
| Text/white | #FFFFFF | #FFFFFF |
| Text/Link | #8B0836 | #AE5272 |
| Text/Red | #8B0836 | #DE4B61 |
| Text/Blue | #372AAC | #5B7CFF |

- `Icon/Primary、Regular、Secondary、Placeholder、Disabled、Link、white` 與同名文字變數同色。

| 底色／框線 | Light | Dark |
|---|---|---|
| Bg/Page | #E5E5E5 | #0A0A0A |
| Bg/Base | #F8F9FA | #141414 |
| Bg/Overlay | #FFFFFF | #1D1E1F |
| Bg/Table-Row | #FAFAFA | #1D1D1D |
| Bg/Card-White | #FFFFFF 80% | #FFFFFF 6% |
| Overlay/Lighter（遮罩） | #000000 50% | #000000 50% |
| Fill/Blank | #FFFFFF | #141414 |
| Fill/Extra Light | #FAFCFF | #191919 |
| Fill/Lighter | #FAFAFA | #1D1D1D |
| Fill/Light | #F5F7F9 | #262727 |
| Fill/Base | #F0F2F5 | #303030 |
| Fill/Dark | #EBEDF0 | #39393A |
| Fill/Darker | #E6E8EB | #424243 |
| Fill/Darkest | #CBCECF | #57585A |
| Border/Extra Light | #F2F5FC | #2B2B2C |
| Border/Lighter | #EBEEF5 | #363637 |
| Border/Light | #E4E7ED | #414243 |
| Border/Base | #DCDFE6 | #4C4D4F |
| Border/Dark | #D4D7DE | #58585B |
| Border/Darker | #CDD0D6 | #636466 |
| Disabled/Bg | #F5F7F9 | #262727 |
| Disabled/Border | #E4E7ED | #414243 |
| Disabled/Text | #C0C4CC | #6C6E72 |

- 標籤用 `Badge/Fill、Border、Text`（Blue／Green／Red）。
- 漸層 Color Styles：`漸層色/紅色按鈕漸層`、`綠色按鈕漸層`、`紅／藍／綠色球漸層`、`霧金色`、`選中的漸層`、`主選單漸層`。深色用 `漸層色/Dark/…`。

## 4. 文字、圓角
- 字型 Noto Sans SC。文字樣式命名 `{weight}/{size名}-{Weight}`，例 `medium/body1-Medium`。

| 樣式 | 字級／行高 | 對應 Element Plus |
|---|---|---|
| Headline1 | 20/28 | extra-large |
| Headline3 | 16/24 | medium |
| body1 | 14/22 | base |
| body2 | 13/22 | small |
| body3 | 12/20 | extra-small |

- 不用行高 125% 的舊樣式（`customize-13`、`customize-13-bold`、`sm`、`base`、`lg`、`2xl` 等）與 Inter 字型；舊頁面修改到時改套上表樣式。
- 圓角：Radius/None 0、Small 2（只有放不下時可用）、Base 4、Large 8、Round 20、Circle。
- 按鈕、輸入框、頁籤、標籤用 Base；卡片、面板、彈窗用 Large；頭像、圓形圖示鈕用 Circle。
  （Element Plus 的卡片、彈窗為 4，領航設計稿一致用 8，以設計稿為準。）

## 5. 元件（依 Element Plus）
### 尺寸
| 元件 | Small | Default | Large |
|---|---|---|---|
| Button 高／左右內距 | 24／12 | 32／16 | 40／20 |
| Input、Select 高／左右內距 | 24／8 | 32／12 | 40／16 |
| Pagination 按鈕 | 24 | 32 | 40 |
| Tag 高 | 20 | 24 | 32 |
| 表格儲存格上下內距 | 4 | 8 | 12 |

- Tabs（`Tabs/item`）高：前台、H5 38，後台 32，維持原值，不改成 40；左右內距 20。
- Dialog 內距 16，標題 Headline3、內文 body1。
- 後台、前台 PC 預設用 Default；H5 用 Large。

### 狀態
| 元件 | 狀態 | 樣式 |
|---|---|---|
| Button 預設 | 一般 | Fill/Blank 底、Border/Base 框、Text/Regular 字 |
| Button 預設 | Hover | Primary/color-9 底、Primary/color-7 框、Primary/color 字 |
| Button 主要 | 一般 | `紅色按鈕漸層` 底、Text/white 字 |
| Button | 停用 | Disabled/Bg、Border、Text |
| Input、Select | 一般 | Fill/Blank 底、Border/Base 框 |
| Input、Select | Hover | Border/Darker 框 |
| Input、Select | 聚焦、展開 | Primary/color 框 |
| Input、Select | 錯誤 | Error/color 框 |
| Input、Select | 停用 | Disabled/Bg、Border、Text |
| Checkbox、Radio | 選中 | Primary/color |
| Select 選項 | Hover／選中 | Fill/Light 底／Primary/color 字 |
| 表格列 | Hover | Fill/Light 底 |

- Input 提示文字用 Text/Placeholder。

### 表格
- 表頭高 32、`bold/body3-Bold`、Text/Primary；資料列高 40、`regular/body2-Regular`、Text/Primary（PC）。H5 列高見該端 `rules.md`。
- 斑馬紋：單數列 Fill/Blank，雙數列 Bg/Table-Row。框線 Border/Lighter 1。

## 6. 深色模式
- 前台 PC、H5 每個畫面都要有 Light 與 Dark，兩版畫面名稱相同。
- 切換 `Theme` 變數模式產生 Dark，不另外改色；漸層改套 `Dark/…` 樣式。

## 7. 命名與語言
- 畫面上的文字用簡體；Frame 名稱用繁體，格式 `頁面-子頁-狀態`，例 `會員中心-修改密碼`。
- 正式畫面放「開發版」頁，深色放「暗黑版」頁，元件放 Guidelines 頁。

## 8. Git 協作
- 改 `common.md`：一律先開分支，例如 `common-圓角規則`，只改要改的那一段，確認後再合併。
- 改各端 `rules.md`：直接在 `main` 作業，不用開分支。

## 9. 待確認
- 前台的共用元件 `我的方案`、`頁底`、`方式投_詳情`、`玩法說明`，主體寬高是否也解除綁定；確認前先不要發布。
- H5 沒有引用遮罩變數，彈窗遮罩是否統一用 Overlay/Lighter。
- 變數名稱疑似拼字錯誤：`Bg/Primay`、`Text/Write`、`Icon/Write`。
- 後台是否需要 Dark 版畫面。
