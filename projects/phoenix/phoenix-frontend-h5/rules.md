# 前台 H5 規則

先遵守 `../common.md`，每次完成前都要檢查一遍：所有數值綁變數，且尺寸是 4 的倍數。以下只寫 H5 不同的地方。

| 組件 | 高 | 圓角 | 文字 |
|---|---|---|---|
| Button | 40（點擊範圍建議 44） | Radius/Circle | 14px |
| Input | 40（Size/Input/Large）、左右內距 12 | Radius/Circle | regular/body1-Regular |

- 按鈕內圖示 20，按鈕文字不用粗體（`regular/body1-Regular`）。

## 版面
- 頁寬維持 390（不是 4 的倍數），內部配置（內距、間距、元件尺寸）一律取 4 的倍數。
- 固定的寬、高綁 `Size/H5/…`（圖示、號碼球綁 `Size/Icon/…`），線寬綁 `Border/…`，沒有內距或圓角也要綁 `Space/0`、`Radius/None`。
- 寬度除不盡時，讓其中一欄或並排的項目平均填滿（FILL），其他欄用 4 的倍數，不填小數或零頭。
- 只有上線或下線的區塊，1px 線不佔高度（`strokesIncludedInLayout` 關閉），高度維持 4 的倍數。
- 橫向並排的卡片（如號碼卡 `H5BallCard`）用平均分配寬度（FILL），不固定寬度。
- 一排 `H5OptionChip`、`H5AmountChip` 這類選項的間距一律 `Space/4`（左右、換行上下都是），圖層統一命名 `Chips`，不用 `Toolbar`。主頁彩種分類每排 4 個，平均填滿（FILL）。
- 選單鈕（`H5Header`、`H5HomeHeader`）和主選單圖示的外圈線寬 1.5px，綁 `Border/1-5`。
- 畫面、彈窗一律不畫捲軸，內容超出時直接裁切。
- 覆蓋層、下拉、側選單沿用 common.md 的 `Overlay/Mask`。
- 彈窗、側選單的遮罩要蓋滿整個畫面（390×844），連頂部 `H5Header` 和底部導航列 `H5BottomNav` 一起遮住；圖層順序為導航列 → 遮罩 → 彈窗。
- 下拉選單的遮罩從觸發列下方開始，往下一樣要蓋到底部導航列。

## 導航列（H5BottomNav）
- 「游戏」只在下注頁系列亮起（含主選單、換彩種、快選彈窗打開時）；开奖结果頁亮「开奖」；未结明细頁亮「未结」；快選配置頁亮「快选」；其他頁都不亮。
- `H5NavTab` Active：底 `Fill/Blank`，文字與圖示 `Primary/color`，字粗體，下緣一條 2px `Primary/color` 線，線寬跟頁籤一樣寬（填滿）。預設狀態的圖示用 `Icon/Regular`。
- Active 狀態下換圖示後，要重新確認圖示顏色是 `Primary/color`。

## 下注頁
- `H5LastResult`、`H5CurrentPeriod`：左右內距 8、項目間距 8。
- `H5CurrentPeriod`：期號依內容寬（HUG），封盘、开奖、刷新三塊平均分配寬度（FILL），刷新靠右。
- 賽車、飛艇的上期開獎用 `H5LastResult` 類型＝賽車（`Ball_Car` 10 顆，球間距 2）；兩面盤選項一排兩個。
- 選項分組之間用 1px 底線分隔，最後一組不加；收合時只留 40 高的標題列和底線，圖示改朝下。
- 選中（`H5BallCard`、`H5OddsCard`、`H5NumberCard`、`H5WaveCard`、`H5FishCard` 的 選取＝選中）：底 `Primary/color-8`、框線 `Primary/color` 1px，文字、球、圖案的顏色和未選一樣。
- 連碼拖胆：「胆」用 `H5BallCard` 選取＝拖胆（底和框線 `Primary/color`、賠率 `Text/white`），「拖」用一般的選中。深紅實心只給「胆」用；H5 不用 PC 的 `Table/Banker`、`Table/Selected`。
- 封盤：`H5OddsCard`、`H5BallCard` 選取＝封盤，`H5CollapseTitle` 狀態＝封盤；賠率顯示「封盘」，文字 `Text/Disabled`（和前台 PC 一致）；`H5BallCard` 的號碼球用原色、透明度 40%（綁 `Opacity/40`），換球號或彩種後要確認透明度還在。上期開獎列的球不變。
- `H5BallCard` 的賠率（含「封盘」）用 `regular/light14-Regular`（14／14），只有 `H5BallCard` 用；`H5OddsCard` 等其他組件維持 `regular/body1-Regular`。
- 封盤時本期列的倒數改為「已封盘」，用 `Text/Red`。
- 六合彩的上期開獎是 6 顆＋1 顆特碼，共 7 顆。
- 半波用 `H5WaveCard`：球 6 顆一行、間距 2；封盤時賠率保留，下面多一行「封盘」。
- 生肖、尾數用 `H5NumberCard`：名稱＋賠率在上，號碼在下，一排兩個。
- 連碼的左側選單：展開中的玩法用 `H5PlayMenuItem` 選中＝展開，子選項用 `H5PlaySubItem`。
- 連碼的「生肖对碰」：生肖用 `H5OddsCard`（關閉「顯示賠率」，高 40），一排 3 個、間距 8。
- 連碼的「随意对碰」：號碼用 `Input`，40×40 正方形、`Radius/Base`、文字置中；一排 5 格，左右間距 16、上下間距 20。
- 兩組中間的「生肖对碰」「随意对碰」只是說明，用一般字、`Text/Secondary`、置中，不用 `H5SectionBar`。
- 魚蝦蟹用 `H5FishCard`：圖案用 `魚蝦蟹` 組件，外框 72×48；右下角的號碼 1～6 做在組件裡（12px 粗體、和圖案同色：`Ball/Red-Mid`、`Ball/Green-Mid`、`Ball/Blue-Mid`）；選取時圖案和號碼維持原色。
- 不用顯示賠率的號碼卡（如快樂彩連碼）：`H5BallCard` 關閉「顯示賠率」，高 40。
- 快選的選項（快選配置、遊戲主頁的快選彈窗）用 `Button` 次要、尺寸＝H5（40 高），一排兩個平均填滿（FILL）、間距 8，選中用狀態＝Active；不用 `H5OptionChip`。

## 文字顏色
- 期號（`H5LastResult`、`H5CurrentPeriod`）用 `Success/color` 粗體（`bold/body1-Bold`），「期」字也用粗體。
- 文字連結依 common.md 用 `Text/Link`：兩周報表的日期、游戏规则的官方網站網址、测速「详情」、表格內「删除」。

## 表格
- 列高一律 Large 40（`Size/Table/Large`），表頭、資料列、項目標籤列都一樣；一格放多行內容的列（如 `H5SettledRow` 資料列）依內容增高。
- 表頭一律用全域 `TableCell` 實例（類型＝表頭、尺寸＝Large，高 40），不手建表頭格；`H5BetDetailRow`、`H5SettledRow`、`H5ResultRow` 的表頭也一樣。
- 資料、次表頭目前沒有 Large 尺寸，用 Default 並把高度改綁 `Size/Table/Large`。
- 項目標籤（`H5InfoRow`、`H5LimitGroup` 標題）用 `TableCell` 次表頭，改字時改裡面 `TableCell` 的「文字」屬性。
- 今日输赢（`H5Stats`）：數字一律 `Text/Primary`，不管輸贏都不變色。
- 兩周報表：盈亏正數 `Text/PricePositive`、負數 `Text/PriceNegative`、0 維持 `Text/Primary`，總計列同樣套用。總計列底色與粗體照 common.md。
- 今日已結（`H5SettledRow`）：單號、期號 `Success/color`，盤口 `Text/Blue`，彩種、時間 `Text/Secondary`；盈亏正數 `Text/PricePositive`、負數 `Text/PriceNegative`。
- 未结明细：沿用 `H5SettledRow`，最後一欄是「可赢金额」，用 `Text/Primary`（還沒結算，不變色）；其他欄的顏色同今日已結。
- 未结明细、今日已結底部的合計（注数、下注金额(计)、结果(总计)）：冒號對齊在畫面中線，標籤靠右、數值靠左。
- `H5SettledRow` 欄寬，表頭和資料列一致：
  - 版型＝高頻彩（5 欄）：时间 96、类型 96、玩法填滿、下注金额 64、最後一欄 64。
  - 版型＝低頻彩（4 欄，六合彩用）：时间 96、类型玩法填滿、下注金额 64、最後一欄 64；类型玩法用 `Text/Blue`，不顯示期號、彩種、盤口、賠率。
  - 格線用來區分高低頻：高頻彩有直線和橫線；低頻彩只有橫線，表頭和資料列都不要直線（右線綁 `Border/0`）。
- 未结明细的低頻彩：`H5SettledRow` 版型＝低頻彩未結（5 欄）：时间 96、类型玩法填滿、下注金额 64、赔率 64、退水(%) 64；只有橫線。
- 已註銷的注單（未结明细）用 `H5CancelledRow`：整列變灰，底色 Info/color-8、線 Disabled/Border，文字一律 `Text/Secondary`＋`regular/body3-Strikethrough`（刪除線）；底部「下注金额(计)」不含已註銷。
- 兩周報表的「已注销」頁籤：資料列整列變灰，樣式同後台「注单数据」的已注销：`TableCell` 狀態＝停押（底色 Info/color-8、線 Disabled/Border，只留右線和底線），文字一律 `Text/Secondary`＋`regular/body3-Strikethrough`（刪除線），盈亏也不變色；總計列維持原樣，不加刪除線。
- 兩周報表的當日明細：`H5BackBar` 開啟「顯示返回」，標題旁不放下拉箭頭；頁籤是 未结算、已结算、已注销。
- 沒有資料：保留表頭，下方置中顯示「暂无数据！」，用 `Text/Secondary`。
- `H5ResultRow` 每一欄的表頭和內容都置中、同欄同寬，左右內距 0。
- 开奖结果：還沒開出的那一期，號碼欄顯示「开奖中」（`H5ResultRow` 開啟「顯示開獎中」），用 `Text/Secondary`。
- 开奖结果的低頻彩（六合彩）：`H5ResultRow` 版型＝低頻彩，2 欄（期数 64、结果填滿），沒有时间欄。
  - 每顆球右邊放生肖（`regular/body3-Regular`、`Text/Primary`）；特码前加粗體「+」，「+」和特码生肖用 `Text/Red`（同前台 PC）。
  - 球和生肖間距 2，每組間距 4。沒有開獎資料的期數留空白（關閉「顯示號碼」）。
  - 「总分/总数」頁籤：`H5ResultRow` 版型＝低頻彩三欄（期数 64，总分、总数单双、总数大小三欄平均、置中），文字 `Text/Primary`；其他剛好三欄的頁籤也用這個版型，改「欄1～3」。
  - 「总分/总数」頁籤底部放 `H5Pagination`，不隨列表捲動；「结果」頁籤不放。
  - 日期列右側有「查询全部」：`H5BackBar` 開啟「顯示動作」。
  - 篩選 4 個 `H5OptionChip` 排成一排、置中；篩選列左右內距 8（一般是 16，不然放不下）。
- 开奖结果的賽車：期数 56、时间 56，第三欄填滿，標題跟著頁籤（号码、大小、单双、冠亚/龙虎）。

| 頁籤 | `H5ResultRow` 版型 | 第三欄內容 |
|---|---|---|
| 号码 | 賽車 | `Ball_Car` 10 顆，間距 2 |
| 大小、单双 | 賽車兩面 | `Ball_Tag` 10 個 |
| 冠亚/龙虎 | 賽車冠亞 | 冠亚大小、冠亚单双文字＋`Ball_Tag` 5 個 |

- 賽車示意資料要符合邏輯：冠亚和 12 以上為大；龙虎是第 1～5 名分別比第 10～6 名。

## 方式投主頁
- 方案卡 `H5PlanCard` 滿版 390，左右不留白、圓角 `Radius/None`；標題列左右內距 16、详情表四邊內距 16，跟上方「添加方案」對齊。
- 「启用」按鈕放在卡片外的 `ActionBar`（左右內距 16、跟卡片間距 12），不用卡片內的按鈕。
- 啟用方案（確認彈窗打開時）底下的畫面跟主頁一樣。

## 方式投-添加方案
- 賽車選號一律用 `H5CarNumber`，不用 `H5NumberCircle`（其他彩種用）：未選是空心 1px 框（球號色）、字 `Text/Secondary`；選中是實心球號色，1、7 號黑字，其他白字。
- 追号：兩組車號各一排、平均分布，下面放整寬的「添加」（`Button` 主要）；添加後換成三欄表（车号、投注内容、操作），列高 40。
- 指定位置：每個名次一組，由上到下是 `H5FormLabel` → 大小单双龙虎（`H5SegmentItem`）→ 1～10（`H5CarNumber`）。
- 跟上期两面：每個名次一列，用 `H5FollowRow`（48 高）。左邊名稱、中間 大小／单双／龙虎、右邊 正跟／反跟；快选列用 `Fill/Light` 底、粗體；第六名起沒有龙虎。
- 连码：玩法用 `H5OptionChip`，右側紅字提示可選數量；01～49 用 `H5NumberCircle`，一排 8 個，49 單獨一排靠左。
- 內容超過 844 時，畫布往下拉長顯示完整內容，`H5BottomNav` 放在最下面。
- 各頁後段相同：`H5SectionBar`「投注金额方式」→ 自定义方式名称 → 金额模式 → 投注金额 → 止盈、止损（`H5AmountRow`）→ 取消、确定。
- `H5BackBar` 標題旁的下拉箭頭用實心 `caret-down`（12px、`Icon/Placeholder`）；`H5Header` 彩種旁仍用 `chevron-down`。

## 彈窗
- 提示類（下注成功、下注失敗）用 `H5ConfirmDialog`，關閉「顯示取消」，只留「确认」。
- 寬 352（預設金額 280）、圓角 `Radius/Large`、底色 `Bg/Overlay`，標題列用 `H5PopupTitleBar`，陰影照 common.md；確認類用 `H5ConfirmDialog`（寬 300），上方同樣有 `H5PopupTitleBar`。
- 測速彈窗例外，照前台 PC：圓角 `Radius/Small`、內距 20、兩張表間距 8、欄寬為第一欄填滿、88、52，列高 40。
- 網路狀況小彈窗（點線路詳情）：寬 260、圓角 `Radius/Small`。

## H5 組件（Figma Guidelines「H5 前台組件」）
| 組件 | 用途 |
|---|---|
| `H5Header` | 頂部標題列（48 高，Header/Start→End 漸層，右側選單鈕；類型＝一般／子頁；開關：顯示彩種、顯示動作、顯示統計） |
| `H5Selector` | 玩法／盤口下拉觸發列（48 高） |
| `H5Stats` | 信用余额／下注金额／今日输赢（64 高，三欄平均） |
| `H5LastResult` | 上期開獎列（40 高；類型＝一般／賽車／快三／快樂彩） |
| `H5CurrentPeriod` | 本期封盤／開獎倒數列（32 高；開關：顯示刷新，預設開） |
| `H5BallCard` | 號碼卡（56 高；選取＝未選／選中／拖胆／封盤；開關：顯示賠率，預設開） |
| `H5NumberCard` | 生肖、尾數卡（56 高；選取＝未選／選中／封盤） |
| `H5WaveCard` | 半波卡（96 高，封盤 122；選取＝未選／選中／封盤） |
| `H5FishCard` | 魚蝦蟹卡（96 高；選取＝未選／選中／封盤） |
| `H5NavTab`、`H5BottomNav` | 底部導覽（48 高；狀態＝預設／Active；`H5BottomNav` 開關：顯示快選，預設關） |
| `H5DropdownItem` | 下拉選項（44 高；選中＝否／是） |
| `H5DrawerHeader`、`H5DrawerMenuItem` | 主選單抽屜（寬 240，項目 48 高） |
| `H5GroupTitle`、`H5LotteryChip` | 換彩種抽屜的分組標題與彩種按鈕（96×28） |
| `H5AmountChip` | 快選金額籌碼（60×32，Radius/Round） |
| `H5SelectedBadge` | 「已选N注」標籤（24 高，Info/color） |
| `H5BetSheet` | 下注列：籌碼＋编辑＋金額 Input＋取消／确定（陰影套 `Popup/浮動陰影`） |
| `H5PopupTitleBar` | 彈窗標題列（44 高，Fill/Light） |
| `H5BetDetailRow` | 下注明細表格列（40 高；類型＝表頭／資料） |
| `H5HomeHeader` | 主頁頂部標題（72 高，含歡迎文字與選單鈕） |
| `H5GameIcon` | 主頁彩種圖示＋名稱（84×92；彩種 16 種） |
| `H5PlayMenuItem` | 遊戲主頁左側玩法選單（92×40；選中＝否／是／展開） |
| `H5PlaySubItem` | 玩法選單的子選項（92×40；選中＝否／是） |
| `H5OddsCard` | 名稱＋賠率選項卡（56 高，Radius/Base；選取＝未選／選中／封盤；開關：顯示賠率，預設開） |
| `H5CollapseTitle` | 可收合的分組標題（40 高；狀態＝預設／封盤） |
| `H5BackBar` | 返回列（44 高；開關：顯示返回、顯示動作，動作預設關，用文字按鈕） |
| `H5SectionBar` | 區塊標題列（40 高，漸層底） |
| `H5HintBar` | 提示列（高度依文字 HUG，上下內距 8，Error/color-9） |
| `H5Tab` | 頁籤（44 高；選中＝否／是） |
| `H5ConfirmDialog` | 確認彈窗（寬 300，Radius/Large，標題列＋內文＋取消／确认；開關：顯示取消，預設開） |
| `H5FormLabel` | 表單欄位標題列（48 高） |
| `H5OptionChip` | 選項籌碼（32 高，左右內距 12，Radius/Round；選中＝否／是） |
| `H5Stepper` | 數量加減（92×28） |
| `H5RadioRow` | 單選列（48 高；選取＝否／是） |
| `H5SegmentItem` | 方形選項（32×32，Radius/Small；選中＝否／是） |
| `H5NumberCircle` | 圓形選號（28×28，Radius/Circle；選中＝否／是） |
| `H5CarNumber` | 賽車選號（28×28，Radius/Circle；號碼＝1～10；選中＝否／是） |
| `H5AmountRow` | 金額列（48 高，左文字、右金額） |
| `H5FollowRow` | 跟上期两面的名次列（48 高；類型＝一般／快選；開關：顯示龍虎，預設開） |
| `H5IconButton` | 圖示按鈕（32×32，Radius/Base；類型＝編輯／刪除） |
| `H5InfoRow` | 標籤＋值的資料列（368×40；尾端＝無／下拉） |
| `H5LimitGroup` | 限額分組（標題＋單注最低／最高、單項最高、退水） |
| `H5PlanCard` | 投注方案卡（滿版 390，Radius/None；展開＝否／是；開關：顯示按鈕，預設關） |
| `H5SettledRow` | 注單列，今日已結、未结明细共用（類型＝表頭／資料；版型＝高頻彩／低頻彩／低頻彩未結；表頭 40 高，資料列多行） |
| `H5CancelledRow` | 已註銷的注單列（76 高，整列灰底、刪除線） |
| `H5ResultRow` | 開獎結果列（40 高；類型＝表頭／資料；版型＝高頻彩／低頻彩／低頻彩三欄／賽車／賽車兩面／賽車冠亞；開關：顯示開獎中，預設關；顯示號碼，預設開，高頻彩不用） |
| `H5Pagination` | 分頁列（44 高；筆數、頁碼） |

- Button、Input 一律用共用組件的 `尺寸＝H5`，不另做 H5 版本。
