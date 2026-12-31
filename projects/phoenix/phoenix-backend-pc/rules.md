# 後台 PC 規則

先遵守 `../common.md`。

## 尺寸變數
- 後台固定的寬、高綁 `Size/Admin/…`（輸入框、表格列高等已有共用變數的，用共用變數）；沒有對應的值先補建，且是 4 的倍數。
- 表格欄寬用 4 的倍數，其中一欄填滿（FILL）吸收剩下的寬度；帳戶管理由最後一欄「操作」填滿。
- 內容區塊左右內距一律 8（`Space/Small-8`），所有後台頁都一樣，包含六合彩和有 `AdminSidebar` 的頁面，讓表格和工具列左右對齊。
- 導覽、彩種列、開獎資訊列、玩法分類列、頁尾維持滿版，不加這個內距。

## 畫面高度
- 整頁畫面（寬 1920）最小高 919，不用是 4 的倍數；內容超過才往下長。「快速调赔」視窗也適用。
- 实时滚单（寬 1464）、RD說明、單一區塊不算整頁，不套這個高度。
- 遮罩跟著畫面高度，彈窗在畫面中置中。

## 表格序号
- 「序号」「编号」欄的表頭和內容一律水平置中（`TableCell` 對齊＝中），`Checkbox` 也一樣；文字 Text/Primary，各頁都相同。

## 用字
- 畫面文字統一用「登录」「纪录」（操盘纪录、停押纪录、登录状态、登录纪录、用户登录纪录），不用「登入」「记录」。

## 捲軸
- 畫面、彈窗一律不畫捲軸（scrollbar），截圖有也不做；內容超出時直接裁切。

## 封盤、停押（即時注單，各彩種都適用）
- 封盤：整頁的赔率、占成、盈亏格都套；停押：只套停押的格子。用 `TableCell` 狀態＝停押。
- 格子底色 Info/color-8、框線 Disabled/Border。
- 賠率、占成的數字和左側分類欄維持原樣，差別在調整賠率的按鈕：

| 狀態 | 加、減（`AdminStepButton`） | 工具列「全部 -」「全部 +」（`Button`） | 調整賠率 |
|---|---|---|---|
| 封盤 | Disabled | 停用 | 不可以 |
| 停押 | Default，維持原樣 | 預設，維持原樣 | 可以 |

- 倒數：停押時「距离封盘」還在倒數；封盤時「距离封盘」是 00 分 00 秒，只剩「距离开奖」在倒數。

## 即时注单數據顏色（2026-12-23）
| 欄位 | 變數 |
|---|---|
| 赔率 | 預設 Text/Red（粗體）；有調整過用 Text/Highlight |
| 占成 | 永遠 Text/LightBlue #3F83E3（正、負、0 都一樣） |
| 注額 | 預設 Text/Primary；負值用 Text/PriceNegative |
| 可赢金额 | Text/Primary（還沒結算，正負都不變色） |
| 补货 | Text/Primary |
| 玩法分類列（`AdminBetTab`）的貨量 | Text/Primary（各狀態都一樣） |
| 盈亏（分欄版） | 0 用 Text/Primary；正數 Text/PricePositive；負數 Text/PriceNegative（同 `common.md`「盈亏」） |

- 除盈亏外，不套 `common.md`「數據顏色」；賠率占成格用 `AdminOddsAdjust`，玩法分類列用 `AdminBetTab`。
- 例外：佔成注單列表（`Popup/注单列表`）的赔率、占成都用 Text/Primary，赔率不用粗體。

### 欄位順序（2026-12-28）
| 版型 | 用在 | 由左到右 |
|---|---|---|
| 分欄版 | 賽車、時時彩、快樂彩、快三 | 號碼／項目 → 赔率（`AdminOddsStep`）→ 占成（下拉選「虚货」時為注额）→ 盈亏 |
| 合併格 | 六合彩 | 號碼／項目 → 赔率占成（`AdminOddsAdjust`，由上到下：赔率、占成、注額） |

- 分欄版的占成一律用 Text/LightBlue；盈亏照上表「盈亏」：0 用 Text/Primary、正數 Text/PricePositive、負數 Text/PriceNegative。
- 有欄位標題的表，表頭文字為「号码、赔率、占成、盈亏」；「占成」依下拉切換，見下表。
- 沒有欄位標題的表（如「第一球」「点数」）順序也一樣。

### 「实货／虚货」下拉（分欄版）
工具列的下拉決定賠率右邊那一欄的內容，下拉文字不變：

| 下拉 | 欄位（表頭） | 文字顏色 |
|---|---|---|
| 实货（預設） | 占成 | Text/LightBlue |
| 虚货 | 注额 | Text/Primary；負數 Text/PriceNegative |

- 沒有表頭的表只換數值和顏色。

### 近期开奖结果（快三）
寬 220，表頭與資料列高 28，用 `TableCell`；欄位由左到右：

| 欄位 | 寬 | 內容 | 文字 |
|---|---|---|---|
| 期號 | 40 | 期號末三碼 | 次表頭樣式（粗體 Text/Primary） |
| 骰子 | 96 | `Ball_K3`×3 | — |
| 總和 | 28 | 三顆骰子相加 | Text/Red |
| 大小 | 28 | 大／小（總和 11 以上為大） | Text/Blue |
| 單雙 | 28 | 单／双 | Text/Blue |

- 三顆骰子相同（圍骰）：總和顯示 0，大小、單雙都顯示「通吃」。
- 示意資料要符合邏輯：期號由新到舊連續遞減，第一列是上一期（本期期號減 1），骰子要和 `AdminDrawInfo` 右側的上期開獎號碼相同；總和、大小、單雙依骰子計算。
- 總和、大小、單雙欄左右內距用 Space/2，才放得下「通吃」；底色維持 Fill/Blank。

## 輸入框文字對齊（2026-12-28）
- 只有填賠率的 `Input` 水平置中（含賠率調整值、步階）。例：快速调赔、自动跳水设定的「下调步阶」。
- 其他 `Input` 一律靠左：下注金額、注额、占成、帳號、名稱、日期、時間、頁碼。例：实时滚单的「注额低于」、自动跳水设定的「累计占成」「超出占成」。

## 快速调赔
另開視窗，寬 1920；賽車、時時彩、快三、快樂彩共用同一版型。

- 由上到下：標題「快速调赔」（`TableCell` 表頭）→ 工具列 →「开盘自动跌」→「开奖自动跌」→「保存方案」（`Button` 主要，置中）；內容內距與間距都是 8。
- 工具列：左側 当前游戏、选择公司（`Select`，寬 160）；右側 删除保存（狀態-危險）、全部清除、恢复默认（次要）。
- 區塊第一列：`Checkbox`＋說明文字（Text/Highlight）。
- 表格列高 20（Size/Table/XS），只放文字；左欄用次表頭，其他欄平均填滿；選中的格用 `TableCell` 選中（Table/Selected）。
- 調賠列高 48：`Input` sm（寬 40）在上，下面是 `AdminStepButton`（減、加），間距 4。
- 「选择的玩法全部调赔」列高 32，底色 Fill/Base。
- 「开奖自动跌」多一組兩面表：分組標題用表頭、正反面用次表頭、調賠列高 32。
- 右側「全部调赔」欄寬 148，左線 Border/Light，內容垂直置中。
- 「快选」列可點擊，點一格就批次選取整欄，所以不用表頭色 Table/Header：第一格「快选」用 Fill/Base，其他格用 Fill/Blank；文字 `bold/body3-Bold`、Text/Primary，高 20。
- 「快选」列只有 Hover（該格用 Table/Hover），沒有選中狀態：點選後只有下方整欄變 Table/Selected，快選格維持 Fill/Blank。
- 右側「全部调赔」標題：Text/Primary、`medium/body3-Medium`（中粗），各彩種一致。

## 实时滚单（另開視窗，寬 1464）
- 內距與間距 8；由上到下：彩種 `Checkbox`（可換行，間距 8）→ 工具列（左側查詢條件、右側 `Pagination`）→ 表格。
- 表格用 `TableCell`：表頭高 28、置中；資料列高 44，兩行文字、靠左；最後一欄填滿。
- 注单ID 用 Success/color，下方時間用 Text/Primary。
- 「明细」：玩法 Text/Blue、賠率 Text/Red；其他欄位（含占成）用 Text/Primary。

## 六合彩連碼頁
- 工具列右邊加玩法 `Radio`（二全中～四全中，間距 8）；停押設定後面列出玩法名，用 Success/color。
- 表格 5 組並排，每組「號碼欄 76＋賠率占成欄（填滿）」，列高 44；`AdminOddsAdjust` 只顯示賠率、占成，隱藏注額。
- 下方依序為 `Pagination`（靠右、隱藏每頁筆數）、補貨明細表；沒有資料時整列顯示「暂无数据!」。

## 盈虧統計
由上到下：玩法分類列 → 工具列 → 表格。表格用 `TableCell`，表頭、資料列高 28；最右「赔率」欄用 `AdminOddsStep`。

- 玩法分類列：六合彩用 `AdminProfitTabBar`；時時彩、賽車用 `AdminBetTab` 排成一列（高 32）。
- 時時彩、賽車右側放「两面长龙排行」，和表格間距 8。
- 「补货(5,000)」表頭的「多补」用 `Button` 次要，放在 `TableCell` 插槽。
- 合計列用「次表頭」類型；沒有資料時整列顯示「暂无数据!」。
- 表格外框的 frame 要開「裁切內容」（Clip content），否則框線會被儲存格蓋住。

| 欄位 | 變數 |
|---|---|
| 投注选项 | 六合彩的號碼依波色顯示；時時彩、賽車用 Text/Blue |
| 退水、补货 | Text/Highlight（含 0） |
| 补仓 | Text/Primary（不能點，不用連結色） |
| 平均赔率、特码汇总的赔率 | Text/Primary |
| 彩金、可赢金额、预计盈亏 | 照 `common.md`「數據顏色」，負數 Text/PriceNegative |

## 开奖结果
表格都用 `TableCell`，文字置中；沒開獎的期數只顯示期號和時間，其他格留空。

| 頁面 | 由上到下 | 結果列高 |
|---|---|---|
| 香港六合彩 | 操作按鈕 → 設定號碼表 → 分頁 → 結果表 | 40 |
| 其他六合彩 | 分頁 → 結果表 | 40（未結算 28） |
| 時時彩 | 查詢列 → 結果表 | 36 |
| 賽車 | 查詢列 → 結果表（表頭兩層，高 56） | 28 |

- 操作按鈕：结算用 `Button` 主要，反结算、清除号码用次要；设定号码、查询用主要；分頁靠右。
- 設定號碼表：期數用 `Select`，一号～七号用 `Input` 寬 96。
- 六合彩號碼：`Ball_Six`＋生肖，間距 4；特碼前的「+」和特碼生肖用 Text/Red，其他生肖用 Text/Primary。
- 時時彩號碼用 `Ball_SSC` 間距 4；賽車用 `Ball_Car` 間距 2。
- 時時彩、賽車的「大、单、龙」用 Text/Highlight，「小、双、虎、和」用 Text/Primary；六合彩的單雙大小都用 Text/Primary。
- 示意資料要符合邏輯，總和、大小、單雙、龍虎依號碼計算：

| 彩種 | 大小分界 | 龍虎 |
|---|---|---|
| 六合彩 | 特碼 25 以上為大；總分 175 以上為大 | — |
| 時時彩 | 總和 23 以上為大 | 第一球比第五球，相同為和 |
| 賽車 | 冠亚和 12 以上為大 | 第 1～5 名分別比第 10～6 名 |

## 操盘纪录
由上到下：工具列（左側查詢條件、右側 `Pagination`）→ 表格。

- 查詢條件：操作类型、期数、玩法用 `Select` 寬 128，操作时间用 `Input` 寬 124，查询用 `Button` 主要；間距 8，標籤後面不加冒號。
- 表格用 `TableCell`，表頭、資料列高 28，文字置中；「操作类型」決定欄位：

| 操作类型 | 欄位 |
|---|---|
| 停押纪录 | 日期/时间、期数、投注选项、变动前值、变动后值 |
| 赔率变化 | 日期/时间、期数、操作、投注选项、盘口、变动前值、变动后值、变动值 |

- 欄寬：日期/时间 168、期数 124、操作 280、投注选项 140、盘口 120；变动前值、变动后值、变动值平均填滿。
- 「变动值」照「報表表格顏色」：正數與 0 用 Text/Primary、負數用 Text/PriceNegative；整列不變底色。其他欄位用 Text/Primary。
- 示意資料要符合邏輯：变动后值＝变动前值＋变动值。

## 补货明细
只有英国天天彩、香港六合彩有這頁。由上到下：玩法分類列 → 內容；內容分左右兩區，間距 8。

- 玩法分類列：`AdminProfitTabBar`，隱藏「特码汇总」和數量，名稱置中，共 20 個。
- 左區（填滿）：是否启动 `Radio` → 工具列（左側金額模式 `Radio`，右側 预设 `Checkbox`、`Input` 寬 180、全部设置）→ 補貨表 → 操作列（保存、重置置中，一键手动靠右）。
- 右區（寬 188）：全部手动（靠右）→ 前台的 `QuickBetCard`，標題改「快速设置」。
- 按鈕：保存、全部设置用 `Button` 主要；重置、一键手动、全部手动用次要。
- 補貨表用 `TableCell`，表頭高 28、資料列高 36；三欄一組，共 5 組，每組 10 個號碼由上往下排：

| 欄位 | 寬 | 內容 |
|---|---|---|
| 实际占成金额 | 112 | `Ball_Six`＋金額，間距 8，靠左；金額用 Text/Primary |
| 补货设定 | 填滿 | `Input` 寬 72 |
| 自动出货 | 96 | `Radio`「手动」 |

- 49 號後面的空格用 `TableCell` 空值，保留框線。

## 注单数据
只有英国天天彩、香港六合彩有這頁。由上到下：導出表單 → 导出文件 → 分隔線（Border/Base）→ 查詢條件 → 注單表，間距 8。

- 導出表單照「表單頁」：標題「导出已关盘注单」用表頭，左欄標籤（期数、玩法分类）寬 128、靠左。
- 玩法分类：58 個 `Checkbox`，每個寬 96、間距 8，自動換行並上下對齊。
- 查詢條件兩列：第一列 注单列表、注单ID、账号；第二列左側 查询时间＋按鈕，右側 `Pagination`。標籤後面不加冒號，輸入框提示文字用 Text/Placeholder。
- 時、分、秒的 `Select` 寬 56，期數的 `Select` 寬 192。
- 按鈕：导出文件、查询用 `Button` 主要；注销注单查询、取消注单、恢复注单用次要。
- 依期數分兩種狀態，不會同時出現：

| 狀態 | 序号 | 按鈕 | 下注状况 |
|---|---|---|---|
| 未結算 | `Checkbox`（不顯示文字，用來選取注單） | 查询、注销注单查询、取消注单、恢复注单 | 已确认、已注销 |
| 已結算 | 數字，從 1 開始往下排 | 查询、注销注单查询 | 赢、输、和局 |

- 注單表資料列：注单ID 用 Success/color，其他用 Text/Primary；「查看明细」用 Text/Link，沒有明細時顯示「-」。
- 已注销的整列用 `TableCell` 狀態＝停押（灰底），文字用 `regular/body3-Strikethrough`（刪除線）、Text/Secondary，整列同色（含注单ID、已注销、「-」）；不用 Text/Disabled，灰底上會看不清楚；保留 `Checkbox`。
- 「总计」欄照 `common.md`「數據顏色」：0 用 Text/Primary、正數 Text/PricePositive（綠）、負數 Text/PriceNegative（紅）。
- 「下注状况」：赢 Success/color、输 Error/color，已确认、和局 Text/Primary。
- 示意資料要符合邏輯：注单ID 不重複、由新到舊；赢＝金额×(赔率−1)＋退水，输＝−金额＋退水，和局、已确认＝0；小计、总计＝下注金额相加，不含已注销。
- 注單表 12 欄，表頭、資料列高 28；小计、总计用「次表頭」類型，標籤靠右、合併到「日期/时间」欄，金額對齊「下注金额」欄。

## 期数管理
只有英国天天彩、香港六合彩有這頁。由上到下：標題列（期数管理、当前期数）→ 當前期數表 → 歷史期數列（左側標題、右側 `Pagination`）→ 歷史期數表，間距 8。

- 標題「期数管理」用 `bold/body1-Bold`，「当前期数」「历史期数」用 `regular/body3-Regular`。
- 表格用 `TableCell`，表頭、資料列高 28，文字置中，全部用 Text/Primary。
- 欄寬：期数 208、日期 168、状态 136、操作 280；开盘时间、非特码停押时间、关盘时间平均填滿。
- 「操作」只有當前期數表有：非特码停押、关盘、修改，用 `Button` 文字，中間加 `NavDivider`。

## 公告（系统设置）
由上到下：工具列（左側「新增公告」`Button` 主要、右側 `Pagination`）→ 公告表，間距 8；導覽選中「系统设置」。

- 表格用 `TableCell`，表頭高 28；公告时间分兩行，資料列高 44，公告详情太長時自動換行、列高跟著增加。
- 欄寬：编号 52、公告时间 108、各層級與显示次序 64、有效 52、操作 180，公告详情填滿並靠左，其他置中。
- 管理员、一级～九级代理、会员、有效用圖示表示，寬高 16：是＝`check`（Success/color），否＝`x`（Icon/Disabled）。
- 操作：拷贝新建、修改、删除，用 `Button` 文字，中間加 `NavDivider`。

## 管理员
由上到下：查詢表（標題＋状态、账号、查询、新增）→ 管理員表 → `Pagination`（置中），間距 8；不放 `AdminSidebar`。

- 表格用 `TableCell`，表頭、資料列高 28；账号、昵称、管理员组靠左，其他置中。
- 欄寬：序号 52、账号 312、管理员组 328、状态 52、登录状态 80、已被封锁？ 92、更新时间 160、修改 208、启用/停用 84、解锁 52、日志 80，昵称填滿。

| 欄位 | Success/color | Text/Highlight |
|---|---|---|
| 状态 | 启用 | 停用 |
| 登录状态 | 在线 | 离线 |
| 已被封锁？ | 一般 | 封锁 |

- 修改、删除用 `Button` 文字，中間加 `NavDivider`；启用／停用、解锁、登录纪录用 Text/Link。
- 「启用/停用」欄顯示可以做的動作：停用中的帳號顯示「启用」，启用中的顯示「停用」。
- 沒有被封锁時，「解锁」顯示「-」（Text/Primary）。

## 管理员组
版面跟「管理员」一樣，查詢表是名称、查询、新增。

- 欄寬：序号 72、编号 72、更新时间 180、操作 120，名称填滿並靠左，其他置中。
- 操作：修改、删除，用 `Button` 文字，中間加 `NavDivider`。

## 系统日志
左側 `AdminSidebar`（系统日志，選項：公告日志），右側由上到下：查詢表（日期、查询）→ 日誌表 → `Pagination`（置中），間距 8。

- 表頭高 28；欄寬：日期/时间 160、操作者名称 96、操作 220、变动前值 440、变动后值 440，修改项填滿。
- 沒有資料時，表頭下方放一列整列寬的「暂无数据」，高 28、置中、Text/Primary。

## 最高赔率设置（系统设置）
左側 `AdminSidebar`（選中「最高赔率设置」），右側由上到下：工具列（最高赔率设置＋`Radio` 启用／不启用）→ 賠率表，間距 4。
- 英国天天彩的左側選單沒有「基本设定」，從「最高赔率设置」開始；宾果六合彩有。

- 欄寬：A盘～I盘各 168，玩法填滿；列高 28，文字置中。
- 玩法用「次表頭」；生肖,尾数、连码、不中這類分組標題用整列寬的「表頭」。
- 賠率數字用 Text/Primary（這頁是設定值，不用 Text/Red）；兩個賠率用「 / 」隔開。

## 報表表格顏色
| 項目 | 變數 |
|---|---|
| 正數與 0 | Text/Primary |
| 負數 | Text/PriceNegative（後台負數都用這個，不直接用 Error/color；「今日输赢」例外，不變色） |
| 賠錢列整列 | Primary/color-8 |
| 公司总盈亏、公司盈亏上缴兩欄 | Primary/color-9（不被整列色覆蓋） |
| 選取列 | Table/Selected（TableCell 狀態＝選中） |
| 一般列 | Fill/Blank |
| 小計／總計 | Fill/Base |

### 列底色（變數模式）
- 列底色用變數集合「列底色」切換，不為 `TableCell` 加變體。模式：一般（Fill/Blank）、賠錢（Primary/color-8）、強調（Primary/color-9）、合計（Fill/Base）。
- 整列選模式；「公司总盈亏」「公司盈亏上缴」的格子單獨選「強調」，不被整列覆蓋。
- 模式只換底色；負數文字另外改 Text/PriceNegative。
- 選取列、停押、Hover 用 `TableCell` 的狀態，不用變數模式。
- 目前只在 Figma Guidelines 頁「列底色範例」手動綁定，`TableCell` 主組件尚未綁。

### 例外
- 玩法明細彈窗：「輸」列不變底色，只有文字變色：盈亏負數用 Text/PriceNegative，「输」用 Error/color。
- 會員注單明細：注单ID 用 Success/color；会员奖金、会员退水、会员结果、您的结果、下注结果的正數（贏）用 Success/color；底色一律 Fill/Blank。
- 會員注单明细：下注金额、盘口、退水(%)、各級代理佔成與賠率用 Text/Primary。
- 投注选项：玩法文字 Text/Blue，賠率數字 Text/Red。

## 補貨狀態按鈕（六合彩）
- 成功／失敗／處理中，後面帶計數，例「成功 (0)」；依序用 `Button` 狀態-成功、狀態-危險、狀態-處理中。
- 停押的「特码」「非特码」用 `Button` 狀態-成功，停押中的那個切 Active。

## 待確認
- 「賠錢列整列上色」是依現有畫面判讀。

## 後台組件（Figma Guidelines 頁「後台組件」）
後台導航用以下組件，不套用 `common.md` 第 5 章的前台導航。文字從組件屬性改，不直接改圖層。

### AdminHeader（1920×60）
- 底色 Header/Start，左側 Logo 區底色 Header/End。
- 選單用 `AdminNavTab`，間距 4；右側為帳號與「退出」，間距 16，右內距 8。
- 帳號、「退出」和選單按鈕同一排垂直置中，不是在整個頁首置中。
- 選單下方是跑馬燈（高 20、項目間距 24，從選單左側開始）：`medium/body3-Medium`，彩種與玩法用 Text/white，賠率用 Header/Odds（#C6FF41）。
- 帳號、「退出」用 Text/white；「退出」用 `AdminNavItem`（左右排列），圖示 `log-out` 綁 `Icon/white`。
- 選單：一般彩種和宾果六合彩 13 項，最後一個是「跟投」；只有英国天天彩、香港六合彩共用 15 項（多 补货明细、期数管理、注单数据，沒有 跟投），打開組件裡 2 個隱藏的備用頁籤。
- 13 項順序：账户管理、即时注单、盈亏统计、操盘纪录、报表、利润报表、开奖结果、系统设置、管理员、管理员组、个人中心、系统日志、跟投。
- 15 項順序：账户管理、即时注单、盈亏统计、补货明细、操盘纪录、报表、利润报表、期数管理、开奖结果、注单数据、系统设置、管理员、管理员组、个人中心、系统日志。

### AdminNavTab（80×32）
| 狀態 | 底色 | 文字（`bold/body3-Bold`） |
|---|---|---|
| 預設 | 金咖漸層（Color Style） | Text/white |
| Hover | Header/Button-Hover | Primary/color |
| Active | 淺咖漸層（Color Style） | Primary/color |

- 圓角例外：下方左右 Radius/Base（4），上方 0，不套全域「頁籤 Radius/None」。

### AdminGameNav（1920×40，淺色版）
- 後台彩種列用淺色版，不套前台 `GameNav` 的深紅樣式。
- 底色 Fill/Lighter、下框 Border/Lighter 1px；彩種之間的線用 `AdminNavItem` 的「右線」，不另外放分隔線圖層。
- 最左邊放系列下拉（`Select`，預設樣式、寬 160），彩種用 `AdminNavItem`。
- 右側工具間距 8：在線人數（Text/Primary）、快速开盘（Button 次要）、快速关盘（Button 主要）、在线客服（Button 客服）、网络测速（Button 文字）。

### AdminNavItem（最小寬 124、高 40）
| 狀態 | 底色 | 文字（`regular/body3-Regular`） | 圖示 |
|---|---|---|---|
| 預設 | 無 | Text/Primary | Icon/Primary |
| Hover | 無 | Primary/color | Primary/color |
| Active | Fill/Glow-End | Text/Primary | Icon/Primary |

- 左右內距 8。
- 沒有「按下」狀態。
- 「右線」（有／無，預設無）：Border/Light 1px。`AdminGameNav` 的彩種和「更多游戏」用「有」，最後的「设置」用「無」。
- 排列：上下（文字＋數量，彩種用）、左右（文字，可開左／右圖示 16，間距 4）。
- 更換圖示後要重新綁色，和文字同色系。
- 例外：`AdminHeader` 的「退出」在深紅底上，文字 Text/white、圖示 Icon/white。

### AdminDrawInfo（1920×32，開獎資訊列）
- 底色 Fill/Base，左右內距 8。
- 左側（`bold/body3-Bold`，間距 40）：今日输赢（標籤和數字都用 Text/Primary，不管輸贏都不變色，和前台一致）、本期期號、距离封盘、距离开奖、提醒（Button 次要）。
- 右側（`regular/body3-Regular`，間距 4）：上期期號、開獎號碼球＋生肖，特碼前加「+」。
- 球數依彩種：快三 3、時時彩 5、六合彩 7、快樂彩 8、賽車 10；組件最多 10 顆（3 顆備用預設隱藏），用不到的球和生肖隱藏。
- 六合彩未開盤時：隱藏今日输赢與开奖倒數，封盘倒數改為「距离开盘」。
- 顏色：標籤與生肖 Text/Primary、期號 Success/color、封盘倒數 Text/Blue、开奖倒數與「+」Text/Red。

### AdminBetTab（104×40，玩法分類列）
| 狀態 | 底色 | 名稱、貨量（`regular/body3-Regular`） |
|---|---|---|
| Default | Fill/Dark | Text/Primary |
| Hover | Fill/Darker | Text/Primary |
| Active | Fill/Darkest | Text/Primary |

- 右線 Border/Light，左右內距 8；高度依兩行文字 HUG。
- 整列底色（含右側空白處）一律用 Fill/Dark，各彩種一致；選中的頁籤用 Fill/Darkest。
- 「右線」（有／無）：
  - 頁籤沒有排滿整列（右側有空白）：最後一個也用「有」，例「注单列表」。
  - 頁籤排滿整列（`AdminBetTabBar`、`AdminProfitTabBar`）：最後一個用「無」。
- 「注单列表」不顯示貨量。
- 六合彩整列：即时注单用 `AdminBetTabBar`（1920×40，18 個），盈虧統計用 `AdminProfitTabBar`（1920×32，21 個），頁籤平均填滿；其他彩種用 `AdminBetTab` 排成一列（高 32）。

### AdminPageTab（120×40，頁面級頁籤）
用來切換整頁內容，例：帳戶管理修改頁的「基本信息」「退水设定」。層級高於表格內的 `TabItem` 和玩法分類的 `AdminBetTab`，不要混用。

| 狀態 | 底色 | 文字 | 底線 |
|---|---|---|---|
| 預設 | 無 | `medium/body1-Medium`、Text/Regular | 無 |
| Hover | Fill/Light | `medium/body1-Medium`、Primary/color | 無 |
| Active | 無 | `bold/body1-Bold`、Primary/color | 2px Primary/color |

- 左右內距 16，頁籤間距 0；整列寬度填滿，下方 1px Border/Base。
- 放在「返回」按鈕下方、內容上方，上下間距 8；同一時間只有一個 Active。

### 即时注单工具列
- `AdminBetToolbar`（1920×32，左右內距 8）：左側篩選與補貨，右側停押設定。
- `AdminControlBar`（1920×32）：放「控盘切换」按鈕（`Button` 主要），置中。

### AdminStepButton（16×16，賠率加減按鈕）
| 狀態 | 底色 | 框線 1px | 圖示 |
|---|---|---|---|
| Default | Fill/Blank | 主色 | 主色 |
| Hover | 主色-9 | 主色 | 主色 |
| Active（按下） | 主色 | 主色 | Icon/white |
| Disabled | Disabled/Bg | Disabled/Border | Disabled/Text |

- 主色：加＝Primary/color，減＝Warning/color。
- 圖示 `plus`、`minus` 尺寸 12，圓角 Radius/Small。
- 封盤切 Disabled，不可調整賠率；停押維持 Default，仍可調整賠率。

### AdminOddsAdjust（224×60，賠率占成格）
- 由上到下為賠率、占成、注額，左右為 `AdminStepButton`（加／減），垂直置中；放在 `TableCell` 插槽，格高 64。
- 賠率 `bold/body3-Bold`，占成、注額 `regular/body3-Regular`。
- 「賠率狀態」：預設／已調整；「注額狀態」：預設／負值。顏色見「即时注单數據顏色」。

### AdminOddsStep（預設寬 140，賠率單獨一欄）
- 用在分欄版的即时注单（賽車、時時彩、快樂彩、快三）；六合彩用 `AdminOddsAdjust`。
- 左右為 `AdminStepButton`，中間賠率 `bold/body3-Bold`，可放多行，垂直置中；放在 `TableCell` 插槽，寬度填滿。
- 「賠率狀態」：預設 Text/Red、已調整 Text/Highlight。

### AdminTableTitle（高 28，表格標題列）
- 底色 Table/Header、底線 Border/Light；文字都是 `bold/body3-Bold`。
- 標題置中，用 Text/Primary；右側金額是占成合計，用 Text/LightBlue（正、負、0 都一樣）。快三、時時彩整合頁都適用。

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

- 左內距 8、右內距 12，底線 Border/Base；文字 `bold/body3-Bold`，數量 `regular/body3-Regular`。

### Popup/注单列表（寬 1880，佔成注單列表）
- 標題列同 `Popup/彩种额度`；內容內距 20、間距 12。
- 「注单明细」＋玩法名（Text/Blue）靠左，`Pagination` 靠右（隱藏每頁筆數）。
- 表格用 `TableCell`，23 欄；小计、总计用「次表頭」類型（Fill/Base、粗體）。
- 顏色：注单ID Success/color，其他欄位一律 Text/Primary（含投注选项、下注金额、赔率、占成金额、占成赔率）；赔率不用粗體。
- 操作欄「取消注单」用 `Button` 文字類型，放在 `TableCell` 插槽，不用純文字連結。

### Popup/玩法明细（1400×708）
- 標題列同 `Popup/彩种额度`，表格用 `TableCell`。
- 遮罩用 `Overlay/Mask`，蓋滿整個畫面，連 `AdminHeader` 一起遮住。

### Popup/选择显示游戏（後台「设置」）
- 用前台組件，列出全部 18 個彩種，遮罩 Overlay/Mask，置中。

### 其他彈窗
| 組件 | 寬 | 內距 |
|---|---|---|
| `Popup/账户状态` | 252 | 20 |
| `Popup/彩种额度` | 604 | 20 |
| `Popup/游戏占成` | 代理 320、會員 920 | 20 |
| `Popup/子管理员列表` | 800 | 20 |
| `Popup/赔率差分设置` | 688 | 20 |
| `Popup/盘口设定` | 320 | 8 |

- `Popup/账户状态` 貼在狀態按鈕左邊，`Popup/盘口设定` 貼在「设定」按鈕下方；`Popup/账户状态` 不加遮罩。

### 表單頁（系統設置、報表查詢條件）
- 用 `TableCell` 排：標籤用「次表頭」，內容用「資料」＋插槽（放 `Input`、`Select`、`Radio`、`Checkbox`、`Button`）。
- 列高 32；放多行選項的列（如報表的「游戏」）依內容增高。
- 遊戲選項每組用 `GroupTitle`＋`Checkbox`，每個選項寬 128，一列 5 個，由左到右照彩種列的順序排。
- 表格格內的輸入框用 `Input` 尺寸＝sm，例：自动跳水设定。

### 修改表單頁（帳戶管理-修改）
- 由上到下：「返回」（`Button` 次要）→ `AdminPageTab` 頁籤列 → 表單 → 「保存」（`Button` 主要，置中）；上下間距 8，不放 `AdminSidebar`。
- 表單標題（例「修改：一级代理」）用 `TableCell` 表頭，靠左，高 28。
- 每列左邊是標籤（次表頭，寬 240，靠左），右邊是內容（資料格，填滿，靠左），列高 32；有提示或小表格的列依內容增高。
- 標籤下方的「敬请注意」提示、數值後面的單位（十亿、千万、个）都用 Text/Highlight；「%」用 Text/Primary。
- 占成、額度用格內小表格：表頭高 28、輸入列高 32，輸入框用 `Input` 尺寸＝PC，數字靠左。
- 「游戏占成」表：表頭高 48、文字兩行置中；每個彩種欄寬 96、輸入框寬 44，標籤欄填滿；勾選框和輸入框放同一列。

### 帳戶管理列表
- 狀態按鈕：启用用 `Button` 狀態-成功，锁定用狀態-危險；在線圖示用 Success/color。
- 依層級顯示的欄位：

| 層級 | 欄位 |
|---|---|
| 一級代理 | 跟投、总账、补货、占余归、亏损 |
| 2～9 級代理 | 只留跟投 |
| 會員 | 跟投換成「方式投」 |

### 退水設定頁（帳戶管理-修改）
- 由上到下：其他游戏 → 退水設定表單 → 大项快速设置表 → 套用彩種勾選＋复制 → 分隔線 → 遊戲＋同步按鈕 → 遊戲退水表。
- 表格內的輸入框填滿欄寬、靠左。

### 日志頁（帳戶管理）
- 由上到下：返回 → 位置列（高 32，右側兩個文字連結）→ 表格 → 分頁（置中）。
- 表頭置中、資料靠左，列高 28。

### 彩種篩選（會員注單明細）
- 用 `Button` 次要，選中的彩種切 Active，間距 8。

### StatusDot（12×12，圓點 8）
- 灰 Info/color、橘 Warning/color、綠 Success/color。
