# Phoenix（方舟改版）全域規則

三端都要遵守。各端另有自己的 `rules.md`，先看本檔，再看各端檔案。
整理自方舟改版規則文件（2026-12-11～12-16）。
規則有改動時，直接更新本資料夾的 md 檔。

## ⚠️ 必守：所有數值綁變數，且是 4 的倍數
**寬高、內距、間距、圓角、線寬、字級、行高、陰影，所有數值一律綁變數（0 也要綁），尺寸類必須是 4 的倍數。不可寫死，不可漏綁。**

每次新增或修改畫面、組件後，完成前都要全部檢查一遍，不可省略：
- [ ] 每個文字都有套文字樣式，不直接填字級、行高。
- [ ] 內距、間距綁 `Space/…`，圓角綁 `Radius/…`，線寬綁 `Border/…`，顏色綁 Theme 變數，彈窗陰影套 `Popup/浮動陰影`。
- [ ] 固定的寬、高都綁 `Size/…` 變數；沒有對應變數時先補建，值必須是 4 的倍數。
- [ ] 沒有不是 4 的倍數的數值（下列例外除外）。
- [ ] 沒有小於 12px 的文字。
- [ ] 沒有多包一層的 auto layout（見「1. 基本原則」）。
- [ ] 改到共用組件時，PC 前台、後台、H5 用到的畫面都要看過，確認沒有跑版。
- [ ] 回報時列出沒綁、或不是 4 的倍數的項目和原因。

### 可接受的例外
| 項目 | 處理方式 |
|---|---|
| H5 頁寬 390 | 維持，仍要綁變數 |
| 字級 13、14、18，行高 14、22、26 | 維持原值，由文字樣式綁變數 |
| 2px（例：賽車號碼球間距、選中線） | 可以接受，仍要綁變數：間距綁 `Space/2`，線寬綁 `Border/2` |
| 分隔線 1px | 維持，綁 `Border/1` |
| 圖示外圈線寬 1.5px（和圖示線條一致，例：H5 選單鈕） | 維持，綁 `Border/1-5` |
| 填滿（FILL）的寬高、由文字撐開（HUG）的寬高 | 不綁，不用湊 4 的倍數，也不要為了湊整數改成固定值 |
| 共用組件最外層的寬度 | 不綁：綁了會讓所有實例的填滿和自訂寬度失效。固定寬度改綁在畫面的實例上 |
| 共用組件最外層的高度，實例會用 HUG 或 FILL 時（例：`AdminNavItem`） | 不綁：綁了會把實例撐成固定高度 |
| 等比縮放的實例（`Logo_KOVA`、彈窗關閉圖示、`Select` 的箭頭） | 寬高、間距不綁，縮放後的小數可接受：綁了會重設縮放，圖示變形或線條變粗 |

## 1. 基本原則
- 紅黃（紅金）配色。
- 顏色和所有數值一律綁 Figma 本機變數（見最前面「必守」），不寫死色碼（號碼球用 Color Styles，見 4.6）。
- 組件用 Figma Guidelines 頁的實例，不另外手畫、不攤平。
- 尺寸、間距用 4 的倍數，使用 auto layout。
- auto layout 不要多包一層：外框裡只有一個東西，又沒有內距、底色、框線、置中或撐開間距的作用，就拿掉外框，把裡面的東西直接放到上一層。
  - 例：表格的表頭列只有一格時，直接放 `TableCell`；分頁列直接放 `Pagination`，靠上一層的對齊置中或靠右。
  - 保留：並排多個項目的列、工具列的左右分組、PC 前台每頁最上面的「頂部列」、組件規定的外層（如 `TableCell` 的 Content）。
- 不要刪除還有實例在用的母組件或變體；要換掉時，先把實例全部換到新的，再刪舊的。
  - 換巢狀組件時，先換畫面上已改過文字的實例，最後才換外層母組件（如 `TableCell`），否則已填的文字會變回預設字。
- 導航頁（PC、H5）獨立：只套文字樣式，不套變數與組件。
- 背景遮罩（彈窗、下拉、側選單）PC 與 H5 一律綁 `Overlay/Mask`。

## 2. 色彩
色碼取自 Figma 本機 `Theme` 變數（Light 模式，2026-12-17 讀取；Warning 於 2026-12-22 改為橘色）。設計與程式一律用變數名稱。

### 主色與狀態色
| 色階 | Primary | Success | Warning | Error | Info |
|---|---|---|---|---|---|
| color-dark-2 | #6F1916 | #205539 | #904207 | #851E1C | #56483E |
| color | #8B1F1B | #286A47 | #B45309 | #A62623 | #6B5A4E |
| color-3 | #AE625D | #69967C | #CB8651 | #C16763 | #978B81 |
| color-5 | #C58E8A | #93B4A0 | #DAA881 | #D3928E | #B5ACA3 |
| color-7 | #DCBAB6 | #BFD1C3 | #E9CAB0 | #E4BCB8 | #D3CCC5 |
| color-8 | #E8D1CC | #D4E0D5 | #F0DBC8 | #EDD2CD | #E1DCD6 |
| color-9 | #F3E7E2 | #EAEEE6 | #F8ECE0 | #F6E8E3 | #F0EDE7 |

- Primary 另有 color-dark-1 #7D1C18、dark-3 #611613、dark-4 #531310、dark-5 #46100E。
- Info 另有 color-6 #C4BCB4。
- 色階算法（Warning）：color-3／5／7／8／9 ＝主色混入 30／50／70／80／90% 的 #FFFDF8；color-dark-2 ＝主色混入 20% 黑。

### 文字
| 變數 | 色碼 |
|---|---|
| Text/Primary | #351714 |
| Text/Regular | #4A3026 |
| Text/Secondary | #6B5A4E |
| Text/Placeholder | #8A7A6A |
| Text/Disabled | #BCAB9B |
| Text/white | #FFFFFF |
| Text/Link | #8B1F1B |
| Text/Red | #9A201C |
| Text/Blue | #213F90 |

### 底色與框線
| 色階 | Fill | Border |
|---|---|---|
| Blank | #FFFDF8 | #FFFDF8 |
| Extra Light | #FDF9F2 | #F2E8D7 |
| Lighter | #FCF8F0 | #EADBC4 |
| Light | #F8F1E4 | #DFCDB2 |
| Base | #F2E8D7 | #BF9B69 |
| Dark | #EADBC4 | #AC9065 |
| Darker | #DFCDB2 | #94764F |
| Darkest | #D4BC98 | — |

- 頁面底色：Bg/Page #F2E8D7、Bg/Base #FCF8F0、Bg/Overlay #FFFDF8。

### 表格、停用、導航、彩種
| 變數 | 色碼 |
|---|---|
| Table/Header | #D6B98E |
| Table/Label | #EADBC4 |
| Table/Selected | #D6D6F7 |
| Table/Hover | #F5F5FD |
| Table/Banker | #5558C8 |
| Header/Text-Hover、Header/Button-Hover | #FFECC1 |
| Header/Text-Selected、Header/Button-Selected | #F5DCA2 |
| Disabled/Bg | #F8F1E4 |
| Disabled/Border | #DFCDB2 |
| Disabled/Text | #BCAB9B |
| Header/Start | #8B1F1B |
| Header/End | #380705 |
| Header/Nav | #291410 |
| Header/Accent | #F5DCA2 |
| Header/Odds | #C6FF41 |
| Button-Gold/Start → End | #864F1D → #BA814D |
| Lottery/Red | #9B2438 |
| Lottery/Blue | #245B8A |
| Lottery/Green | #286A47 |

### 有色文字（舊版有顏色＝有意義）
舊版只要字有顏色，新版就換成相近色系的既有變數，不可改回黑字。
| 舊版顏色 | 新版變數 | 用在 |
|---|---|---|
| 藍 | Text/Blue | 標題裡的玩法名稱（特码、两面盘、整合）、快選連結、投注選項 |
| 紅 | Text/Red | 賠率、開獎倒數、長龍期數、分頁數字、前三中三后三 Active |
| 綠 | Success/color | 期號、注单號、下注金额提示 |
| 棕／金 | Warning/color（橘） | 生肖 |
| 波色紅／藍／綠 | Lottery/Red／Blue／Green | 紅波、藍波、綠波的字 |

**所有文字連結**（可點擊跳轉或操作的文字，例如官方網站網址、英国福彩网、「详情」、帳號名稱、日期）一律用 `Text/Link`（紅 #8B1F1B），舊版是藍色也改紅。例外：快選維持 Text/Blue；不能點的藍字也維持 Text/Blue。

- 玩法名稱：在**標題**用 Text/Blue（例「宾果六合彩 特码」的「特码」）；**表格上方的標籤**用 Text/Primary（例「特码」「连码 (可选择2~10选项)」）。
- 例外：快捷／一般切換（見 4.1）、分頁「首页／上一页／下一页／尾页」（用 Button「文字」類型預設色）不套藍字。

### 數據顏色（金額，全域預設）

| 金額 | 顏色變數 |
|---|---|
| 正數 | `Text/PricePositive`（指向 `Success/color`） |
| 負數 | `Text/PriceNegative`（指向 `Error/color`） |
| 0 | `Text/Primary` |
| 余额、下注金额（含投注金额）、占成 | 永遠 `Text/Primary`，不分正負 |

- 盈亏照此表。
- 例外：「今日输赢」的數字不管輸贏都用 `Text/Primary`，前台 PC、H5、後台都一樣。
- 例外：後台「即时注单」照 `phoenix-backend-pc/rules.md` 的「即时注单數據顏色」。
- 例外：後台報表的正數照後台規則用 `Text/Primary`。
- 只適用於金額；賠率、期號、注單號等照「有色文字」表。

### Icon 色
| 變數 | 色碼 | 用途 |
|---|---|---|
| Icon/Primary | #351714 | 強調、標題旁 |
| Icon/Regular | #4A3026 | 預設 |
| Icon/Secondary | #6B5A4E | 次要、輔助 |
| Icon/Placeholder | #8A7A6A | 輸入框提示 |
| Icon/Disabled | #BCAB9B | 停用 |
| Icon/white | #FFFFFF | 深色或主色底 |
| Icon/Link | #8B1F1B | 連結型 |

## 3. 命名、文字、圓角
- 文字樣式：`{weight}/{size名}-{Weight}`，例 `bold/body3-Bold`。字型 Noto Sans SC。
- 字級／行高：Headline1 20/28、Headline2 18/26、Headline3 16/24、body1 14/22、body2 13/22、body3 12/20。
- `regular/light14-Regular`（14/14）：只限 H5 的 `H5BallCard` 使用，其他組件用 body1。
- 最小字級 12px，前台、後台、H5 都一樣；body4（11/16）停用，原本用 body4 的改用 body3。
- Icon：kebab-case，例 `chevron-down`。
- Frame（畫面、區塊、容器）名稱一律用繁體中文，前台 PC、後台 PC、H5 都一樣。例：`個人資訊`、`修改密碼`、`網路測速`。
- 組件名稱用英文 PascalCase，例 `NavItem`、`TableCell`；號碼球為 `Ball_彩種`。前台 PC、後台 PC、H5 都一樣。
- 變體屬性名稱與值可用繁體；畫面上的文字內容照設計稿（簡體字樣不改）。
- 圓角變數：Radius/None 0、Small 2、Base 4、Large 8、Round 20、Circle。圓角一律綁變數，不直接填數字。
- 圓角套用：

| 對象 | 圓角 |
|---|---|
| 卡片、表格、TableCell、頁籤 | Radius/None（0） |
| Button、Input、多行訊息輸入框、Select、SelectMenu（PC） | Radius/Small（2） |
| 彈窗（客服、設置、测速） | Radius/Small（2） |
| 賽車號碼球 Ball_Car | Radius/Base（4） |
| H5 Button、Input | Radius/Circle |

## 4. 共用組件

### 4.1 Button
| 類型 | 預設 | 按下 | Active | 用途 |
|---|---|---|---|---|
| 主要 | Primary/color 底、白字 | color-dark-2 底 | color-dark-1 底＋Border/Base 框 | 訂單、確定、確認、查詢、新增、GO、修改、快速關盤、控盤切換 |
| 次要 | Fill/Blank 底、Border/Base 框 | Fill/Light 底 | Primary/color-9 底、Primary 框與字 | 重置、返回、日期快選、提醒 |
| 文字 | 無底、Primary 字 | color-9 底 | color-8 底、color-dark-2 字 | 取消、編輯 |
| 狀態-成功 | Success 框與字 | Success/color-9 底 | Success 實心、白字 | 啟用、成功、特碼、非特碼 |
| 狀態-危險 | Error 框與字 | Error/color-9 底 | Error 實心、白字 | 失敗、刪除 |
| 狀態-處理中 | Info 框與字 | Info/color-9 底 | Info 實心、白字 | 處理中 |
| 客服 | Header/Accent 底、Text/Primary 字、耳機圖示 | Fill/Darkest 底 | Header/Button-Selected 底＋Border/Base 框 | 在線客服 |
| 強調 | Primary 底、Border/Dark 框、Header/Accent 字、chevron-down | color-dark-2 底 | color-dark-1 底＋Border/Base 框 | 查看近期開獎 |

- 停用：Disabled/Bg、Border、Text（文字按鈕只改字色）。
- Hover（PC；組件屬性 `狀態＝Hover`，未列出的部位同預設）：

| 類型 | Hover |
|---|---|
| 主要 | Primary/color-3 底 |
| 次要 | Border/Darker 框 |
| 文字、狀態-成功、狀態-危險、狀態-處理中 | Fill/Light 底 |
| 強調 | Header/Text-Hover 框與字、圖示 |
| 客服 | Header/Button-Hover 底（PC、H5） |

- H5 是觸控，除客服外不做 Hover。
- PC 尺寸：高 24、Radius/Small、12px，文字 `medium/body3-Medium`。
- H5 尺寸：高 40、Radius/Circle、14px，文字 `regular/body1-Regular`（不用粗體）。
- 寬度一律整數且為 4 的倍數（依內容寬往上取），不可有小數點；改按鈕文字後要重新取寬。
- 最小寬度：PC 56、H5 64（文字按鈕不設），設在 `Button` 組件的 Min width。
- 尺寸變數 `Size/Button/…`：Small 20、Default 24、Medium 32、Large 40。PC 高 24＝Default、H5 高 40＝Large（Small、Medium 暫未使用）。
- 客服、強調按鈕固定帶圖示（PC 16、H5 20，與文字間距 4），寬度依內容。

- 快捷／一般切換：Button 次要；選中＝狀態 Active，未選中＝狀態 預設（文字 Text/Primary）。各彩種一致。

### 4.2 Input／下拉／textarea
| 狀態 | 底色 | 框線 1px |
|---|---|---|
| 預設 | Fill/Blank | Border/Base |
| Hover | Fill/Blank | Border/Darker |
| 聚焦／下拉展開 | Fill/Blank | Primary/color |
| 停用 | Disabled/Bg | Disabled/Border |
| 錯誤 | Fill/Blank | Error/color |
| Placeholder | Fill/Blank | Border/Base，字 Text/Placeholder |

- 尺寸變數 `Size/Input/…`：Small 20、Default 24、Medium 32、Large 40。`尺寸＝PC`（預設）高 24＝Default；`尺寸＝sm` 高 20＝Small；`尺寸＝H5` 高 40＝Large。
- PC／sm：Radius/Small、左右內距 4、body3；H5：Radius/Circle、左右內距 12、body1。
- 與按鈕或「预设」勾選框放在同一列的 Input／下拉一律用 `尺寸＝PC`（24px）；表格格內等其他地方可用 `sm`。
- 下拉選單用 `Select` 組件（不用 Input 代替）：`尺寸＝PC`（24，預設）／`sm`（20）；狀態 預設、Hover、展開、停用、錯誤。
- 選項清單用 `SelectMenu`＋`SelectOption`：預設 Fill/Blank、Hover Fill/Light、選中 Primary/color-9 底＋Primary 字、停用 Disabled/Text。
- `SelectMenu`（PC）內有 4 個選項，第 4 個預設隱藏，需要時打開。
- 下拉圖示：收合 chevron-down、展開 chevron-up，不用文字符號。
- 文字 Text/Primary，停用 Disabled/Text；預設寬 160，可拉寬。

### 4.3 Checkbox／Radio
- 16×16，與文字間距 4，文字 body3。多選用 Checkbox，單選用 Radio。
- 選中：Checkbox 為 Primary 底白勾；Radio 為 Primary 框＋8×8 圓點。
- 未選：Fill/Blank 底、Border/Darker 框。停用：Disabled 色。
- 文字 Text/Primary；Checkbox 勾為 check 圖示 12。
- 群組：上方放 GroupTitle，選項間距 8，需要換行用 Wrap。
- GroupTitle：`bold/body3-Bold` 標題＋1px Border/Light 延伸線，間距 8。

### 4.4 Icon
- 線條式、描邊 1.5；尺寸 12／16／20／24。
- 只用 Guidelines 頁的 Icon 組件實例，不貼向量、不攤平。
- 圖層統一：每個 Icon 組件 24×24，底下只有一層 `Union`（聯集），顏色填在 `Union` 的填色，預設 `Icon/Regular`。改色改 `Union`，不改裡面的線條；新增圖示照做。
- 顏色綁本機 Theme 的 `Icon/*` 變數，不綁遠端函式庫變數。
- 顏色在主組件綁定，實例不覆寫；單一圖示只用一個顏色。
- 例外：放在深色或主色底上的圖示（如 H5 Header、選單按鈕），可在實例改綁 `Icon/white`。

### 4.5 表格
| 部位 | 底色 | 文字 |
|---|---|---|
| 表頭 | Table/Header（不用漸層；下注區表格例外，見下） | 粗體 Text/Primary（強調欄 Text/Red） |
| 資料格 | Fill/Blank | Text/Primary |
| 首欄分類／標籤格 | Fill/Base | 依各頁 |
| 小計／總計 | Fill/Base | 粗體 |

> 同一張表同時有首欄分類與小計／總計列時（兩者同為 Fill/Base），總計列上方加一條較深的 1px 線區隔，底色不改。

- 下注區表格表頭（`TableRow` 類型＝表頭）高 28，用 `TabItem` 組件（Color Style `淺咖漸層`，各彩種一致）；統計、長龍、走勢維持原底色；下注區頁籤見下。
- 框線 Border/Light 1px。沒有小計需求就不加。
- 格預設只有底線（停押格例外，四邊 Disabled/Border）。需要舊版格線樣式時，`TableCell` 設 `右線＝有`；最右一欄維持 `無`（由外框呈現）。前台 PC 下注頁以外的表格一律用格線，範圍見前台 PC 規則「表格格線」。
- 組件集內每個變體寬高用 FIXED、不用 FILL，且都要有 Content 外層。
- `TableCell` 類型：表頭、資料、次表頭。次表頭用於項目標籤，Fill/Base 底、Text/Primary 字，只有預設狀態。
- 「序号」「编号」欄：表頭和內容一律水平置中（`TableCell` 對齊＝中），文字 Text/Primary；格內改放 `Checkbox` 時也置中。前台 PC、後台 PC、H5 都一樣。
- TableCell：預設寬 100、左右內距 8。Hover 為 Table/Hover，選中為 Table/Selected。
- 表格列狀態（`TableCell`、`TableRow` 屬性「狀態」）：

| 狀態 | 底色 | 用途 |
|---|---|---|
| 預設 | Fill/Blank | 一般 |
| Hover | Table/Hover | 滑鼠移上去 |
| 選中 | Table/Selected | 已選注項；連碼的「拖」 |
| 拖胆 | Table/Banker | 連碼拖胆的「胆」 |
| 停押 | Info/color-8（四邊框 Disabled/Border） | 停止下注的格子；前台不可下注，後台仍可調整賠率 |
| 封盤 | Fill/Blank（文字 Text/Disabled） | 整期停止下注，只用於前台；後台封盤的格子用「停押」狀態，加、減按鈕用 Disabled、不可調整賠率，見後台 `rules.md` |

  - 狀態套整列（球號、賠率、勾選框或金額格一起換）。
  - 拖胆列的文字、icon 預設白色（文字 Text/white、icon Icon/white），賠率也用白色，不套 Text/Red。號碼球、輸入框、勾選框維持組件原樣。
- TableCell 高度用屬性「尺寸」，高度綁變數 `Size/Table/…`：

| 尺寸 | 變數 | 高度 | 內容限制 |
|---|---|---|---|
| XS | Size/Table/XS | 20 | 只能放純文字 |
| Small | Size/Table/Small | 24 | 只能放純文字 |
| Default | Size/Table/Default | 28 | 表頭、資料列預設值，可放球、輸入框 |
| Medium | Size/Table/Medium | 36 | 無限制 |
| Large | Size/Table/Large | 40 | 無限制 |

- 表頭（類型＝表頭）預設就是 Default 28；XS、Small 不放球、輸入框、圖示。資料列目前只有 Default。
- TableCell 插槽：屬性「插槽」（Slot）＋「顯示插槽」（布林，預設關），只有「內容＝有值」的變體有。用來在格內放任意組件（單選、勾選、下拉、輸入框、按鈕、圖示、號碼球）。
  - 插槽寬度 FILL、高度 HUG（最小 20），內容依「對齊」排列；開插槽時關閉「顯示文字」。
  - 放進插槽的物件若原本是絕對定位，要改回自動排列。
  - XS、Small 的插槽同樣遵守上表的內容限制；多行內容由使用處把格高改大。
  - 已知問題：XS／Small／Medium／Large 變體的格內文字未綁定「文字」屬性，要直接改文字圖層。
- 操作欄分隔線：同一格有兩個以上的操作（例：详情、修改、删除）時，操作之間要加分隔線。
  - 分隔線用 `NavDivider`（1×12、`Primary/color-5`），不用「|」文字，左右間距 `Space/4`；第一個操作前面、最後一個操作後面不加。
  - 參考畫面：前台 PC「方式投主頁-有方案」。
- 一般資訊類表格（下注狀況、帳戶歷史、開獎結果、個人資訊、網路測速等）的表頭一律用 `TableCell`（類型＝表頭、尺寸＝Default），不手建表頭格。下注區 `TableRow` 的表頭用 `TabItem`（見 TableRow）。
- 卡片標題（CardHeader、Header）不是表格表頭，不用 TableCell。
- 外圍一圈框線；最後一列移除底線（TableRow 設「末列＝是」）。
- 重疊的框線只保留 1px：表格最下面一列不畫底線、最右邊一欄不畫右線（交給外框或卡片框）；停押格也一樣，相鄰邊只畫一邊。
- `TableCell`「停押」預設四邊有框：並排時只留右線和下線，最右一欄不畫右線。例外：下注頁的號碼表（`TableRow` 狀態＝停押）只留底線、不畫直線，和一般狀態一樣。
- 並排表格列數要相同，不足補空值列。

#### 下注區頁籤（SubTabs：前三／中三／后三）
| 狀態 | 底色 | 文字 |
|---|---|---|
| 預設 | 淺咖漸層（Color Style） | 粗體 Text/Primary |
| Hover | Fill/Base | 粗體 Text/Primary |
| Active | 深咖漸層（Color Style） | 粗體 Text/Red |

- 組件：`SubTabs`（屬性「選中」＝前三／中三／后三），內含 `TabItem`（屬性「文字」「狀態」）。
- 同一時間只有一個 Active；點擊切換、滑過顯示 Hover。

- RD 沒有 Figma 付費席位，看不到 Dev Mode Annotation。互動狀態（如列 Hover）一律在畫面旁放畫布「RD說明」框：觸發方式、色票名稱＋色碼、預設與該狀態對照。

#### 網速時間狀態
| 狀態 | 例 | 文字顏色 |
|---|---|---|
| 快速 | 26毫秒 | Success/color |
| 一般 | 127毫秒、测速中... | Text/Primary |
| 超时 | 超时 | Error/color |

目前使用中的線路名稱用 Success/color。快速／一般的毫秒分界：待確認。

### 4.6 開獎號碼球
| 組件 | 彩種 | 外形 | 球號 |
|---|---|---|---|
| Ball_Car | 賽車、飛艇 | 方形 24×24、Radius/Base（4） | 1–10（10 色） |
| Ball_SSC | 時時彩 | 圓 24 | 0–9（藍） |
| Ball_Happy | 快樂彩 | 圓 24 | 01–20（19、20 紅） |
| Ball_K3 | 快三 | 骰子，方形 24×24、Radius/Base（4） | 1–6（1、4 點為紅點，其餘深色點） |
| Ball_Six | 六合彩系列（賓果、加拿大、香港六合彩、天天彩） | 圓 24 | 01–49（紅／藍／綠波） |

- 用實例切換球號，不手改顏色或文字。
- 球號 `bold/body1-Bold` 置中；球體帶內緣亮邊、外陰影，數字帶輕陰影。
- Ball_Car 字色：1、7 號黑字，其餘白字。
- 紅波：01 02 07 08 12 13 18 19 23 24 29 30 34 35 40 45 46
- 藍波：03 04 09 10 14 15 20 25 26 31 36 37 41 42 47 48
- 綠波：05 06 11 16 17 21 22 27 28 32 33 38 39 43 44 49
- 漸層使用 Figma Color Styles（`彩球/…`），改色改 Style，不改組件。色標不需要綁變數。

| Style | 漸層 |
|---|---|
| 彩球/Car-1～10 | 依序：#FDE047→#EAB308、#3B82F6→#1D4ED8、#475569→#1E293B、#FB923C→#EA580C、#22D3EE→#0891B2、#6366F1→#4338CA、#CBD5E1→#94A3B8、#F87171→#DC2626、#BE123C→#881337、#34D399→#059669 |
| 彩球/Blue（時時彩、快樂彩 01–18） | #60A5FA→#2563EB→#1D4ED8 |
| 彩球/Six-Red（快樂彩 19、20 共用） | #FB7185→#E11D48→#BE123C |
| 彩球/Six-Green | #34D399→#059669→#047857 |
| 彩球/Six-Blue | #38BDF8→#0284C7→#0369A1 |

### 4.7 六合彩系列
- 賓果六合彩、加拿大六合彩、香港六合彩、天天彩：玩法規則與號碼球都一樣（球用 Ball_Six）。
- 畫面與組件共用，各彩種只換名稱、期數與開獎資料。
- 期数卡片（內容 `BetSlipContent`）不顯示「数量」「总金额」兩列，把組件裡的兩個「總計」列隱藏；賽車、時時彩等其他彩種保留。

### 4.8 彩種清單（簡體，畫面文字照此寫法）
| 系列 | 彩種 | 球組件 |
|---|---|---|
| 賽車 | 英国赛车、英国极速赛车、宾果赛车(前)、(后)、(前1)、(后1)、加拿大赛车(前)、(后)、(前1)、(后1) | Ball_Car |
| 飛艇 | 英国飞艇 | Ball_Car |
| 時時彩 | 英国时时彩、英国极速时时彩、宾果时时彩(一)～(四)、加拿大时时彩(一)～(四) | Ball_SSC |
| 快樂彩 | 英国快乐彩、英国极速快乐彩 | Ball_Happy |
| 快三 | 英国快三、英国极速快三 | Ball_K3 |
| 六合彩 | 香港六合彩、英国天天彩、宾果六合彩、加拿大六合彩 | Ball_Six |

- 共 29 個，分三個系列；要分組或列出全部彩種時，照這個順序：

| 系列名稱 | 彩種（由左到右、由上到下） |
|---|---|
| 经典系列（11） | 英国赛车、英国极速赛车、英国飞艇、英国时时彩、英国极速时时彩、英国快乐彩、英国极速快乐彩、英国天天彩、英国快三、英国极速快三、香港六合彩 |
| 宾果系列（9） | 宾果六合彩、宾果赛车(前)、(后)、(前1)、(后1)、宾果时时彩(一)、(二)、(三)、(四) |
| 加拿大系列（9） | 加拿大六合彩、加拿大赛车(前)、(后)、(前1)、(后1)、加拿大时时彩(一)、(二)、(三)、(四) |

- 後台、H5、前台 PC 的加拿大系列都是這 9 個；前台 PC 收在 GameNav 的「更多游戏」裡。加拿大2.0、加拿大网盘 目前不加。
- 前台「下注状况」的彩種按鈕目前 18 個，依序：英国赛车、英国极速赛车、英国飞艇、英国时时彩、英国极速时时彩、英国快乐彩、英国极速快乐彩、英国天天彩、英国快三、英国极速快三、香港六合彩、宾果六合彩、宾果赛车(前)、宾果赛车(后)、宾果时时彩(一)、(二)、(三)、(四)。

### 4.9 分頁與頁尾
- `Pagination`（前台 PC、後台 PC 共用）：每頁筆數 `Select`＋頁數文字＋首页／上一页／下一页／尾页（Button「文字」）＋頁碼 `Input`＋GO（Button 主要）。
- 高 24；Select 與按鈕寬 56、Input 寬 40、間距 Space/Small-8。
- 頁數文字用屬性「頁數文字」修改；數字用 Text/Red，改字後要確認顏色。
- H5 用 `H5Pagination`，版型不同。
- `Footer`：寬 1920、高 24，前後台共用。

## 5. 前台導航（Header）
寬 1920 的前台版型。

- `Header`：高 52；Logo、開獎資訊、導航、帳號、右側尾段（484）。
- `NavItem`（48×20）：預設白字、Hover Header/Text-Hover 字加底線、按下 Primary/color-7、Active Header/Text-Selected。
- 導航兩列，每列 4 項，項目與分隔線間距 8。
- `NavItem` 可開左／右圖示（16，與文字間距 4），圖示與文字同色。
- `GameNav`：高 32。`GameNavTab` 預設透明白字、Hover Primary/color-dark-1 底＋Header/Text-Hover 字、Active Fill/Base＋Text/Primary。左右內距 16、上下 6。
- GameNav 彩種連結分隔線 1×16（Primary/color）。右側「在线客服」用客服按鈕。
- `SubNav`：高 24（綁 `Size/Icon/24`）、底色 Header/Start。`SubNavItem` 預設白字、Hover 加底線、Active 為 Header/Text-Selected 粗體。
- SubNav 左右內距 12、項目間距 8；分隔用 `NavDivider`（1×12、Primary/color-5），不用「|」文字。
- 同一時間只有一個 Active（GameNav 的頁籤與連結各一個）。

## 6. 待確認
- 號碼球屬性名稱不一致，建議統一為「球號」。
- Checkbox／Radio 的 Hover、聚焦、錯誤狀態。
- 空狀態、側邊選單樣式尚未定義。
- Input 錯誤提示文字尚未做成變體（佔位字已有 Placeholder 狀態）。
- 前台「下注状况」的彩種按鈕沒有 宾果赛车(前1)、(后1)，GameNav 有，是否補上待確認。
- 宾果六合彩、英國天天彩的下注表結構尚未確認，TableRow 是否需要「球＋文字＋輸入框」變體待定。

### 彈窗（PC）
共通：背景遮罩用變數 `Overlay/Mask`（黑 40%，來源 Color/Light/Overlay/Mask）；彈窗底色一律綁 `Bg/Overlay`（客服、設置、测速皆同）；圓角 `Radius/Small`（2）。

陰影：所有彈窗（PC、H5，有沒有遮罩都一樣）一律套 Effect Style `Popup/浮動陰影`（#351714 23%，X 0、Y 0、模糊 12），不手填數值。

| 彈窗 | 組件 | 尺寸 | 結構 |
|---|---|---|---|
| 客服 | `客服諮詢視窗` | 416×320，左上角 | 品牌標頭（Primary/color-dark-2＋`Logo_KOVA`，高 76）→ 歡迎標題 → `多行訊息輸入框`（383×86）→ `Button` 主要「发送」（H5 尺寸，高 36） |
| 設置（選擇顯示遊戲） | `Popup/选择显示游戏` | 寬 280，置中 | TitleBar（Fill/Light，高 44，標題＋X）→ `彩種排序列表`（高 36，含下框線，含上下箭頭；彩種維持畫面現有的，不用補到 29 個）→ 底部（Error/color-8、提示 Text/Red、`Button` PC：确认主要、取消／重置次要） |
| 网络测速 | `Popup/测速` | 寬 400，置中 | TitleBar（同設置彈窗）→ 兩張 `TableCell` 格線表（欄寬 220／86／52） |
| 提醒音效 | `Popup/提醒音效` | 寬 350，高 318 | TitleBar（同設置彈窗）→ 外框表（Border/Light）：`Radio` 靜音＋音效 1～5（音效列右側 `volume-2` 圖示格，寬 40）→「提醒时间」`TableCell` 資料＋`Select`（PC）→ 按鈕列：`Button` 次要「更新」「关闭」，置中 |
| 提示（超出單個玩法投注限制） | `Popup/提示` | 寬 252 | TitleBar（同設置彈窗，標題「信息」）→ 訊息文字（屬性「訊息」，Text/Primary、body3，水平置中，可換行）→ `Button` 主要「确定」，置中 |
| 下注明細（點擊快選） | `Popup/下注明細` | 寬 400 | TitleBar（標題「下注明细(请确认注单)」）→ 快速設定列（綠字 Success/color「快速设定金额：」＋Input PC）→ 外框表（Border/Light）：表頭 `TableCell` 表頭（明细／赔率／下注金额）、資料列 `TableCell` 資料（賠率 Text/Red）＋金額格（Input PC＋紅底 icon/delete）、合計列（注数、总金额）→ 按鈕列：`Button` 主要「确认」「取消」，置中 |

### 間距
- 內距、間距一律綁 `Space/…` 變數（Space/0、2、4、6、8、12、16、20…）。優先用 4 的倍數；`Space/6` 為例外，只用於 QuickInput 上下內距。遇到 7、13 這類值，取最接近的變數（例：Popup/选择显示游戏 間距 12）。
- 組件內部（實例裡的 frame）以組件本身的綁定為準，畫面層不覆寫。

### TableRow（下注表的列）
- 屬性：欄數（1／2／3）、類型（表頭／資料）、球（否／是，僅 2 欄）、封盤（否／是，僅資料列）、底線（有／無）。
- 結構：橫向 auto layout。資料列裡面是 `TableCell` 實例（置中對齊、寬度 FILL）；表頭列裡面是 `TabItem` 實例（狀態＝預設、寬度 FILL），樣式與下注區頁籤相同（淺咖漸層、粗體 Text/Primary）。表頭、資料列高都是 28（同 TableCell 尺寸 Default）。
- 下注表、名次表、冠亚和表的列一律用 `TableRow` 實例，不手建 row frame；改文字／球號／輸入框時改實例內的 TableCell。
- `TableRow` 只用於下注類表格（下注表、名次表、冠亚和表、長龍排行）。下注状况、账户历史、开奖结果、个人资讯、修改密码等資訊類表格欄寬不一、有合併格，直接用 `TableCell` 排列，不套 TableRow。
- 多組並排（冠亚和表，4 組）：前 3 組的 TableRow 右側加 1px `Border/Light` 分隔線，最後一組不加；分隔線設在 TableRow 實例上（只開右線，`strokesIncludedInLayout` 開啟），不用空白間距。
- `DragonRankContent`（長龍排行）也用 `TableRow`（欄數=2）；期數文字用 Text/Red（實例內覆寫顏色，不另做變體）。

### 組件放置（Figma Guidelines）
- `全域/…`：不含遊戲或頁面內容、各端都能用的基礎組件。`全域/一般組件` 現有：Checkbox、Radio、Input、多行訊息輸入框、Select、SelectOption、SelectMenu、TableCell、TableRow、Pagination、Footer。
- `前台組件`：含前台版面或遊戲內容（Header、導航、卡片、走勢、下注、前台彈窗等）。

## 7. Git 協作
- 各人改各自資料夾（例：後台改 `phoenix-backend-pc`，H5 改 `phoenix-frontend-h5`）：直接在 `main` 作業，不用開分支。開始前先 Pull，做完立刻 Commit、Push。
- 要改 `common.md`（共用規則）：一律另開分支，例如 `common-圓角規則`，只改要改的那一段，開 PR 讓另一人看過再 Merge，Merge 後兩邊 Pull `main`。
- 改 `common.md` 前先通知團隊。
