# Pilot 後台 PC 規則

只有後台（公司、控總、總控）。
`../rules.md`（三端共用）尚未建立，所以後台用到的色彩、文字、圓角、間距先寫在本檔；之後建立共用檔時再搬過去。
依據：Figma `Website_領航_後台`（gPGfFLYFQPEc1KWv9iR272），2026-12-17 讀取。

## 1. 基本原則
- 主色為酒紅（Primary/color #8B0836），以 Figma 為準。
- 顏色、圓角、間距綁 `Theme` 變數，不寫死色碼。
- 漸層使用 Color Styles，不手調。
- 組件用實例，不另外手畫、不攤平。

## 2. 色彩（Theme 變數）
| 變數 | Light | Dark |
|---|---|---|
| Primary/color | #8B0836 | #AE5272 |
| Primary/color-dark-1 | #7D0731 | #97214A |
| Primary/color-dark-4 | #530520 | #500E25 |
| Primary/color-5 | #C5849B | #500E25 |
| Primary/color-7 | #DCB5C2 | #38111E |
| Primary/color-9 | #F3E6EB | #201317 |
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

| 底色／框線 | Light | Dark |
|---|---|---|
| Bg/Page | #E5E5E5 | #0A0A0A |
| Bg/Base | #F8F9FA | #141414 |
| Bg/Overlay | #FFFFFF | #1D1E1F |
| Bg/Table-Row | #FAFAFA | #1D1D1D |
| Fill/Blank | #FFFFFF | #141414 |
| Fill/Lighter | #FAFAFA | #1D1D1D |
| Fill/Light | #F5F7F9 | #262727 |
| Fill/Base | #F0F2F5 | #303030 |
| Fill/Dark | #EBEDF0 | #39393A |
| Border/Lighter | #EBEEF5 | #363637 |
| Border/Light | #E4E7ED | #414243 |
| Border/Base | #DCDFE6 | #4C4D4F |
| Border/Dark | #D4D7DE | #58585B |
| Disabled/Bg | #F5F7F9 | #262727 |
| Disabled/Border | #E4E7ED | #414243 |
| Disabled/Text | #C0C4CC | #6C6E72 |

- 標籤用 `Badge/Fill、Border、Text`（Blue／Green／Red）。
- Icon 用 `Icon/*` 變數。

## 3. 漸層（Color Styles）
| Style（`漸層色/…`，Dark 版在 `漸層色/Dark/…`） | 內容 |
|---|---|
| 紅色按鈕漸層 | #8B0836 底＋#000000→#A0A0A0 疊層 |
| 綠色按鈕漸層 | #00BC7D 底＋#000000→#A0A0A0 疊層 |
| 紅色球漸層 | #FB2C36 底＋白 40%→黑 10% |
| 藍色球漸層 | #155DFC 底＋白 40%→黑 10% |
| Dark/綠色球漸層 | #00A63E 底＋白 40%→黑 10% |
| 主選單漸層 | #902249（Dark #8B0836）底＋黑→透明疊層 |
| 選中的漸層 | #FFFFFF→#CBCECF |
| 霧金色 | #CFBFAB→#B2865E（49%）→#C7A881 |

- 本機另有 `Light/漸層` #DBCAB5→#FDF2E6、`Dark/漸層` #70583A→#654E31。

## 4. 文字、圓角、間距
- 字型 Noto Sans SC。
- 文字樣式：`{weight}/{size名}-{Weight}`。

| 樣式 | 字級／行高 | 字重 |
|---|---|---|
| Headline3 | 16/24 | medium |
| body1 | 14/22 | regular、medium、bold |
| body2 | 13/22 | regular、medium、bold |
| body3 | 12/20 | regular、medium、bold |

- 圓角：Radius/None 0、Base 4、Large 8、Circle。
- 間距：Space 0、2、4、6、8（Small-8）、12（Default-12）、16（Large-16）、20、24。
- 框線：1（少數用 2）。
- Button、Input 預設高 32。

## 5. 表格圓角（2026-12-07 確認）
順序：左上／右上／右下／左下。

| 類型 | 圓角 |
|---|---|
| 一般表格 | 4/4/0/0 |
| 排行小表（總計、遺漏、長龍排行） | 4/4/4/4 |
| 資料說明區塊（基本資料、編輯公司、复制公司设置） | 4/4/4/4 |
| 可展開勾選清單（控總設置-權限分配，含僅看授權） | 4/4/4/4 |
| 置中填寫卡片（盈亏折扣） | 4/4/4/4 |

不套用一般表格規則、維持原樣：
1. 用戶管理/編輯/會員基本資料
2. 用戶管理/編輯/代理基本資料
3. 用戶管理/編輯/代理基本資料/最大虧損初始值
4. 首頁-公告
5. 系統設置-高頻遊戲設置
6. 系統設置-游戏设置
7. 用戶管理/编辑公司
8. 控總設置-權限分配（含僅看授權）
9. 用戶管理/編輯/盈亏折扣

## 6. 底欄
- 使用 `頁底` 組件（頁碼、按鈕群組、调赔、重置保存；底色 on／off）。

## 7. 待確認
- 套用至選項：Figma 是「高頻彩、賓果彩」，Jira SNOTRA-712 截圖是「香港六合彩、英國天天彩、賓果六合彩」。
- Figma 開發版沒找到六合彩「退水設置」畫面。
- 控總後台開發版「賠率設置（公司1）」(3833:490047) 表格最下列顯示預設文字 Title。
- 另有 `customize-13`、`sm／xs／base`（行高 125%）等文字樣式，是否停用。
- 部分圖層用 `Semantics`、`Layout` 變數（例：#525252、#372AAC），是否改回 `Theme`。
- 表格各部位底色、按鈕各狀態尚未整理。
