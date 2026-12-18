# 前台 H5 規則

先遵守 `../common.md`。以下只寫 H5 不同的地方。

| 組件 | 高 | 圓角 | 文字 |
|---|---|---|---|
| Button | 40（點擊範圍建議 44） | Radius/Circle | 14px |
| Input | 40（Size/Input/Large）、左右內距 12 | Radius/Circle | regular/body1-Regular |

- 按鈕內圖示 20。

## 版面
- 頁寬維持 390（不是 4 的倍數），只有內部配置（內距、間距、元件尺寸）取 4 的倍數。
- 橫向並排的卡片（如號碼卡 `H5BallCard`）用平均分配寬度（FILL），不固定寬度。
- 覆蓋層、下拉、側選單沿用 common.md 的 `Overlay/Mask`。

## H5 組件（Figma Guidelines「H5 前台組件」）
| 組件 | 用途 |
|---|---|
| `H5Header` | 頂部標題列（48 高，Header/Start→End 漸層，右側選單鈕） |
| `H5Selector` | 玩法／盤口下拉觸發列（48 高） |
| `H5Stats` | 信用余额／下注金额／今日输赢（64 高，三欄平均） |
| `H5LastResult` | 上期開獎列（40 高，`Ball_Six` 實例） |
| `H5CurrentPeriod` | 本期封盤／開獎倒數列（32 高） |
| `H5BallCard` | 號碼卡（56 高；選取＝未選／選中／封盤） |
| `H5NavTab`、`H5BottomNav` | 底部導覽（48 高；狀態＝預設／Active） |
| `H5DropdownItem` | 下拉選項（44 高；選中＝否／是） |
| `H5DrawerHeader`、`H5DrawerMenuItem` | 主選單抽屜（寬 240，項目 48 高） |
| `H5GroupTitle`、`H5LotteryChip` | 換彩種抽屜的分組標題與彩種按鈕（96×28） |
| `H5AmountChip` | 快選金額籌碼（60×32，Radius/Round） |
| `H5SelectedBadge` | 「已选N注」標籤（24 高，Info/color） |
| `H5BetSheet` | 下注列：籌碼＋编辑＋金額 Input＋取消／确定 |
| `H5PopupTitleBar` | 彈窗標題列（44 高，Fill/Light） |
| `H5BetDetailRow` | 下注明細表格列（類型＝表頭／資料） |

- Button、Input 一律用共用組件的 `尺寸＝H5`，不另做 H5 版本。
