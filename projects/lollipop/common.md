# Lollipop（棒棒糖開獎網）全域規則

PC、H5 都要遵守。各端另有自己的 `rules.md`，先看本檔，再看各端檔案。
整理自 Figma 檢查報告（2026-12-17，PC page「PC首頁」、H5 page「H5首頁」及 Guidelines 主元件）。

## 1. 基本原則
- 內容以 PC 為準，H5 向 PC 對齊（彩種、頁籤、連結、頁尾）。
- 語言：畫布內設計稿文案用簡體中文；圖層、元件、frame 名稱用繁體中文；元件屬性名與 variant 值用英文；溝通、註解用繁體中文。
- PC 與 H5 分開 page，frame 命名「PC首頁」「H5首頁」；對應 `lollipop-pc`、`lollipop-h5`。
- 主元件本身也必須符合本檔所有規則。

## 2. 變數
- 只引用本檔（Theme）變數，不引用外部函式庫變數（例：外部 `Space/200`、`Space/100`、外部 Font 變數）。
- 顏色一律綁 Color／Theme 變數，不寫死色值，不使用舊 paint style（六合彩、賓果、加拿大）。

### 狀態色（Color collection，2026-12-17 新增）
| 變數 | 值 | 用途 |
|---|---|---|
| accentHover | #F2A516 | accent 底按鈕 Hover |
| accentPressed | #E0960E | accent 底按鈕 Pressed |
| primaryHover | #6A3592 | primary 底元件 Hover（例：選中頁籤） |
| focusRing | #2F7BE8 | 所有可互動元件的 Focus 外框（`Border/2`、外側） |
| textDisabled | #A39BB0 | Disabled 文字 |

- 互動狀態一律用以上變數，不用透明度或寫死色值做 Hover／Pressed。
- 新增變數一律放本檔 Color／Theme collection，設定 scopes，不引用外部庫。

## 3. 尺寸、間距、圓角
- 間距、padding、gap、圓角、元件尺寸使用 4 的倍數；不可用 2、6 等非 4 倍數值。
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

## 4. 文字
- 文字一律套 text style（family、weight、size、line-height 由樣式決定），不另外綁 Font 變數。
- 最小字級 12px。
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
- 陰影使用 effect style，不寫死。

## 6. 版面與圖層
- 有排列關係的容器一律用 auto layout；疊圖（Hero 主視覺）可例外，但要命名標註。
- 圖層禁止預設名稱（Frame／Rectangle／Vector／Ellipse／icon），icon 以「icon/用途」命名。

## 7. 元件
- 重複出現 2 次以上的區塊做成元件，PC、H5 共用同一主元件，不手刻 frame。
- 主元件統一放 Guidelines page，依類型分 frame（例：「按鈕元件」「卡片元件」）。
- 可互動元件必須有完整狀態：`State=Default／Hover／Pressed／Focus／Disabled`；可切換的元件另加 `Selected=On／Off`（例：頁籤）。
- 元件屬性名稱一律用英文：狀態用 `State`，文字用 `Label`，其他依用途命名（例：`Selected`、`Size`、`Type`、`Content`、`Color`、`Number`）；variant 值也用英文（例：`True／False`、`Default／Urgent`）。文案用簡體；圖層與元件名稱用繁體。
- 文字內容用 TEXT 屬性 `Label`，不靠拆元件改字；可替換區塊用 INSTANCE_SWAP 插槽；巢狀元件（連結、倒數膠囊）設為 exposed instance。
- 頁面上的按鈕、連結、頁籤、卡片一律用 instance，不手刻。

## 8. 彩種卡
- 彩種卡片只有一個版型（`Type=Default`）加 `Content` 插槽，共 4 個連結位，用不到的連結隱藏；不另做「更多」版型（SA 已確認不需要）。
- 香港六合彩卡下方 4 個連結：左右 padding 40、平均分布，為設計師手調結果，維持現狀，不列為待修正。
- 倒數膠囊格式（數字兩位數、與單位相連不留空格）：
  - 有天數的長期彩種（香港六合彩）：「x天x时x分x秒」，例：01天09时52分40秒。
  - 短期彩種：「x分x秒」，例：02分42秒、01分55秒、00分10秒。
- 倒數膠囊寬度跟著文字（Hug），左右 padding 8 綁 `Space/Small`、上下 padding 4 綁 `Space/4`。

## 待確認
- Theme 缺 Radius 12、16（目前實際最常用），補上前不得寫死。
- Theme 缺大型間距（例：PC Header 左右 padding 240 無對應變數）。
- Theme 缺 Display 級文字樣式（20px 以上）與 12 以下字級。
- 「00分10秒」紅底白字倒數對比 3.91:1，未達 4.5:1，需調整配色。
- 文字樣式目前綁外部 Font 變數，需測試後再換成本檔設定。
