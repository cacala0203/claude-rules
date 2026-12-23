# Lollipop（棒棒糖開獎網）全域規則

PC、H5 都要遵守。各端另有自己的 `rules.md`，先看本檔，再看各端檔案。
整理自 Figma 檢查報告（2026-12-17，PC、H5 兩頁及 Guidelines 主元件），2026-12-23 更新。Figma 檔案：ThDq8fsE4NpVWHviD7Qxt6。

## 1. 基本原則
- 內容以 PC 為準，H5 向 PC 對齊（彩種、頁籤、連結、頁尾）。
- 語言：畫布內設計稿文案用簡體中文；圖層、元件、frame 名稱用繁體中文；元件屬性名與 variant 值用英文；溝通、註解用繁體中文。
- PC 與 H5 分開 page，frame 名稱不加 PC／H5 前綴，兩邊首頁都叫「首頁」；對應 `lollipop-pc`、`lollipop-h5`。
- 主元件本身也必須符合本檔所有規則。

## 工作流程
- 使用者一張一張貼草圖時，就一張一張出；新畫面先只生成第一個 frame，確認後再補完其餘。使用者說「大批」「全部做完」或「直接生成全部」時，才一次生成整批。
- 一個 frame 對應一張草圖，草圖放在對應 frame 正下方；頁面變高時把那一排草圖整排往下移，不可與設計稿重疊。
- 確認完成的草圖移到「草圖封存」頁，名稱和座標不變，不刪除；座標會壓到其他草圖時，移到最下方空位。
- 草圖截圖被切掉的地方，推測補上後要回報；使用者確認過的推測照做。
- 草圖資料照放，只推斷草圖沒有的欄位；不影響版型的規則不用再確認。
- 草圖與現有元件、PC 首頁對同一物件畫法不同時，以現有元件和規則為準，不用再問。
- 不改使用者手動調過的間距（例：Footer、香港六合彩連結的 padding 40）。
- 「版本二」「版本四-Bryan」「版本三-必贏版」三頁不動。
- 每次修改前後各存一次 Figma 版本。

## 2. 變數
- 只引用本檔（Theme）變數，不引用外部函式庫變數（例：外部 `Space/200`、`Space/100`、外部 Font 變數）。
- 顏色一律綁 Color／Theme 變數，不寫死色值，不使用舊 paint style（六合彩、賓果、加拿大）。

### 狀態色（Color collection，2026-12-17 新增）
| 變數 | 值 | 用途 |
|---|---|---|
| accent | #EC9D00 | 主要黃色（使用者調整，原色看不清楚） |
| accentHover | #EEA91F | accent 底按鈕 Hover（accent 混白 12%） |
| accentPressed | #D48D00 | accent 底按鈕 Pressed（accent 混黑 10%） |
| primaryHover | #6A3592 | primary 底元件 Hover（例：選中頁籤） |
| focusRing | 連到 `primary`（#7B3FA8） | 所有可互動元件的 Focus 外框，樣式見第 7 節「Focus 外框」 |
| textDisabled | #A39BB0 | Disabled 文字 |
| overlay | #000000，透明度 40% | 彈窗遮罩專用 |
| orange | #EA580C | `標籤/NEW` 底色專用（白字對比 3.56） |
| accentText | #A16207 | 黃色系文字專用（例：冷熱分析「温」）；對比白底 4.92、bg 4.55、tableHeader 4.38 |

- 互動狀態一律用狀態色變數，不用透明度或寫死色值做 Hover／Pressed。
- accent 系列底色上的文字一律用深色 `text`（#241733），不放白字（對比：accent 7.54、hover 8.3、pressed 6.11）。套用：Button/Primary `Size=Large` 各狀態、首頁「查看走势」、走勢格 `Color=Accent`。
- 不自行新增變數；只有使用者要求時才新增，放本檔 Color／Theme collection、設定 scopes、命名沿用現有風格，不引用外部庫。

### 表格顏色
| 變數 | 值 | 用途 |
|---|---|---|
| tableHeader | #F4F0F9 | 表頭與標題列：開獎記錄三種表頭、統計表與長龍提醒的標題列、統計表的表頭格 |
| bg | #F7F5FA | 斑馬紋：資料列 `Row=Even`、統計表偶數組數值格 |
| surface | #FFFFFF | 一般格：資料列 `Row=Odd`、統計表奇數組數值格 |

- `tableHeader` 由原 `zebraGroup` 改名；`zebra` 變數已刪除，不再使用；`tint` 不再用在表頭。

## 3. 尺寸、間距、圓角
- 間距、padding、gap、圓角、可以設定的高度（固定高、最小高）一律用 4 的倍數；不可用 2、6 等非 4 倍數值。
- 不必湊 4 的倍數：fill 出來的尺寸、由文字撐開的 hug 尺寸、1px 線、Logo 與圖片素材。不要為了湊整數把 fill 改成固定值。
- 有外框的元件把外框設為不佔版面（`strokesIncludedInLayout=false`），避免高度多出 1 或 2px；同一元件的所有狀態要等高。
- 間距一律綁 `Space/*`，圓角一律綁 `Radius/*`，不寫死數值。
- 節點座標不使用小數。

| 間距變數 | 值 |
|---|---|
| Space/4 | 4 |
| Space/Small | 8 |
| Space/Default | 12 |
| Space/Large | 16 |
| Space/20、24、32、40 | 20、24、32、40 |

| 圓角變數 | 值 | 用途 |
|---|---|---|
| Radius/Base | 4 | 小元件 |
| Radius/Large | 8 | 卡內格子 |
| Radius/Round | 20 | 卡片、按鈕 |
| Radius/Circle | — | 膠囊、圓形 |

### 畫布高度
- PC 畫布最小高 920：page frame 設 `minHeight=920`、高度 hug。
- 主內容設 hug，`minHeight = 920 − Header − Footer − 間距`；PC 為 724，H5 為 636。
- 不把主內容設成 FILL（會裁掉內容），也不用 spacer frame（會產生小數高度）。
- PC 首頁高度跟著內容（hug）。
- 彈窗、下拉、搜索的示意畫面，背景用現在首頁的圖層副本（圖層名「背景_首頁」），不用截圖；首頁排版改動時，這些背景要一起換。
- H5 最小高 844，見 `lollipop-h5/rules.md`。

## 4. 文字
- 文字一律套 text style（family、weight、size、line-height 由樣式決定），不另外綁 Font 變數。
- 最小字級 12px；KENO 號碼也用 12px（body3-Medium）。
- 例外：`標籤/NEW` 的 `Size=Small` 用 10px，只限 PC 下拉選單（見第 7 節）。
- 卡片主標題用 Headline2（18）；卡片內子標題全站統一 Headline3-Bold（16），例：選號分析、統計結果的標題。
- 文字與背景對比至少 4.5:1（WCAG AA）；12px 字不使用低對比色。
- 20px 以上文字樣式暫不套用（Hero 32／48 待補 Display 樣式）。

| 樣式 | 字級 | 字重 |
|---|---|---|
| body3 | 12 | Regular／Medium／Bold |
| body2 | 13 | Regular／Medium／Bold |
| body1 | 14 | Regular／Medium／Bold |
| Headline3 | 16 | Regular／Medium／Bold |
| Headline2 | 18 | Regular／Medium／Bold |
| Headline1 | 20 | Regular／Medium／Bold |

## 5. 陰影
- 陰影一律套 effect style `Shadow/Card`，不寫死；卡片、下拉、彈窗共用同一個。
- 項目的 Hover／Pressed 用底色和邊框表現，不另加陰影。

## 6. 版面與圖層
- 有排列關係的容器一律用 auto layout；疊圖（Hero 主視覺）可例外，但要命名標註。
- 改號碼球等 instance 的大小直接改寬高，不用縮放工具，否則字級會變成小數。
- 圖層禁止預設名稱（Frame／Rectangle／Vector／Ellipse／icon），icon 以「icon/用途」命名。

### Icon
- 一律使用 Guidelines 的 Icons 系列（lucide），不自行手繪或另做 icon 元件（舊 Icon/喇叭、Icon/電視已刪除）。
- 尺寸只用 12、16、24，常用 12、16。
- 描邊（stroke）一律 1.5 寬。
- 改尺寸只能直接改寬高，不能用縮放工具（K）或縮放比例，否則描邊會跟著變粗或變細。
- 描邊若被改過，改回 1.5，或重新放一個 instance。
- lucide icon 帶 BOOLEAN_OPERATION union 時，畫面顯示的是 union 的 fill；換色要改 union 的 fill，不能只改 stroke。
- 顏色綁變數，與同一格的文字同色；Disabled 用 `textDisabled`。
- 文字裡不放符號箭頭或符號（`>`、`<`、`…`、`+`），改用 icon：`chevron-right`、`chevron-left`、`ellipsis`、`plus`。
- 溫馨提示 icon 用 `lightbulb`，顏色 `primary`。
- 表頭排序 icon 用 `chevrons-up-down`，尺寸 12。

### 表格
- 格線每格只畫右線與下線，顏色 `line`、粗細 `Border/1`；列本身不加邊框。
- 最外框 1px，不佔版面寬度（`strokesIncludedInLayout=false`）；路珠面板、數據統計同樣處理。
- 每列最後一格設為自動填滿，避免凸出。
- 最後一列不畫下線。
- 斑馬紋：資料列用 `Row` 屬性，第 1、3、5…列用 `Row=Odd`（`surface`），第 2、4、6…列用 `Row=Even`（`bg`）。
- 統計表的名次欄組要交錯：奇數組數值格用 `surface`，偶數組數值格用 `bg`。
- 所有表頭、標題列一律用 `tableHeader`。

## 7. 元件
- 重複出現 2 次以上的區塊做成元件，不手刻 frame；PC、H5 能共用就共用同一主元件，版面差太多才另做 `H5/…` 元件；內容卡片外框、表格外框維持 frame。
- 勾選、單選標記做成固定尺寸的獨立元件，不用 frame 拼。
- 主元件統一放 Guidelines page，分「全域元件」「PC 元件」「H5 元件」三區，區內依類型分 frame（例：「按鈕元件」「卡片元件」）；兩邊共用的放全域，只有一邊用的放那一區。
- variant 組外層要能完整包住所有 variant，不可裁到內容；有 auto layout 的組兩軸都設 hug。
- 可互動元件必須有完整狀態：`State=Default／Hover／Pressed／Focus／Disabled`；可切換的元件另加 `Selected=On／Off`（例：頁籤）。
- 元件屬性名稱一律用英文：狀態用 `State`，文字用 `Label`，其他依用途命名（例：`Selected`、`Size`、`Type`、`Content`、`Color`、`Number`、`Unit`、`Sound`、`Layout`）；variant 值也用英文（例：`True／False`、`Default／Urgent`），不留 `Property 1` 或中文值。文案用簡體；圖層與元件名稱用繁體。
- 文字內容用 TEXT 屬性 `Label`，不靠拆元件改字；可替換區塊用 INSTANCE_SWAP 插槽；巢狀元件（連結、倒數膠囊）設為 exposed instance。
- 頁面上的按鈕、連結、頁籤、卡片一律用 instance，不手刻。
- 顏色固定的標籤一律做成 variant，不用 override 直接換色。
- `標籤/NEW` 放在按鈕上時固定在右上角，往右凸 4、往上凸 8，PC、H5 共用。
- 元件內的 icon 用 `Show Icon`（開關）＋ `Icon`（INSTANCE_SWAP）控制；只有 icon 的狀態用 `Show Label` 關掉文字。

### Focus 外框
- 顏色一律用 `focusRing`（主色紫），線寬 2px；Input 例外，用 `primary` 1px 內框。
- 按鈕、頁籤、聲音按鈕、Header 選單、編輯彩種項目：外框四邊往外 4，和元件之間留 2px 空隙；元件原本的 1px 外框保留。
- Link：外框左右往外 8、上下往外 4，圓角 `Radius/Large`（8），不可緊貼文字。
- 下拉選單項目、開獎視頻按鈕、子導覽頁籤、搜索結果項：用 2px 內框，不往外擴。
- 外框不佔版面：往外擴的用絕對定位圖層「焦點外框」，隨元件縮放；內框設 `strokesIncludedInLayout=false`。切換到 Focus 時，元件大小和內容位置都不變。

### variant 英文值對照
| 中文 | 英文值 |
|---|---|
| 六合彩／時時彩／賽車／賓果彩 | MarkSix／SSC／Racing／Bingo |
| 生肖／號碼／五行／家禽野獸 | Zodiac／Number／Element／Animal |
| 尾數／半波／波色／兩面 | Tail／HalfWave／Color／BothSides |
| 冷／溫／熱 | Cold／Warm／Hot |
| 開獎記錄／開獎記錄-多頁籤／開獎記錄-只有日期 | Records／RecordsTabs／RecordsDate |
| 冷熱分析／特碼分析／選號分析 | HotCold／SpecialNumber／NumberPicker |
| 位置走勢／路珠／龍虎 | PositionTrend／RoadBead／DragonTiger |
| 彩票大廳／開獎視頻（下拉彩種） | Lobby／Video |
| 倒數中／開獎中 | Countdown／Drawing |

- 彩種Logo 的 `Type`：MarkSix、Bingo、BingoMarkSix、BingoRacing、CanadaKeno、CanadaMarkSix、Official、SSC1、SSC2、Racing1、Racing2、TRX。

### 標籤/NEW
| Size | 尺寸 | 字級 | 用在 |
|---|---|---|---|
| Default | 36×20 | 12 | 開獎資訊卡「开奖直播／开奖视频」按鈕，不可改小 |
| Small | 28×16（文字置中，左右 padding 0） | 10 | 只用在 PC 彩票大廳、開獎視頻下拉 |

## 8. 彩種卡
- PC 用「彩種卡片」、H5 用「H5/彩種卡片」，內容和連結要一致。
- 彩種卡片只有一個版型（`Type=Default`）加 `Content` 插槽；不另做「更多」版型（SA 已確認不需要）。
- 所有彩種的卡片都固定放 4 個連結，順序相同：开奖视频、长龙提醒、走势图表、路珠分析；只有香港六合彩的第 1 個連結叫「开奖直播」；不放各彩種自己的連結（例：特码走势、号码走势、冠亚和），也不隱藏任何一個。
- 4 個連結平均分布：PC 左右 padding 40（依設計師手調的香港六合彩卡，所有彩種相同，不列為待修正），H5 左右 padding 0。
- 倒數膠囊格式（數字兩位數、與單位相連不留空格）：
  - 香港六合彩（一天一期）：「x时x分x秒」，例：09时52分40秒；不顯示「天」。
  - 短期彩種：「x分x秒」，例：02分42秒、01分55秒、00分10秒。
- 倒數膠囊寬度跟著文字（Hug），左右 padding 8 綁 `Space/Small`、上下 padding 4 綁 `Space/4`。
- 六合彩卡片的號碼球下方只顯示生肖，不顯示五行，與開獎資訊卡一致；生肖對齊球的正中間。球距 PC 12、H5 8。

### 开奖直播／开奖视频的叫法
- 看彩種，不看類型：只有「香港六合彩」叫「开奖直播」；其他彩種都叫「开奖视频」，加拿大六合彩、宾果六合彩也是。
- 首頁卡片連結、開獎視頻下拉、開獎資訊卡按鈕都用同一標準。
- `Type=MarkSix` 的開獎資訊卡預設示意香港六合彩，所以是「开奖直播」；換成其他六合彩時要改成「开奖视频」。
- Header 和 H5 底部導航的選單名稱固定是「开奖直播」。

### Hero 輪播
- PC 用「Hero 下一期開獎」（1440×400）、H5 用「H5/Hero 下一期開獎」（358×188），都用 `Slide=1／2／3` 切換，不手刻。
- 三則順序：香港六合彩、宾果赛车(前)、加拿大时时彩(一)。
- 三則先共用同一張主圖；PC、H5 必須用同一個圖檔，不另外調色。H5 等比縮小後靠右放，右側可以裁切，不可壓到期號文字。
- 期號是下一期，比首頁同彩種卡片的期號多 1；倒數與卡片一致。
- 「Hero 倒數」：香港六合彩顯示「时／分／秒」，短期彩種關掉 `Show Hour`，只留「分／秒」；`Show Day` 預設關，目前不用。
- 輪播指示用元件「輪播指示」（`Active=1／2／3`）：圓點 8、間距 8，目前這則是 24×8 的長條；目前這則用 `surface`、其他用 `textDisabled`；水平置中，離底部 PC 24、H5 12。

### 開獎中（倒數結束後）
- 倒數歸零到新號碼出來前，卡片、Hero、開獎結果頁都切換成「开奖中」。
- 卡片：倒數膠囊用 `State=Drawing`，沒有底色（有底色會像按鈕），前面放 `loader-circle` icon（12），文字和 icon 都用灰色 `muted`，左右 padding 0、靠右對齊。
- 卡片的號碼與期數先保留上一期，新號碼出來再換。
- Hero：「Hero 倒數」元件用 `State=Drawing`，整塊白底顯示「开奖中」和小字「开奖号码即将公布」，大小與倒數相同，下方按鈕不移位；上方文字由「下一期开奖」改為「本期开奖」。
- 開獎資訊卡：倒數方塊用 `State=Drawing`，沒有底色，`loader-circle` icon（16）和「开奖中」都用灰色 `muted`，高度與倒數相同；上方文字由「距 X 期开奖仅有」改為「第 X 期」，號碼先保留上一期。
- 開獎記錄列表：第一筆換成新一期（`State=Drawing`），號碼位置放灰色「开奖中」；PC 表格其餘欄位顯示「-」。
- 除了 Hero 用紫字，「开奖中」一律灰色、沒有底色。
- 示意畫面：PC、H5 各有「首頁-開獎中」（首頁那一排的右側）和「賓果彩_開獎結果-開獎中」（原頁右側）；其他彩種比照賓果彩。

## 9. 開獎資料呈現
- 文字顏色：大／單用紅、小／雙用藍；龍紅、虎藍、和綠；豹子與順子紅、對子綠；統計表每組兩個次數，多者紅（`ballRed`）、少者藍（`ballBlue`），相同則兩個都綠（`ballGreen`）（皆綁顏色變數）。
- 大小分界：時時彩總和 ≥23 為大；賽車冠亞和 ≥11 為大；賓果彩總和 ≥811 為大（由草圖數據推測）。
- 賓果彩：单多紅、双多藍、单双和綠；后多紅、前多藍、前后和綠；总和组合用一般文字色 `text`。
- 倒數方塊：香港六合彩顯示「時:分:秒」三格，不顯示「天」（`Show Day` 預設關）；短期彩種（時時彩、賽車、賓果彩）隱藏「時」，只顯示「分:秒」。
- 倒數方塊：PC 用 `Size=Large`（每格 48×56），H5 用 `Size=Small`（每格 40×44，格與「:」間距 8）。
- 開獎資訊卡的期數說明，PC、H5 所有彩種統一格式：「约 3.5 分钟一期 ‧ 已开 72 / 402 期」（每期間隔 ‧ 已開期數 / 當日總期數）；分隔用「‧」，數字與「/」前後留半形空格。不寫「还剩」「剩余」，也不放期數。
- 六合彩開獎結果用香港六合彩示意，一天一期：期數說明「约 1 天一期 ‧ 已开 131 / 365 期」（已開期數／全年總期數），開獎記錄每天一筆、日期連續；首頁香港六合彩卡片的期數和號碼與這頁最新一期一致。
- 開獎資訊卡的號碼上方都放「第 X 期 开奖号码」。
- 開獎資訊卡裡的期號一律用 `primary`、body1-Bold：「第 X 期 开奖号码」「距 X 期开奖仅有」和開獎中的「第 X 期」都相同，其餘文字用 `text`；PC、H5 所有彩種和開獎調用的預覽都一致。首頁卡片、開獎記錄列表的期數不套用。
- 號碼分布的「显示大小／显示单双」：號碼格改用「號碼球_大小單雙」，大、单用 `ballRed`，小、双用 `ballBlue`；時時彩用圓形、5 以上為大，賽車用方形、6 以上為大。
- Header（H5 為底部導航）的「首页」只在首頁亮，其他頁都不亮。疊在首頁上的畫面：彩票大廳下拉打開時改亮「彩票大厅」，開獎視頻下拉打開時改亮「开奖直播」；常用彩種-編輯、搜索彩種維持亮「首页」。
- 「落波顺序／球大小」切換只有六合彩有，位置：PC 放在期數說明下方，在名稱與期數說明這一欄置中；H5 放在開獎號碼（含生肖）下方，在卡片置中。與上方間距都是 12。
- 開獎資訊卡的按鈕只有聲音、開獎直播（或開獎視頻）兩顆，全站都不放「铃声设置」。
- 設計稿裡的五行、家禽野獸等對照為示意資料，實際由開發帶入。

## 頁面整理
- md 不記錄頁數、張數，以 Figma 現況為準；新增或移動畫面時，不用為了數量改 md。
- 「草圖封存」頁：放已完成的草圖，移入方式見上方規則。
- 「分析-暫緩」頁：六合彩、時時彩、賽車的分析設計稿從 PC 頁移入，座標不變、可見性關閉，先不給開發看。
  - 還原：打開這些圖層，整批移回 PC 頁。
  - 限制：同檔案內的頁面無法真正對檢視者隱藏；分析頁用到的元件仍在元件區。

## 待確認
- Theme 缺 Radius 12、16（目前實際最常用），補上前不得寫死。
- Theme 缺大型間距（例：PC Header、Footer 左右 padding 240 無對應變數）。
- Theme 缺 Display 級文字樣式（20px 以上）與 12 以下字級。
- 「00分10秒」紅底白字倒數對比 3.91:1，未達 4.5:1，需調整配色。
- 文字樣式目前綁外部 Font 變數，需測試後再換成本檔設定。
- 按鈕是否新增白底描邊（Outline）樣式，待決定。
- 紅、藍、綠文字在白底的對比約 3~4:1，未達 4.5:1；因三色與號碼球共用，暫不調整。
