# Lollipop PC 規則

先遵守 `../common.md`。以下只寫 PC 的部分。

## 版面
- 畫面寬 1920。
- PC 是內容基準，H5 向 PC 對齊。
- Hero 主視覺為疊圖，可不用 auto layout，但要命名標註。

## 元件
- 常用彩種、Header、Footer、按鈕、頁籤、連結、彩種卡片使用元件實例，不手刻。
- 同名並列的「卡片行」×3、「常用彩種」×6 要依內容命名區分。

## 元件清單（Guidelines page）
| 元件 | Variant | 屬性 | 用在 |
|---|---|---|---|
| Button/Primary | State ×5 | Label | Hero「查看走势」 |
| Button/Secondary | State ×5 | Label、Show Icon、Icon（預設 volume-2） | Header「在线客服」 |
| Button_Menu | Default／Hover／Active／Pressed／Focus／Disabled | Label | Header 導覽 |
| 選單_按鈕_開獎視頻 | — | — | Header 開獎視頻，前方用 play icon（12） |
| 聲音按鈕 | Sound=On／Off × State（Default／Hover／Pressed／Focus／Disabled） | 無 Label | 開獎資訊卡 |
| Tab | Selected=On／Off × State ×5 | Label、Show Icon、Icon（預設 chevron-left）、Show Label | 分類頁籤；分頁箭頭與「…」 |
| Link | Size=Small／Medium × State ×5 | Label | 「更多」、「编辑」、卡片功能連結；內建 chevron-right（Small 12、Medium 16） |
| 彩種卡片 | Type=Default | Content（INSTANCE_SWAP） | 開獎卡片，4 個連結位 |
| 倒數膠囊 | State=Default／Urgent | Label | 卡片倒數；長期彩種「x天x时x分x秒」、短期彩種「x分x秒」；寬度跟著文字，padding 左右 8／上下 4 綁 Space 變數 |
| 倒數方塊 | — | 三格可個別修改 | 開獎資訊卡倒數；六合彩「時:分:秒」，短期彩種隱藏「時」 |
| 倒數方塊/單格 | — | Label（數字）、Unit（單位） | 倒數方塊的單格 |
| 標籤/NEW | — | Label | 開獎直播按鈕右上角 |
| 卡片內容/六合彩・賽車・KENO・時時彩 | — | — | 彩種卡片的內容插槽 |
| Input | Size × State（Default／Focus／Disabled／Error…） | Label | 輸入框 |
| 號碼球_六合 | — | Color、Number | 六合彩號碼球 |
| 號碼球_賽車 | — | Number | 賽車號碼 |
| 號碼球_時時彩 | — | Number | 時時彩號碼（藍底） |
| 下一期開獎 | — | — | Hero 下一期開獎區塊 |
| 彩種Logo | — | Type（含 時時彩-1／-2、賽車-1／-2、TRX） | 彩種圖示；每個 variant 固定 184×184 |
| 開獎結果/開獎資訊卡 | Type=六合彩／時時彩／賽車 | — | 開獎結果頁上方 |
| 開獎結果/子導覽 | — | — | 開獎結果頁 |
| 開獎結果/分頁 | — | — | 表格下方 |
| 開獎結果/號碼生肖 | Layout=Vertical／Horizontal | — | 號碼與生肖組合 |
| 開獎記錄/表頭、開獎記錄/資料列 | 資料列：Row=Odd／Even | — | 六合彩表格 |
| 開獎記錄/表頭_時時彩、開獎記錄/資料列_時時彩 | 資料列：Row=Odd／Even | — | 時時彩表格 |
| 開獎記錄/表頭_賽車、開獎記錄/資料列_賽車 | 資料列：Row=Odd／Even | — | 賽車表格 |
| 開獎記錄/篩選面板 | Type=生肖／號碼／五行／家禽野獸／時時彩／賽車 | — | 號碼分布頁 |
| 開獎記錄/號碼統計_時時彩、開獎記錄/號碼統計_賽車 | — | — | 今日雙面／號碼統計頁 |
| 長龍標籤 | — | Label、Count | 長龍提醒；固定 184×36 |
| 開獎記錄/長龍提醒、長龍提醒_賽車 | — | — | 今日長龍提醒頁 |
| Footer | — | — | PC首頁、開獎結果頁 |

### 彩種卡片
- 彩種卡片只有 `Type=Default` 一個版型，4 個連結位，用不到的連結隱藏，不另做「更多」版型。
- 香港六合彩卡下方 4 個連結左右 padding 40、平均分布，為手調結果，維持現狀。
- 彩種卡片子圖層命名：「內容」（Content 插槽）、「功能連結」（下方 4 個連結）。
- `Content` 插槽依彩種類型替換；號碼球、生肖、統計格文字直接在 instance 上覆寫。
- 號碼球之間的「+」用 `plus` icon，不用文字。
- 倒數剩餘時間很短時用 `State=Urgent`（紅底）。

### 按鈕、連結、頁籤
- Link 文字不加「>」或「›」，箭頭由元件內建的 chevron-right 顯示。
- 分頁的上一頁／下一頁箭頭與「…」用 Tab 的 `Show Icon`／`Icon`／`Show Label`，icon 為 chevron-left／chevron-right／ellipsis。
- 聲音按鈕：`Sound=On` 顯示「关闭声音」＋ volume-2，`Sound=Off` 顯示「开启声音」＋ volume-x；沒有 Label 屬性，文字跟著 Sound 切換。
- 標籤/NEW：底色 `accent`，文字 body3-Bold，左右 padding 4，圓角 `Radius/Base`（橘紅語意色待確認）。

### 開獎結果頁
- 開獎資訊卡：期數數字 body1-Bold、顏色 `primary`；倒數用倒數方塊；右側有分隔線、聲音按鈕、開獎直播按鈕（icon `tv-minimal-play`，右上角放標籤/NEW）。
- 倒數方塊：每格 48×56，底色 `primary`，圓角 `Radius/Large`；數字 Headline1-Bold，單位 body3-Regular，單位文案「时／分／秒」。
- 開獎記錄表格依 common.md「表格」規則畫格線，文字顏色與大小分界依 common.md「開獎資料呈現」。
- 彩種Logo 每個 variant 固定 184×184，不用填滿；時時彩頁、賽車頁目前用 -1。
- 已完成 13 頁：
  - 六合彩 5 頁：開獎結果，以及號碼分布的生肖、號碼、五行、家禽野獸。
  - 時時彩 4 頁：開獎記錄、今日雙面／號碼統計、今日長龍提醒、號碼分布。
  - 賽車 4 頁：開獎記錄、今日雙面／號碼統計、今日長龍提醒、號碼分布。

### 長龍提醒
- 適用六合彩、時時彩、賽車的長龍頁。
- 長龍列表一排 7 個：長龍標籤 184×36，間距 12（`Space/Default`），內距 16（`Space/Large`）。
- 長龍提醒的外框線不佔版面寬度；否則寬度少 2px，會變成一排 6 個。

### 表格欄寬
- 表頭、標題列用 `tableHeader`，斑馬紋用 `bg`，一般格用 `surface`（見 common.md「表格顏色」）。
- 資料列（六合彩、時時彩、賽車）都有 `Row=Odd／Even` 屬性，依 common.md 斑馬紋規則交替使用。
- 統計表名次欄組交錯（common.md「表格」）適用：時時彩的總和、第一至第五球；賽車的冠亞和、第一至第五名龍虎、冠軍至第十名等各組。
- 時時彩：時間 184、期數 120、顯示號碼 392、總和三欄各 72、龍虎 120、前三／中三／後三各 120。
- 賽車：時間 184、期數 112、顯示號碼 392、冠亞和三欄各 72、龍虎前四名各 96、第五名自動填滿。

### 號碼分布頁
- 版面：沿用開獎結果頁骨架，子導覽「号码分布」頁籤為 On，下方放篩選面板，再接表格 6 列。
- 家禽野獸頁的正碼欄間距改用 `Space/4`，只限該頁，元件本身不改。

### 開獎記錄/篩選面板
- 三排：选择号码、选择属性、选择条件。
- 底色 `bg`，外框 `line` ＋ `Border/1`，圓角 `Radius/Large`；padding 16（`Space/Large`），三排間距 12（`Space/Default`），按鈕間距 8（`Space/Small`）。
- 選項按鈕用 Tab，選取中為 `Selected=On`；「还原」也用 Tab 的 On 樣式。
- 號碼樣式的按鈕自動換行，數字顏色與號碼球相同（綁紅／藍／綠變數）。
- 六合彩「选择属性」只放 号码、生肖、五行、家禽野兽 四個（依 SA 補充草圖）。
- 時時彩、賽車的樣式標籤欄寬 96。

### Footer
- 細節以使用者在 Figma 調整後的版本為準。
- 三段：左側連結（帮助中心、开奖调用、在线客服、官网链接）、中間版權、右側連結（关于我们、免责声明）。
- 左右 padding 240、上下 padding 32、間距 `Space/20`；240 目前無對應變數，為例外（見待修正）。

## 文字
- Hero 48px 標題、32px 倒數數字暫不套 text style（待補 Display 樣式）。

## 待修正（2026-12-17 更新）
- 文字樣式綁外部 Font 變數，需測試後再換。
- 彩種Logo 的 `Type` 屬性值仍是中文，改為英文。
- 賽車號碼、彩種Logo 填色未綁變數。
- Header、Footer 左右 padding 240 無對應 Space 變數。
- Hero 48px／32px 暫不套 text style（待補 Display 樣式）。
- 「00分10秒」紅底白字對比 3.91:1，未達 4.5:1。
- 時時彩、賽車頁的 frame 名稱仍沿用六合彩，需改名。
