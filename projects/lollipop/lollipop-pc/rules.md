# Lollipop PC 規則

先遵守 `../common.md`，尤其是最前面的「必守：所有數值綁變數，且是 4 的倍數」，每次完成前都要全部檢查一遍。以下只寫 PC 的部分。2026-12-31 更新。

## 版面
- 畫面寬 1920，綁 `Size/1920`；最小高 919，綁 `Size/919`，見 common.md「畫布高度」。
- Header、Footer 左右 padding 240，綁 `Space/240`。
- PC 是內容基準，H5 向 PC 對齊。
- Hero 主視覺為疊圖，可不用 auto layout，但要命名標註。

## 元件
- 常用彩種、Header、Footer、按鈕、頁籤、連結、彩種卡片使用元件實例，不手刻。
- 彈窗、下拉、搜索結果等新畫面沿用現有按鈕、頁籤、輸入框樣式，不照草圖另做。
- 同名並列的「卡片行」×3、「常用彩種」×6 要依內容命名區分。

## 元件清單（Guidelines page）
| 元件 | Variant | 屬性 | 用在 |
|---|---|---|---|
| Button/Primary | Size=Large／Small × State ×5 | Label | Large：Hero「查看走势」；Small：選號分析「统计号码」、開獎調用「复制调用代码」 |
| Button/Secondary | State ×5，另有 Loading（給 H5「加载更多」用，見 H5 md） | Label、Show Icon、Icon（預設 volume-2） | Header「在线客服」、選號分析「清空」 |
| Button_Menu | Default／Hover／Active／Pressed／Focus／Disabled | Label | Header 導覽 |
| Header | State=Default／Search | — | 頁首；Search 為搜索彩種時輸入框拉長的狀態 |
| 下拉彩種 | Type=Lobby／Video | — | Header「彩票大厅」「开奖直播」下拉 |
| 選單_官網 | State ×5 | Label | 彩票大廳下拉的官方網站列 |
| 選單_彩種 | State ×5 × Layout=Plain／Video | Title、Video card title、Show New | 下拉的彩種項目；彩票大廳用 Plain，開獎視頻用 Video（右側帶按鈕） |
| 選單_按鈕_開獎視頻 | State ×5 | Label | 開獎視頻下拉的彩種項目右側，前方用 play icon（12）；文字依彩種為「开奖直播」或「开奖视频」 |
| 編輯彩種/已選項 | State ×5 | — | 常用彩種-編輯彈窗 |
| 編輯彩種/可選項 | Checked=On／Off × State ×5 | — | 常用彩種-編輯彈窗 |
| 搜索彩種/結果項 | State ×5 | Label、Period、Time | 搜索彩種彈窗 |
| 聲音按鈕 | Sound=On／Off × State（Default／Hover／Pressed／Focus／Disabled） | 無 Label | 開獎資訊卡 |
| Tab | Selected=On／Off × State ×5 | Label、Show Icon、Icon（預設 chevron-left）、Show Label | 分類頁籤；分頁箭頭與「…」；選號分析分類切換與選項 |
| Link | Size=Small／Medium × State ×5 | Label | 「编辑」、卡片功能連結、H5 加拿大KENO、賓果彩開獎直播的「加载更多」（隱藏箭頭）；內建 chevron-right（Small 12、Medium 16） |
| 彩種卡片 | Type=Default | Content（INSTANCE_SWAP） | 開獎卡片，固定 4 個連結 |
| 倒數膠囊 | State=Default／Urgent／Drawing | Label（Drawing 固定「开奖中」） | 卡片倒數；香港六合彩「x时x分x秒」、短期彩種「x分x秒」；寬度跟著文字，padding 左右 8／上下 4 綁 Space 變數 |
| Hero 下一期開獎 | Slide=1／2／3 | — | 首頁 Hero 輪播，1440×400；規則見 common.md「Hero 輪播」 |
| 輪播指示 | Active=1／2／3 | — | Hero 底部圓點，PC、H5 共用，56×8 |
| Hero 倒數 | Size=Large／Small × State=Countdown／Drawing | Show Hour（預設開）、Show Day（預設關） | 首頁 Hero；PC 用 Large（三格共 288×92）、H5 用 Small（三格共 128×44）；圓角 Large 20、Small 8 |
| 倒數方塊 | Size=Large／Small（PC 用 Large）× State=Countdown／Drawing | Show Day（預設關），各格可個別修改 | 開獎資訊卡倒數；香港六合彩「時:分:秒」，短期彩種隱藏「時」；Drawing 顯示灰色「开奖中」 |
| 倒數方塊/單格 | Size=Large／Small | Label（數字）、Unit（單位） | 倒數方塊的單格 |
| 標籤/NEW | Size=Default／Small | Label | Default：開獎直播／開獎視頻按鈕右上角；Small：下拉彩種名稱右側 |
| 卡片內容/六合彩・賽車・KENO・時時彩 | — | — | 彩種卡片的內容插槽 |
| 麵包屑 | — | Label（目前頁面） | 開獎調用、免責聲明（PC、H5 共用）；「首页」用 Link `Size=Medium` 帶箭頭，後接目前頁面文字 |
| Input | Size × State（Default／Focus／Disabled／Error…） | Label、Show Icon、Show Clear（兩者預設關） | 輸入框 |
| 年份選擇 | — | Label、Value | 選號分析標題列 |
| 多行輸入框 | State=Placeholder／Filled | Placeholder | 選號分析 |
| 號碼球_六合 | — | Color、Number | 六合彩號碼球 |
| 號碼球_賽車 | — | Number | 賽車號碼 |
| 號碼球_時時彩 | — | Number | 時時彩號碼（藍底） |
| 號碼球_賓果彩 | — | Number | 賓果彩號碼 01–80（藍底，28×28，字 12） |
| 號碼球_KENO | Style=Gloss／Ring × Size=Small／Default／Large × Color=Yellow／Blue／Red／Green／Empty | Number、Show Super（超级奖号的紫框，預設關） | 加拿大KENO、賓果彩開獎直播，PC、H5 共用；28、32、36 |
| KENO/號碼格 | Style=Gloss／Flat × Color=Default／Waiting／Yellow／Blue／Red／Green | Number | 號碼盤的一格，PC、H5 共用 |
| KENO/號碼盤 | Style=Gloss／Flat × State=Default／Waiting（Flat 只有 Default） | — | 加拿大KENO、賓果彩開獎直播，1–80 |
| KENO/狀態標籤 | Type=Bonus／Soon（Soon 目前不用） | Label | 加拿大KENO、賓果彩開獎直播的卡片，寫 Keno Bonus 或超级奖号，PC、H5 共用 |
| KENO/Bonus角標 | Type=CornerLarge／CornerSmall／Inline（CornerSmall 目前不用） | Label | 加拿大KENO_開獎直播-2（備用），PC、H5 共用；CornerLarge（高 28）用在最新開獎，Inline（高 24）用在歷史開獎記錄 |
| KENO/排序開關 | Value=Order／Size × State ×5 | — | 加拿大KENO、賓果彩開獎直播，PC、H5 共用；開關 40×24 |
| KENO/開獎卡片 | State=Default／Waiting | — | 加拿大KENO、賓果彩開獎直播，寬 464 |
| KENO/歷史記錄項 | — | Period、Time、Show Divider | 加拿大KENO_開獎直播-2（備用）的歷史開獎記錄 |
| 彩種Logo | — | Type（英文值見 common.md） | 彩種圖示；每個 variant 固定 184×184 |
| 開獎結果/開獎資訊卡 | Type=MarkSix／SSC／Racing／Bingo | — | 開獎結果頁上方 |
| 號碼球_大小單雙 | Shape=Circle／Square × Color=Red／Blue | Label | 號碼分布的显示大小、显示单双；Circle 給時時彩、Square 給賽車，28×28，PC、H5 共用 |
| 子導覽頁籤 | Selected=On／Off × State ×5 | Label | 開獎結果/子導覽、H5/子導覽 |
| 開獎結果/子導覽 | — | — | 開獎結果相關頁，最多 5 個子導覽頁籤 |
| 分頁 | — | — | 表格下方；頁碼 40×40、輸入框高 40 |
| 號碼生肖 | Layout=Vertical／Horizontal | Label | 號碼與生肖組合 |
| 開獎記錄/表頭、開獎記錄/資料列 | 資料列：Row=Odd／Even | — | 六合彩表格 |
| 開獎記錄/表頭_時時彩、開獎記錄/資料列_時時彩 | 資料列：Row=Odd／Even | — | 時時彩表格 |
| 開獎記錄/表頭_賽車、開獎記錄/資料列_賽車 | 資料列：Row=Odd／Even | — | 賽車表格 |
| 開獎記錄/表頭_賓果彩、開獎記錄/資料列_賓果彩 | 資料列：Row=Odd／Even × State=Default／Drawing | — | 賓果彩表格 |
| 開獎記錄/篩選面板 | Type=Zodiac／Number／Element／Animal／SSC／Racing | — | 號碼分布頁 |
| 開獎記錄/號碼統計_時時彩、開獎記錄/號碼統計_賽車 | — | — | 今日雙面／號碼統計頁 |
| 長龍標籤 | — | Label、Count | 長龍提醒；固定 184×36 |
| 開獎記錄/長龍提醒、長龍提醒_賽車 | — | — | 今日長龍提醒頁 |
| 長龍提醒/分類列 | Expanded=On／Off × State ×5 | Label、Icon | 長龍提醒頁左側的彩種分類 |
| 長龍提醒/期數標籤 | Level=Default／Warning／Danger | Label | 長龍提醒頁的連續期數 |
| 長龍提醒/表頭 | — | Count Title | 長龍提醒頁表格 |
| 長龍提醒/資料列 | Row=Odd／Even | Game、Position | 長龍提醒頁表格 |
| 走勢圖表/類型頁籤 | Size=Large／Small × Selected=On／Off × State ×5 | Label | 走勢圖表頁切換赛车、时时彩；PC 用 Large（20）、H5 用 Small（16） |
| 走勢圖表/節點 | — | Label | 走勢折線圖的號碼圓點，24×24 |
| 走勢圖表/彩種卡 | — | Title、Logo | 走勢圖表頁下方的彩種卡 |
| 冷熱標籤 | Type=Cold／Warm／Hot | — | 冷熱分析 |
| 形態標籤 | Color=Default／Red／Blue／Green | Label | 冷熱分析 |
| 冷熱分析/表頭 | — | Label（首欄：号码／形态／球次／名次） | 冷熱分析 |
| 冷熱分析/資料列_號碼、冷熱分析/資料列_雙面 | Row=Odd／Even | — | 冷熱分析 |
| 特碼分析/表頭 | — | — | 特碼分析 |
| 特碼分析/資料列 | Row=Odd／Even | — | 特碼分析 |
| 選號分析/選項面板 | Type=Number／Tail／Zodiac／Element／HalfWave／Color／BothSides | — | 選號分析 |
| Footer | — | — | 首頁、開獎結果相關頁（以使用者調整版為準，不可覆蓋） |

### 彩種卡片
- 彩種卡片只有 `Type=Default` 一個版型，不另做「更多」版型。
- 所有彩種卡下方都固定 4 個連結：开奖视频（香港六合彩為「开奖直播」）、长龙提醒、走势图表、路珠分析；左右 padding 40、平均分布，與手調的香港六合彩卡相同。
- 彩種卡片子圖層命名：「內容」（Content 插槽）、「功能連結」（下方 4 個連結）。
- `Content` 插槽依彩種類型替換；號碼球、生肖、統計格文字直接在 instance 上覆寫。
- 號碼球之間的「+」用 `plus` icon，不用文字。
- 倒數剩餘時間很短時用 `State=Urgent`（紅底）。

### 按鈕、連結、頁籤
- Tab 高 36，選中、未選中與所有狀態都等高；未選中的 1px 外框不佔版面。分頁的頁碼與箭頭固定 40×40。
- Link 文字不加「>」或「›」，箭頭由元件內建的 chevron-right 顯示。
- 分頁的上一頁／下一頁箭頭與「…」用 Tab 的 `Show Icon`／`Icon`／`Show Label`，icon 為 chevron-left／chevron-right／ellipsis。
- 聲音按鈕：`Sound=On` 顯示「关闭声音」＋ volume-2，`Sound=Off` 顯示「开启声音」＋ volume-x；沒有 Label 屬性，文字跟著 Sound 切換。
- 標籤/NEW：底色 `orange`，白字，圓角 `Radius/Base`；兩種尺寸見 common.md。
- Button/Primary `Size=Large`：accent 黃底、深色 `text` 文字（見 common.md），首頁大按鈕。
- Button/Primary `Size=Small`：primary 紫，高 40，padding、圓角、字級同 Button/Secondary；Hover 用 `primaryHover`、Pressed 用 `navy`、Focus 加 `focusRing` 外框（見 common.md「Focus 外框」）、Disabled 用 Disable 底色與 `textDisabled` 文字。
- 分頁：頁碼項目一律 40×40，綁 `Size/Button/Large`；輸入框高 40，綁 `Size/Input/Large`。
- 年份選擇：標籤「开奖年份」＋ calendar icon 16 ＋值；欄位寬 240，高度綁 `Input/Large`，圓角 `Radius/Base`，邊框 `line`。
- 多行輸入框：1392×88，padding 12，圓角 `Radius/Base`，邊框 `line`，提示文字 muted 14px。

### 下拉彩種（彩票大廳、開獎視頻）
- 下拉寬 1200，底色 `surface`，圓角 `Radius/Round`，陰影 `Shadow/Card`，padding 上下 8／左右 32。
- 下拉在 Header 下方 8（y=80）；打開時 Header 亮的項目見 common.md「開獎資料呈現」。
- 彩票大廳分四列：官方网站、六合彩、宾果彩、加拿大彩，彩種全部列出，不帶按鈕。
- 開獎視頻分三列：六合彩、宾果彩、加拿大彩，各只放一個有直播或視頻的彩種：香港六合彩、宾果彩、加拿大KENO；不放官方网站，也不放沒有按鈕的彩種。
- 列之間 1px `line` 分隔線，最後一列不畫。
- 分類標題 Headline3-Bold（16），logo 28，間距 8。
- 彩種項目一排 4 個，每個 240×36，間距 8，圓角 `Radius/Large`，文字 body2-Medium（13）。
- 項目狀態（選單_彩種）：
  - Default：底 `bg`、框 `line`。
  - Hover：底 `tint`、框 `primaryHover`、字 `primary`。
  - Pressed：底 `tint`、框 `navy`、字 `navy`。
  - Focus：`focusRing` 2px 內框。
  - Disabled：底 `Disable`、字 `textDisabled`。
- 開獎視頻按鈕：放在項目最右側；香港六合彩寫「开奖直播」，宾果彩、加拿大KENO 寫「开奖视频」；80×28，圓角 `Radius/Base`，底 `tint`、字和 icon 用 `primary`；Hover 改 `primary` 底白字，Pressed 改 `navy` 底白字。
- NEW 用 `Show New` 開啟，放在名稱右側、間距 4，用 `Size=Small`；只挑幾個彩種放，不要太多。彩票大廳目前是 宾果六合彩、宾果赛车(前)、加拿大KENO、加拿大时时彩(一)，開獎視頻只有 加拿大KENO（示意）。

### 彈窗
- 彈窗屬性：`Title`、`Content`（INSTANCE_SWAP）、`Show Header`（預設開）、`Show Footer`（預設開）、`Show Secondary`（預設關，開啟後多一顆「取消」）。
- 標題列固定高 60，下方有 1px `line` 分隔線；底部按鈕上方不畫線。
- 底部按鈕置中，每顆 160×40，間距 12，底部留白 24。
- 關閉 X 用 24px。
- 彈窗內距 24，遮罩用 `overlay`，陰影 `Shadow/Card`。
- 內容做成「彈窗內容/…」元件：統計結果、編輯常用彩種、搜索彩種。

### 常用彩種-編輯
- 首頁「编辑」開啟，用彈窗，底部「取消」「保存」。
- 已選最少 1 個、最多 6 個，一排 3 個：拖曳 icon、logo、名稱、移除 X，可拖曳排序。
- 可選 21 個，與下拉選單的彩種一致，一排 4 個，左側勾選標記，上方有分類頁籤。
- 可選項 Hover、Pressed、Disabled 時，勾選標記跟著換成同一狀態（停用時勾變灰）；Focus 時勾選標記維持 Default，因為整個項目已有外框。
- 選滿 6 個時，其他未選的可選項都改用 `State=Disabled`，不能再勾選。

### 搜索彩種
- 直接在 Header 的輸入框輸入，點擊後輸入框拉長（Header `State=Search`，輸入框寬 300，使用者手調，不可改）。
- 輸入框左側有搜尋 icon，右側有清除 icon。
- 結果放在下方彈窗：寬 640，與輸入框右側對齊，y=88；不顯示標題和底部按鈕。
- 關閉 X 放在「搜索结果（N）」同一行最右側。
- 選單列保持亮起，遮罩從選單列下方（y=72）開始，高 847，到畫面底部。
- 結果列：logo、名稱（關鍵字用 `primary`）、期數，右側倒數時間與「距下期开奖」。

### 客服視窗
- 尺寸 360×640，品牌用新 Logo 元件，名稱用「聚利」。

### 開獎結果頁
- 開獎資訊卡排版，所有彩種相同，由左到右：彩種Logo、名稱與期數說明（六合彩下方多一組排序切換）、分隔線、「第 X 期 开奖号码」與號碼、倒數、分隔線、按鈕。期數說明格式見 common.md「開獎資料呈現」。
- 開獎資訊卡高度跟著內容：時時彩、賽車 140，賓果彩 142（文字撐開），六合彩 144。
- 開獎資訊卡：期號樣式見 common.md「開獎資料呈現」；倒數用倒數方塊；右側有分隔線、聲音按鈕、開獎直播或開獎視頻按鈕（叫法見 common.md「开奖直播／开奖视频的叫法」；icon `tv-minimal-play`，右上角放標籤/NEW）。
- 倒數方塊：每格 48×56，底色 `primary`，圓角 `Radius/Large`；數字 Headline1-Bold，單位 body3-Regular，單位文案「时／分／秒」。
- 開獎記錄表格依 common.md「表格」規則畫格線，文字顏色與大小分界依 common.md「開獎資料呈現」。
- 彩種Logo 每個 variant 固定 184×184，不用填滿；時時彩頁用 SSC1、賽車頁用 Racing1。
- 開獎結果/子導覽用「子導覽頁籤」，是文字加底線的樣式，不用膠囊形的 Tab；不放「回到首页」。
- 子導覽頁籤：高 52，文字 14；未選中 body1-Medium、`muted`，選中 body1-Bold、`primary`，加 56×4 的 `primary` 底線，貼齊底部。
- 頁籤拉滿整排、等寬均分（fill），文字和底線在各自格內置中；左右 padding 16、間距 16。只有 1 個頁籤時（賓果彩）不拉滿，寬度跟著文字、靠左。
- 各彩種的頁籤，每頁把對應的設 `Selected=On`：
  - 六合彩 5 個：开奖结果、路珠分析、冷热分析、选号分析、特码分析。
  - 時時彩、賽車 4 個：开奖结果、位置走势、冷热分析、路珠分析。
  - 賓果彩 1 個：开奖结果（靠左）。
- 這些頁的 Header 選單都不亮，「首页」只在首頁亮。
- 各彩種的畫面：
  - 六合彩：開獎結果，以及號碼分布的生肖、號碼、五行、家禽野獸。
  - 時時彩：開獎記錄、今日雙面／號碼統計、今日長龍提醒，以及號碼分布的顯示號碼、顯示大小、顯示單雙。
  - 賽車：開獎記錄、今日雙面／號碼統計、今日長龍提醒，以及號碼分布的顯示號碼、顯示大小、顯示單雙。
  - 賓果彩：開獎結果、開獎結果-開獎中。

### 賓果彩_開獎結果
- 每期 20 顆號碼，分兩排、每排 10 顆，球距與排距都是 8；號碼球統一藍色，不分 1–40、41–80 兩色。
- 開獎資訊卡用 `Type=Bingo`，彩種Logo 用 `Type=Bingo`。
- 標題列用 `Type=RecordsDate`：右側與其他彩種相同，放「最新」和「选择日期」；左側只有標題，不放「号码分布」等頁籤。不放「开奖历史」。
- 表格欄位依序：时间、期数、开奖号码、总和（和值、大小、单双）、单双、前后、总和组合；不放第 21 顆球和五行欄。
- 单双、前后看 20 顆號碼哪邊多：前是 1–40、后是 41–80，各 10 顆為和。
- 顏色與大小分界見 common.md「開獎資料呈現」。
- 「賓果彩_開獎結果-開獎中」：倒數方塊與第一列資料列用 `State=Drawing`，規則見 common.md「開獎中」。
- 分頁與其他彩種相同；期數為示意資料。

### 賓果彩_開獎直播
- 排版、四色球號、號碼盤、排序開關與「加拿大KENO_開獎直播」相同，元件也用同一套，不另做。只有以下不同：
  - 彩種Logo `Type=Bingo`，名稱「宾果彩 开奖直播」，期數說明「约 5 分钟一期」。
  - Keno Bonus 換成「超级奖号」，最後開出的一顆加紫色外框，規則見 common.md「加拿大KENO、賓果彩開獎直播（特殊頁）」。
- 期數、號碼與「賓果彩_開獎結果」一致。

### 加拿大KENO 開獎直播
- 四色球號、號碼盤、排序開關、Keno Bonus 的規則見 common.md「加拿大KENO、賓果彩開獎直播（特殊頁）」。Header 亮「开奖直播」，區塊間距 16。

**加拿大KENO_開獎直播（多期卡片）：採用**
- 結構：Header → 資訊列 → 工具列 → 開獎卡片 → Footer。
- 資訊列高 112、內距 24：左側彩種Logo（64）、名稱（Headline2-Bold）、期數說明；右側日期和搜索期号，各 160×40，間距 12。
- 工具列高 72：左側頁碼（40×40）；右側排序開關、「显示数量:」和 20、50、100、200。
- 開獎卡片一排 3 張，每張寬 464（`Size/464`）、間距 24、內距 16。由上到下：期數與開獎時間（右側狀態標籤）、分隔線、號碼盤（格高 32、間距 8）、分隔線、「开奖号码」、兩排號碼球（32，球距 12、排距 8）。
- 第一張是待開獎（`State=Waiting`）：2px `primary` 外框，號碼盤的字用 `textDisabled`，球用空球；號碼盤中間放倒數浮層，寫「距开奖仅有」加倒數方塊 `Size=Large`，隱藏「时」。

**加拿大KENO_開獎直播-2（最新與歷史）：備用，未採用**
- 採用的是「加拿大KENO_開獎直播」；這一版放在「版本二」頁，以下規則只供日後改用時參考，開發不用做。
- 結構：Header → 資訊列 → 最新開獎與歷史開獎記錄左右並排（間距 16）→ Footer。
- 資訊列高 112，上下內距 24、左右 0（`Space/0`），左右對齊下方卡片外緣。由左到右：彩種資訊、分隔線、「当前开奖 ‧ 第 X 期」（Headline2-Bold，期號 `primary`，下一行開獎時間）、「距开奖仅有」與倒數（靠右）、分隔線、日期和搜索期号。分隔線 1×64。
- 最新開獎：填滿剩餘寬度，內距 24。由上到下：標題「最新开奖 ‧ 第 X 期 ‧ 开奖时间 …」（Headline3-Bold，期號 `primary`）、分隔線、號碼盤（格高 48，左右間距 12、上下間距 8）、分隔線、「本期开奖号码」與排序開關、一排 20 顆號碼球（36，球距 12，上下內距 12），左右剛好對齊號碼盤。右上角貼 Bonus角標 `Type=CornerLarge`。
- 歷史開獎記錄：寬 428（`Size/428`），高度與最新開獎相同，上內距 24、左右 16、下 0。標題只寫「历史开奖记录」，不放期數與開獎時間。
  - 每期沒有外框，用 1px `line` 分隔線隔開，與 H5 相同；最後一期不畫（`Show Divider` 關閉）。每期高 132、上下內距 16，期與期之間不留間距。
  - 期數和時間同一行（間距 12），Bonus角標 `Type=Inline` 靠右；下方兩排號碼球（28，球距 12、排距 8）。
  - 前 4 期完整顯示，第 5 期只露出期數和第一排號碼，第二排在卡片底邊以下，讓人知道下面還有更多。
- 919 高度內要看得到兩張卡片的全部內容：卡片底邊在 910，頁尾往下捲才看到；調整高度時不可超過 919，也不可讓第 5 期剛好完整或完全看不到。
- 最新開獎的 Bonus角標貼齊卡片右上角，用絕對定位，不佔版面；角標自己帶上、右邊框，線寬和顏色跟卡片外框相同（2px `primary`），外框才不會斷；卡片外框改線寬時角標要一起改。

### 今日長龍提醒
- 開獎結果裡的今日長龍頁；從選單進入的是另一頁，見「長龍提醒頁」。
- 適用六合彩、時時彩、賽車的長龍頁。
- 長龍標籤的文字用 `text`、body1-Regular，大小、單雙、龍虎不分色；只有期數的數字用 `ballRed`、body1-Bold。PC、H5 相同。
- 長龍列表一排 7 個：長龍標籤 184×36，間距 12（`Space/Default`），內距 16（`Space/Large`）。
- 長龍提醒的外框線不佔版面寬度（`strokesIncludedInLayout=false`）；否則寬度少 2px，會變成一排 6 個。

### 長龍提醒頁
- 從 Header「长龙提醒」進入。結構：Header → 左側彩種篩選、右側長龍列表（間距 16）→ Footer。
- 左側彩種篩選：寬 320，內距 24。最上方「全选」「取消」兩顆平分寬度，下方依序是热门、六合彩、宾果彩、加拿大彩。
- 分類列高 48，點擊後展開；展開時箭頭左側多一個「全选」，只選該分類。
- 展開後的彩種用「勾選框」，勾選標記在左、名稱在右，靠左對齊、不縮排（左右 padding 8），上下間距 16。
- 右側標題列高 64：左側頁籤「连续开出」「连续未开」用子導覽頁籤；右側「只显示 N 期及以上的长龙」，期數可輸入（預設 4），後接「刷新」。
- 彩種分類用 Tab：全部、六合彩、宾果彩、加拿大彩、赛车、时时彩。
- 表格欄位與寬度：彩种 240、位置 216、连续开期数 216、路珠分析 192、今日长龙提醒 192；表頭高 44、資料列高 52。切到「连续未开」時，用 `Count Title` 改期數欄的標題。
- 位置欄（例：「亚军：虎」）：位置名稱用 `text`，只有後面的大小、單雙、龍虎上色，顏色見 common.md「開獎資料呈現」。
- 位置欄的字和期數標籤都用 body1-Regular，不加粗。位置欄用「形態標籤」，換 `Color` 後字重會變回粗體，要再套一次 Regular。
- 期數標籤：10 期以上用 `Danger`（`ballRed` 底、`surface` 字），6–9 期用 `Warning`（`accent` 底、`text` 字），5 期以下用 `Default`（`tint` 底、`text` 字）。
- 期數由多到少排列；資料列用一般斑馬紋，不照草圖用粉紅底。
- 「查看」用 Link，路珠分析連到該彩種的路珠分析，今日长龙提醒連到該彩種的今日長龍頁。

### 走勢圖表頁
- 從 Header「走势图表」進入，賽車、時時彩兩種，版面相同。結構：Header → 類型切換 → 彩種與位置切換 → 走勢折線圖 → 彩種卡列表 → Footer，區塊間距 16。
- 類型切換（赛车／时时彩）用「走勢圖表/類型頁籤」`Size=Large`：只有文字，不用按鈕、底線或圖片。選中 Headline1-Bold、`primary`；未選 Headline1-Medium、`muted`。兩個中間放 1×20 的 `textDisabled` 分隔線，左右間距 16；整組靠左，離下方卡片 16。
- 彩種切換用子導覽頁籤，拉滿均分 8 個：宾果 4 個在前、加拿大 4 個在後；下方位置切換用 Tab，靠左、間距 8。
  - 時時彩：第一球到第五球、总和。
  - 賽車：冠军、亚军、第三名到第十名。
- 走勢折線圖：標題「走势分析折线图（第一球走势）」，括號內跟著位置切換。
  - 顯示 26 期，期數連續；每期寬 52、每格高 32，格線用 `line`。
  - 縱軸說明寫「号码」；時時彩 0–9、賽車 1–10，由下往上。
  - 折線 `primary`、2px；節點用「走勢圖表/節點」，`primary` 底、`surface` 字。
  - 沒有資料的期數留空，不補節點。
- 彩種卡列表一排 2 張，間距 16。卡片左側是 logo（64）和名稱，右側固定 7 個連結：开奖结果、位置走势（帶 `標籤/NEW`）、冷热分析、路珠分析、今日双面/号码统计、今日长龙提醒、号码分布。
- 這裡的連結不放箭頭（`Link` 的箭頭 icon 隱藏），只限這頁；首頁彩種卡片的連結保留箭頭。

### 表格
- 每格都要有 1px 格線，粗細看起來一致；每列最後一格不可凸出外框。
- 冷熱分析、特碼分析表格內容字級全部統一 14px（`regular/body1-Regular`）。
- 表頭、標題列用 `tableHeader`，斑馬紋用 `bg`，一般格用 `surface`（見 common.md「表格顏色」）。
- 資料列（六合彩、時時彩、賽車）都有 `Row=Odd／Even` 屬性，依 common.md 斑馬紋規則交替使用。
- 號碼統計表：單、雙欄位以欄組區分底色，值格用 `surface` 或 `bg`；成對數值多者紅、少者藍、相同綠。
- 格線元件（例：路珠/大路格、路珠/小路格）最後一欄不畫右線、最後一列不畫下線，外框交給面板。
- 面板外框一律用 INSIDE 描邊，避免被上層 clipsContent 裁掉。
- 圖例區上下左右置中。
- 統計表名次欄組交錯（common.md「表格」）適用：時時彩的總和、第一至第五球；賽車的冠亞和、第一至第五名龍虎、冠軍至第十名等各組。

### 表格欄寬
- 時時彩：時間 184、期數 120、顯示號碼 392、總和三欄各 72、龍虎 120、前三／中三／後三各 120。
- 賽車：時間 184、期數 112、顯示號碼 392、冠亞和三欄各 72、龍虎前四名各 96、第五名自動填滿。
- 賓果彩：時間 184、期數 120、開獎號碼 392、總和三欄各 72、單雙與前後各 160、總和組合自動填滿；資料列高 80。

### 號碼分布頁
- 版面：沿用開獎結果頁骨架，子導覽維持「开奖结果」On；卡片標題列（開獎記錄）的頁籤設「号码分布」On，下方放篩選面板，再接表格 6 列。適用六合彩、時時彩、賽車。
- 時時彩、賽車的顯示號碼／顯示大小／顯示單雙：只換表頭的切換選中項和號碼格，篩選面板與其他欄位不變；號碼格規則見 common.md「開獎資料呈現」。
- 家禽野獸頁的正碼欄間距改用 `Space/4`，只限該頁，元件本身不改。

### 開獎記錄/篩選面板
- 三排：选择号码、选择属性、选择条件。
- 底色 `bg`，外框 `line` ＋ `Border/1`，圓角 `Radius/Large`；padding 16（`Space/Large`），三排間距 12（`Space/Default`），按鈕間距 8（`Space/Small`）。
- 選項按鈕用 Tab，選取中為 `Selected=On`；「还原」也用 Tab 的 On 樣式。
- 號碼樣式的按鈕自動換行，數字顏色與號碼球相同（綁紅／藍／綠變數）。
- 六合彩「选择属性」只放 号码、生肖、五行、家禽野兽 四個（依 SA 補充草圖）。
- 時時彩、賽車的樣式標籤欄寬 96。

### 冷熱分析
- 冷熱標籤：只改文字顏色、沒有底色；冷 `ballBlue`、温 `accentText`、熱 `ballRed`；字級 `regular/body1-Regular` 14px，尺寸 hug。
- 形態標籤：同樣只改文字顏色、沒有底色。六合彩雙面「形态」欄每一列的文字用 `regular/body1-Regular`，不加粗，表頭維持 Medium；換 `Color` 後字重會變回粗體，要再套一次 Regular。
- 冷熱分析/表頭（原「冷熱分析/表頭_時時彩」改名，時時彩、賽車共用）：首欄 Label 依內容切換：六合彩用「号码」或「形态」，時時彩用「球次」，賽車用「名次」；六合彩欄寬依序 320、320、424、fill。
- 資料列高 44。
- 頁面：「冷熱分析-雙面」對應雙面波色，7 列；「冷熱分析-號碼」13 列。
- 結構：標題列（标题、溫馨提示、spacer、更新時間、手动刷新）→ 分類切換 → 位置切換 → 表格。

### 特碼分析（frame「六合彩-號碼分析」）
- 特碼分析/表頭 6 欄：特码、最近未出现、近20期出现次数、近50期出现次数、近100期出现次数、近200期出现次数；每欄都有排序 icon。
- 欄寬：首欄 192，其餘 5 欄各 240。
- 資料列高 44，首欄放號碼球。
- 結構：標題列（特码分析、spacer、刷新、选号分析、返回加拿大六合彩）→ 表格，15 列照草圖。「刷新」帶 `refresh-cw` icon，另外兩顆沒有 icon。

### 選號分析（7 個 frame）
- 選號分析/選項面板上排為分類切換，8 個 Tab：两面、波色、半波、五行、生肖、头数、尾数、号码；目前分類設 `Selected=On`。
- 下排為選項，換行置中、間距 8；号码頁改用號碼球_六合 01–49、間距 12。
- 半波 24 項；草圖重複的第二個「绿小」已改為「蓝小」（使用者已確認）。
- 結構：標題列（选号分析、spacer、年份選擇、返回加拿大六合彩、特码分析）→ 選項面板 → 多行輸入框 → 操作列。
- 操作列：「统计号码」用 Button/Primary `Size=Small`，「清空」用 Button/Secondary。
- 畫布高度依 common.md「畫布高度」：最小高 919、主內容 hug，不設 FILL。

### 分析頁元件
**表單標記**
- 勾選標記：16×16，`Checked=On／Off` × `State=Default／Hover／Pressed／Focus／Disabled`；勾 icon 12，union fill 用 `surface`；配色見 common.md「勾選標記」。
- 勾選框：內含勾選標記，屬性 `Label`、`Checked`。
- 單選標記：圓 16、中間點 8，`Checked=On／Off`。
- 單選框：內含單選標記，屬性 `Label`、`Checked`。

**通用區塊**
- 卡片標題列：`Type=Records／RecordsTabs／HotCold／SpecialNumber／NumberPicker／PositionTrend／RoadBead／RecordsDate`，屬性 `Title`、`Show Checkbox`。
- 溫馨提示（`Label`、`Content`）、更新時間（`Label`、`Time`）。
- 冷熱分析/分類切換（元件寬 132，頁面上 fill）、冷熱分析/位置切換、選號分析/操作列。

**彈窗**
- 規則見上方「彈窗」。
- 彈窗內容/統計結果、彈窗遮罩（用 `overlay`）。
- 統計結果/標題列、統計結果/分組摘要。

**冷熱分析**
- 冷熱分析/資料列_時時彩：`Row=Odd／Even`。
- 冷熱分析/資料列_賽車：`Row=Odd／Even` × `Count=On／Off`；`Count=On` 時熱欄的球換成號碼球_賽車/次數。
- 熱號角標：16 圓形，底色 `ballRed`，白色 12px 粗體字，描邊 `surface`，屬性 `Count`；維持 16（使用者已確認）。
- 號碼球_賽車/次數：28 號碼球，右上角放熱號角標（x18、y−6），屬性 `Ball`（INSTANCE_SWAP）。

**位置走勢**
- 走勢格：`Color=Default／Blue／Red／Green／Primary／Accent`，52×32。
- 走勢設定列：查询范围、显示设置、形状、颜色。
- 位置走勢/表頭、位置走勢/資料列（`Row=Odd／Even`）：時時彩、賽車共用；賽車號碼欄標籤改為 1–10。
- 位置走勢欄寬：期数 104、开奖号码 144，其餘每格 52。
- 位置切換_時時彩：第一球到第五球。
- 位置切換_賽車：`Type=PositionTrend`（冠军～第十名）、`RoadBead`（冠军～第十名＋冠亚和）、`DragonTiger`（冠军～第五名）。
- 號碼方塊_走勢：方形命中，圓角 `Radius/Base`。
- 數據統計/表頭、數據統計/資料列（`Row=Odd／Even`）：首欄寬 248（＝期数＋开奖号码兩欄）。
- 指標解釋：底色 `tableHeader`、描邊 `line`、圓角 `Radius/Large`、padding 12／16。

**路珠**
- 路珠：28 圓，`Color=Red／Blue／Green`，屬性 `Label`。
- 路珠標記：16，`Style=Ring／Dot／Slash` × `Color=Red／Blue`。
- 路珠/大路格：35 欄 × 6 列，每格 36；路珠/小路格：14 欄 × 6 列，每格 24。
- 路珠/圖例項：`Size=Large／Small`，屬性 `Count`；巢狀 instance 不能 resize，大小用 variant 切換。
- 路珠/玩法切換（時時彩）、路珠/玩法切換_賽車（大小、单双、龙虎）、路珠/玩法切換_六合彩（大小、单双、波色、尾数大小、总和大小、总和单双）。
- 路珠/問路：`Color=Red／Blue／Green`，屬性 `Label`；描邊 2px 用 `ballRed`／`ballBlue`／`ballGreen`，內放 Ring、Dot、Slash 三個標記。標記顏色：賽車三個都與外框相反；六合彩照草圖，見下方「走勢與路珠規則」的「路珠」。
- 路珠/查看更多：Button/Secondary「查看更多（当天）」＋ muted 說明文字。

### 走勢與路珠規則
| 欄位 | 走勢格顏色 |
|---|---|
| 大、0路 | Blue |
| 小、双、1路、降 | Red |
| 单、2路 | Green |
| 质、升 | Primary |
| 合、平 | Accent（深色字） |

**位置走勢**
- 012路每列只亮一格；例外：賽車遺漏分層草圖 3519552、3519551 兩期有兩格同時亮，照草圖放。
- 命中球照欄位號碼放，草圖寫錯以欄位為準（使用者已確認）。
- 折線：`ballBlue`、2px、round cap；每段兩端各縮 14px 避開球；放表格最上層、absolute 定位。
- 遺漏分層：從最新一期往下到該號碼上次命中為止的格子，底色用 `Disable`。
- 「方形」用號碼方塊_走勢，「圆形」用號碼球；顏色預設「彩色」。
- 賽車開獎號碼欄第一個號碼（目前位置號碼）用 `ballRed`；時時彩草圖沒有，不統一。

**路珠**
- 下三路（大眼仔、小路、曱甴路）細格資料為示意，實際資料由開發抓。
- 選球那一排照草圖放。
- 賽車、六合彩的路珠頁下方放「查看更多」，再加問路框：大小頁是大问路／小问路，單雙、總和單雙頁是单问路／双问路，波色頁是红问路／绿问路／蓝问路。賽車龍虎頁沒有問路框；時時彩的路珠頁沒有「查看更多」和問路框。
- 六合彩問路框的標記顏色（依 Ring、Dot、Slash 順序，示意資料）：大、单、红、蓝问路是藍、紅、藍；小、双、绿问路是紅、藍、紅。
- 六合彩的位置切換（正码一～正码六、特码）沿用「冷熱分析/位置切換」，放在玩法切換上方；总和大小、总和单双看的是整期總和，不放位置切換。
- 大路圖例有三項時（大／平／小、红／蓝／绿、龙／和／虎）由上往下排，不分兩欄；六合彩「平」用綠色。

### 分析頁結構（目前放在「分析-暫緩」頁）
**六合彩**
- 冷熱分析、號碼分析（特碼分析）、選號分析、統計號碼、統計號碼-彈窗，示意彩種都是加拿大六合彩（見 common.md「開獎資料呈現」）。
- 路珠分析：大小、波色、總和單雙；位置和玩法分兩排切換，總和單雙只有玩法一排。
- 統計號碼依現行版面重排；彈窗白底，遮罩用 `overlay`。

**時時彩**
- 冷熱分析：第一球到第五球 5 列，用號碼球_時時彩。
- 位置走勢：12 期，有折線。
- 路珠分析：龍虎和、總和大小、總和單雙、球大小、球單雙。

**賽車**
- 冷熱分析：冠军到第十名 10 列，用號碼球_賽車；亚军的「温」格照草圖留空。
- 冷熱分析-顯示熱號次數：勾選框打勾，熱欄顯示次數角標。
- 位置走勢：12 期，冠军位，有折線。
- 位置走勢-遺漏分層：10 期，勾選遗漏分层、形状選方形；下方有數據統計表（6 列）與指標解釋。
- 路珠分析：大小、單雙、龍虎；位置和玩法分兩排切換。

**共通**
- 子導覽不加「玩法规则」，所有彩種都一樣。

### 開獎調用
- 從 Footer「开奖调用」進入；Header 不加「开奖调用」選單，這頁的 Header 選單都不亮。
- 結構：Header → 麵包屑 → 卡片（標題與分隔線、彩種選項、調用預覽、調用代碼）→ Footer。
- 彩種選項用「單選框」，分兩排：彩种类型、选择彩种。彩种类型依序是香港六合彩、宾果彩、加拿大彩，與全站分類順序一致。选择彩种的項目與彩票大廳下拉一致，宾果彩共 10 項。
- 調用預覽沿用開獎資訊卡，隱藏聲音與開獎直播／開獎視頻按鈕；加 1px `line` 外框、圓角 `Radius/Large`、不加陰影。
- 調用代碼置中：網址用 Input（寬 520），右側「复制调用代码」用 Button/Primary `Size=Small`。

### 免責聲明
- 從 Footer「免责声明」進入，這頁的 Header 選單都不亮，與開獎調用相同。
- 結構：Header → 麵包屑 → 內文卡片 → Footer。
- 標題 Headline2-Bold 置中，下方 40×4 的 `primary` 底線。
- 內文 Headline3-Regular（16），小標題 Headline3-Bold；段落間距 16，條款間距 8。
- 聲明文字照草圖放，不改寫，站名用「聚利资讯网」。

### Footer
- 細節以使用者在 Figma 調整後的版本為準。
- 分兩行，都水平置中：第一行四個連結（开奖调用、在线客服、关于我们、免责声明，間距 20），第二行版權；兩行相隔 20，總高 124。
- 目前所在頁的連結用 `primary`（例：開獎調用、免責聲明）。
- 左右 padding 240（`Space/240`）、上下 padding 32（`Space/32`）、間距 `Space/20`。

## 待修正
- PC、H5 共同的待辦見 common.md「待確認」，這裡只寫 PC 的。
- 賽車號碼、彩種Logo 填色未綁變數。
