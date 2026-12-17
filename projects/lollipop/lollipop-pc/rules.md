# Lollipop PC 規則

先遵守 `../common.md`。以下只寫 PC 的部分。

## 版面
- 畫面寬 1920。
- PC 是內容基準，H5 向 PC 對齊。
- Hero 主視覺為疊圖，可不用 auto layout，但要命名標註。

## 元件
- 常用彩種、Header、按鈕、頁籤、連結、彩種卡片使用元件實例，不手刻。
- 同名並列的「卡片行」×3、「常用彩種」×6 要依內容命名區分。

## 元件清單（Guidelines page）
| 元件 | Variant | 屬性 | 用在 |
|---|---|---|---|
| Button/Primary | State ×5 | Label | Hero「查看走势」 |
| Button/Secondary | State ×5 | Label | Header「在线客服」 |
| Button_Menu | Default／Hover／Active／Pressed／Focus／Disabled | Label | Header 導覽 |
| Tab | Selected=On／Off × State ×5 | Label | 分類頁籤 |
| Link | Size=Small（12px）／Medium（14px）× State ×5 | Label | 「更多 ›」、「编辑」、卡片功能連結 |
| 彩種卡片 | Type=Default | Content（INSTANCE_SWAP） | 開獎卡片，4 個連結位 |
| 倒數膠囊 | State=Default／Urgent | Label | 卡片倒數；長期彩種「x天x时x分x秒」、短期彩種「x分x秒」；寬度跟著文字，padding 左右 8／上下 4 綁 Space 變數 |
| 卡片內容/六合彩・賽車・KENO・時時彩 | — | — | 彩種卡片的內容插槽 |
| Input | Size × State（Default／Focus／Disabled／Error…） | Label | 輸入框 |
| 號碼球_六合 | — | Color、Number | 六合彩號碼球 |
| 號碼球_賽車 | — | Number | 賽車號碼 |
| 下一期開獎 | — | — | Hero 下一期開獎區塊 |
| 彩種Logo | — | Type | 彩種圖示 |

- 彩種卡片只有 `Type=Default` 一個版型，4 個連結位，用不到的連結隱藏，不另做「更多」版型。
- 香港六合彩卡下方 4 個連結左右 padding 40、平均分布，為手調結果，維持現狀。
- 彩種卡片子圖層命名：「內容」（Content 插槽）、「功能連結」（下方 4 個連結）。
- `Content` 插槽依彩種類型替換；號碼球、生肖、統計格文字直接在 instance 上覆寫。
- 倒數剩餘時間很短時用 `State=Urgent`（紅底）。

## 文字
- Hero 48px 標題、32px 倒數數字暫不套 text style（待補 Display 樣式）。

## 待修正（2026-12-17 更新）
- 文字樣式綁外部 Font 變數，需測試後再換。
- 彩種Logo 的 `Type` 屬性值仍是中文，改為英文。
- 賽車號碼、彩種Logo 填色未綁變數。
- Header 左右 padding 240 無對應 Space 變數。
- Hero 48px／32px 暫不套 text style（待補 Display 樣式）。
- 「00分10秒」紅底白字對比 3.91:1，未達 4.5:1。
