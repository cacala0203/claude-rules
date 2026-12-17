# Phoenix（方舟改版）全域規則

三端都要遵守。各端另有自己的 `rules.md`，先看本檔，再看各端檔案。
整理自方舟改版規則文件（2026-12-11～12-16）。

## 1. 基本原則
- 紅黃（紅金）配色。
- 顏色、圓角、間距一律綁 Figma 本機變數，不寫死色碼（號碼球用 Color Styles，見 4.6）。
- 組件用 Figma Guidelines 頁的實例，不另外手畫、不攤平。
- 間距以 4 的倍數為原則，使用 auto layout。
- 導航頁（PC、H5）獨立：只套文字樣式，不套變數與組件。

## 2. 色彩
色碼取自 Figma 本機 `Theme` 變數（Light 模式，2026-12-17 讀取）。設計與程式一律用變數名稱。

### 主色與狀態色
| 色階 | Primary | Success | Warning | Error | Info |
|---|---|---|---|---|---|
| color-dark-2 | #6F1916 | #205539 | #6B3F17 | #851E1C | #56483E |
| color | #8B1F1B | #286A47 | #864F1D | #A62623 | #6B5A4E |
| color-3 | #AE625D | #69967C | #AA835F | #C16763 | #978B81 |
| color-5 | #C58E8A | #93B4A0 | #C3A68B | #D3928E | #B5ACA3 |
| color-7 | #DCBAB6 | #BFD1C3 | #DBC9B6 | #E4BCB8 | #D3CCC5 |
| color-8 | #E8D1CC | #D4E0D5 | #E7DACC | #EDD2CD | #E1DCD6 |
| color-9 | #F3E7E2 | #EAEEE6 | #F3ECE2 | #F6E8E3 | #F0EDE7 |

- Primary 另有 color-dark-1 #7D1C18、dark-3 #611613、dark-4 #531310、dark-5 #46100E。
- Info 另有 color-6 #C4BCB4。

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
| Disabled/Bg | #F8F1E4 |
| Disabled/Border | #DFCDB2 |
| Disabled/Text | #BCAB9B |
| Header/Start | #8B1F1B |
| Header/End | #380705 |
| Header/Nav | #291410 |
| Header/Accent | #F5DCA2 |
| Button-Gold/Start → End | #864F1D → #BA814D |
| Lottery/Red | #9B2438 |
| Lottery/Blue | #245B8A |
| Lottery/Green | #286A47 |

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
- 字級／行高：Headline1 20/28、Headline2 18/26、Headline3 16/24、body1 14/22、body2 13/22、body3 12/20、body4 11/16。
- Icon：kebab-case，例 `chevron-down`。
- 組件：PascalCase，例 `NavItem`、`TableCell`；號碼球為 `Ball_彩種`。
- 圓角：Radius/Small 2、Base 4、Large 8、Round 20、Circle。

## 4. 共用組件

### 4.1 Button
| 類型 | 預設 | 按下 | Active | 用途 |
|---|---|---|---|---|
| 主要 | Primary/color 底、白字 | color-dark-2 底 | color-dark-1 底＋Border/Base 框 | 確定、查詢、新增、修改 |
| 次要 | Fill/Blank 底、Border/Base 框 | Fill/Light 底 | Primary/color-9 底、Primary 框與字 | 重置、返回、日期快選 |
| 文字 | 無底、Primary 字 | color-9 底 | color-8 底、color-dark-2 字 | 取消、編輯 |
| 狀態-成功 | Success 框與字 | Success/color-9 底 | Success 實心、白字 | 啟用、成功、特碼 |
| 狀態-危險 | Error 框與字 | Error/color-9 底 | Error 實心、白字 | 失敗、刪除 |
| 狀態-處理中 | Info 框與字 | Info/color-9 底 | Info 實心、白字 | 處理中 |
| 客服 | Header/Accent 底、耳機圖示 | Fill/Darkest 底 | Header/Accent 底＋Border/Base 框 | 在線客服 |
| 強調 | Primary 底、Border/Dark 框、chevron-down | color-dark-2 底 | color-dark-1 底＋Border/Base 框 | 查看近期開獎 |

- 停用：Disabled/Bg、Border、Text（文字按鈕只改字色）。
- PC 尺寸：高 24、Radius/Small、12px。

### 4.2 Input／下拉／textarea
| 狀態 | 底色 | 框線 1px |
|---|---|---|
| 預設 | Fill/Blank | Border/Base |
| Hover | Fill/Blank | Border/Darker |
| 聚焦／下拉展開 | Fill/Blank | Primary/color |
| 停用 | Disabled/Bg | Disabled/Border |
| 錯誤 | Fill/Blank | Error/color |

- PC 尺寸：高 20、Radius/Small、左右內距 4、body3。
- 下拉圖示：收合 chevron-down、展開 chevron-up，不用文字符號。

### 4.3 Checkbox／Radio
- 16×16，與文字間距 4，文字 body3。多選用 Checkbox，單選用 Radio。
- 選中：Checkbox 為 Primary 底白勾；Radio 為 Primary 框＋8×8 圓點。
- 未選：Fill/Blank 底、Border/Darker 框。停用：Disabled 色。
- 群組：上方放 GroupTitle，選項間距 8。

### 4.4 Icon
- 線條式、描邊 1.5；尺寸 12／16／20／24。
- 顏色在主組件綁定，實例不覆寫；單一圖示只用一個顏色。

### 4.5 表格
| 部位 | 底色 | 文字 |
|---|---|---|
| 表頭 | Table/Header（不用漸層） | 粗體 Text/Primary（強調欄 Text/Red） |
| 資料格 | Fill/Blank | Text/Primary |
| 首欄分類 | Fill/Dark | 依各頁 |
| 小計／總計 | Fill/Base | 粗體 |

- 框線 Border/Light 1px。沒有小計需求就不加。
- TableCell：表頭高 24、資料列高 28、左右內距 8。Hover 為 Fill/Extra Light（暫定），選中為 Primary/color-7。
- 外圍一圈框線；最後一列移除底線（TableRow 設「末列＝是」）。
- 並排表格列數要相同，不足補空值列。

### 4.6 開獎號碼球
| 組件 | 彩種 | 外形 | 球號 |
|---|---|---|---|
| Ball_Car | 賽車 | 方形 26×26、圓角 6 | 1–10（10 色） |
| Ball_SSC | 時時彩 | 圓 24 | 0–9（藍） |
| Ball_Happy | 快樂彩 | 圓 24 | 01–20（19、20 紅） |
| Ball_Six | 六合彩 | 圓 24 | 01–49（紅／藍／綠波） |

- 用實例切換球號，不手改顏色或文字。
- 漸層使用 Figma Color Styles（`彩球/…`），改色改 Style，不改組件。色標不需要綁變數。

| Style | 漸層 |
|---|---|
| 彩球/Car-1～10 | 依序：#FDE047→#EAB308、#3B82F6→#1D4ED8、#475569→#1E293B、#FB923C→#EA580C、#22D3EE→#0891B2、#6366F1→#4338CA、#CBD5E1→#94A3B8、#F87171→#DC2626、#BE123C→#881337、#34D399→#059669 |
| 彩球/Blue（時時彩、快樂彩 01–18） | #60A5FA→#2563EB→#1D4ED8 |
| 彩球/Six-Red（快樂彩 19、20 共用） | #FB7185→#E11D48→#BE123C |
| 彩球/Six-Green | #34D399→#059669→#047857 |
| 彩球/Six-Blue | #38BDF8→#0284C7→#0369A1 |

## 5. 前台導航（Header）
寬 1920 的前台版型。

- `Header`：高 52；Logo、開獎資訊、導航、帳號、右側尾段（484）。
- `NavItem`（48×20）：預設白字、Hover 加底線、按下 Primary/color-7、Active Header/Accent。
- 導航兩列，每列 4 項，項目與分隔線間距 8。
- `GameNav`：高 32。`GameNavTab` 預設透明白字、Hover Primary/color-dark-1、Active Fill/Base＋Text/Primary。
- `SubNav`：高 20、底色 Header/Start。`SubNavItem` Active 為 Header/Accent 粗體。
- 同一時間只有一個 Active（GameNav 的頁籤與連結各一個）。

## 6. 待確認
- 號碼球屬性名稱不一致，建議統一為「球號」。
- Checkbox／Radio 的 Hover、聚焦、錯誤狀態。
- 分頁、空狀態、側邊選單樣式尚未定義。
