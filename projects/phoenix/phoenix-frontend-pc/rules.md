# 前台 PC 規則

先遵守 `../common.md`。

## 尺寸變數
- 前台 PC 固定的寬、高綁 `Size/PC/…`（輸入框、表格列高、圖示等已有共用變數的，用共用變數）；沒有對應的值先補建，且是 4 的倍數。
- 頁面橫向：左側 Sidebar 固定 220，主內容填滿（FILL），右側欄固定（六合彩 200、其他彩種的公告欄與快選欄各 196）。
- 表格欄寬用 4 的倍數，整列填滿，其中一欄填滿吸收剩下的寬度；帳戶歷史 5 欄平均填滿。

## RightPanel 卡片
- 外框用 `RightPanelCard`（寬 188、框 Border/Light 1px），內容放進 `Content` Slot。
- 卡片內容做成 `XxxContent` 組件（AccountInfo／LatestBets／Notice／QuickBet），設為 Slot 偏好實例。
- 表頭用 `CardHeader`：類型＝Title（置中）／TitleIcon（置中＋右側圖示）／TitleMore（靠左＋更多）。
- AccountInfoCard、LatestBetsCard 放在左側 Sidebar，寬度填滿為 212（Sidebar 寬 220，左右內距 4），不固定 188；欄位列算內容，不算表頭。
- NoticeCard、QuickBetCard、ZodiacCard：寬 188，卡片間距 8。
- 標題列 Table/Header、卡片底 Fill/Blank、框 Border/Light 1px、Radius/None。
- NumberCell（28×16）是投注選號格，不是開獎球；顏色用 Lottery 紅／藍／綠，選中為 Header/Accent 底加框。
- 波色勾選標籤用 Lottery 色，生肖標籤用 Warning/color。
- ZodiacCard 生肖每列 4 個。
- 照舊版的畫面（英國天天彩）：用 `AccountInfoContent_盘口`、`ZodiacCard_6欄`（每列 6 個、無標題）；最新注单欄位為玩法／盘口／下注金额／赔率。

## 英國賽車
- 頂部用 `Header_賽車`（Ball_Car 10 顆＋下方 8 個文字）。
- 一般盤版面：Sidebar｜主內容｜公告＋兩面长龙排行｜快选；卡片用 `DragonRankContent`、`QuickSelectContent`。
- 封盤格用 TableCell 狀態＝封盤：底色同預設（Fill/Blank），文字 Text/Disabled。
- 封盤時，期號列「距离封盘:」後面的倒數改為「已封盘」，用 `Text/Red`；各彩種首頁都一樣。
- 期號列（`StatusBar`）的封盘、开奖倒數用粗體 `bold/body3-Bold`，「已封盘」也是；標籤「距离封盘:」「距离开奖:」用 `regular/body3-Regular`。各彩種首頁都一樣。
- 冠亚和走势用 `TrendChart`（`TrendTab` 狀態＝預設／Active、`TrendCell` 末欄＝否／是，共 25 格，有直向格線）。
- 快捷盤與一般盤同版型：格子沒有輸入欄，底部多「下注金额」輸入框。

## 英國時時彩
- 頂部用 `Header_時時彩`（Ball_SSC 5 顆＋下方 7 個文字）。
- 版型同賽車快捷盤；中間為第一～第五球表＋總和表（前三／中三／后三）。
- 走勢表用 `TrendTab`＋`TrendCell`；长龙、快选沿用同一組內容組件，隱藏多餘列。
- 前三／中三／后三用 `SubTabs`，樣式見 common.md 4.5「下注區頁籤」。

## 投注表格
- NumberTable：5 欄並排、欄間距 4、高 306（含外框）。
- SideBetTable：4 欄、欄間距 4；紅／藍／綠色文字用 Lottery 色。
- 表格內號碼球一律用 Ball_Six。

## Stats（下注狀況）
- 「遺漏」與「長龍」兩張表，間距 4，各有外框。
- 第一格寬 112，其餘平均分配；直接用 TableCell 排列。

## 投注區 Hover／選中（2026-12-21）
只適用前台 PC 首頁各彩種的下注區表格。
- 有「投注類型（快捷／一般）」切換的首頁，不論哪個模式都要有一列 Hover 示範。
- 「一般」模式：只有 Hover，**不可有選取樣式**（直接輸入金額）。
- 「快捷」模式、沒有切換的六合彩類首頁：可有 Hover 與選中。
- Hover、選中都套在同一注項的整列（名稱＋賠率，有金額格時一起套）。
- Hover 用 `Table/Hover`（#F5F5FD）、選中用 `Table/Selected`（#D6D6F7）；本區以此為準。
- 首頁下注區賠率文字一律 `Text/Red`。

## 今日输赢顏色（2026-12-23）
- 標籤和數字都用 `Text/Primary`，不管輸贏都不變色。

## 账户历史：列狀態與盈亏顏色（2026-12-21）
- 資料列滑過用 `Table/Hover`，點選用 `Table/Selected`；表頭與上周／本周總計列不套用。
- 盈亏欄：正數 `Text/PricePositive`、負數 `Text/PriceNegative`、0 維持 `Text/Primary`；總計列同樣套用。

## 次表頭（2026-12-21）
- 左側項目標籤用 `TableCell` 類型＝次表頭：`Fill/Base` 底、`Text/Primary` 字。
- 已套用：個人资讯（六合彩、高頻彩）、修改密码。限額表的項目名稱維持 Regular，其餘用組件預設粗體。
- 账户历史的上周／本周、下注状况的总计屬總計列，不套次表頭。

## 彈窗內容區內距（2026-12-21）
- 標題列以下的內容區四邊 20，綁 `Space/20`；高度用 HUG。
- 適用：客服諮詢視窗、选择显示游戏（清單列寬 240）、测速、提醒音效、提示、下注明细、绑订解绑、近期开奖。
- 选择显示游戏底部的按鈕區屬 footer，不套用。
- 彈窗尺寸以 Figma 組件為準（高度會與 common.md 彈窗表略有差異）。

## 待確認
- NumberCell 的 Hover。
- 「更多」改為文字按鈕。

## 下注状况
- 左欄依序：账户信息、關閉按鈕、期数卡片（內容 `BetSlipContent`）、最新注单（內容 `LatestBetsContent_清单`）。無右欄。
- 主內容：更新成功／不成功 Radio＋分頁列 → 彩種按鈕（次要，選中＝Active）→ 注單表格。
- 注單表格用 TableCell，非下注區，表頭用 Table/Header；總計列 Fill/Base 粗體。

- 最新注单表頭一律沿用 `LatestBetsContent` 的 `Columns`（含欄間框線與欄寬），有資料的版本也相同。

## 账户历史
- 左欄：账户信息、最新注单；無右欄。
- 標題 → 彩種按鈕（全部＋18 彩種，全部＝Active）→ 上周、本周兩張表（間距 16），5 欄平均。
- 日期是連結，用 Text/Link；上周／本周用 Text/Primary；上周／本周列 Fill/Base 粗體；點選列用 TableCell 狀態＝選中（Table/Selected），滑過用 Hover。

## 开奖结果
- 左欄：账户信息、最新注单；無右欄。
- 查詢卡（標題列 Table/Header＋开奖日期、期数、查询）→ 分頁列（靠右）→ 11 欄開獎表。
- 開獎結果格：Ball_Six＋生肖；特碼前加紅色「+」，特碼生肖用 Text/Red。

## 个人资讯
- 左欄：账户信息、最新注单；無右欄。
- 基本資料表（標籤格用 `TableCell` 次表頭：Fill/Base＋Text/Primary 粗體，值靠左，按鈕用主要）→ 限額表（格線、退水欄合併儲存格、首欄分類 Fill/Base）。

## 修改密码
- 照舊版：無側邊欄；表單三列（旧密码、新密码、重复密码），標籤靠右、輸入框靠左（Input PC 24，寬 180，無提示字）。
- 下方置中按鈕：确定（主要）、重置（次要）。

## 游戏规则
- 照舊版：左側欄＋內容面板（Fill/Blank）：重要声明 11 條 → 宾果六合彩规则说明 → 开奖示意图（1024×309）。
- 標題粗體 Text/Primary；連結（官方網站、英国福彩网）Text/Link。
- 長內容頁畫面高度用 HUG。

## 网络测速
- 彈窗（非整頁）：背景遮罩 40% 黑＋置中彈窗寬 400，標題列沿用「选择显示游戏」彈窗（标题「测速」＋X）。
- 內容兩張 TableCell 格線表：线路（当前IP、当前时间、线路/时间/详情 f1～f8）、参考站点测试（hinet、baidu）。欄寬 220／86／52。
- 時間狀態 3 色：快速 Success/color（如 26毫秒）｜一般 Text/Primary（如 127毫秒、测速中...）｜超时 Error/color。目前線路名稱 Success/color；详情 Text/Link（紅）。

## 方式投添加方案
只用於方式投添加方案（連碼、指定位置投注、開某投某、長龍投注、追號）；其他表格、表單與方式投主頁不套用。

- 排版依原始截圖，配色與組件用新版。
- 面板寬：連碼 796，其他 708；內距 8、列距 4。
- 只有資料表保留框線：外層「Table」框補上、左、右線；表頭用尺寸 Small，下接左欄＋選項列。
- 一般表單欄位用 `TableCell`，底線、右線皆「無」，左右內距 0。
- 短欄位標籤與內容同列；「位置」「追随上期车号」「的位置，并投注」「投注金额」標籤獨立一行。
- 投注金額框 456×56，紅字提示在右側折行。
- 連碼：紅字提示獨立一格；號碼每列 17 個。
- 長龍投注、追號沒有表頭。
- 追號「添加後」：以「详情」表（车号｜投注内容｜操作）取代「添加」按鈕，删除用 Text/Link。
