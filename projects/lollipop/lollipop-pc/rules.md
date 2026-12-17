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
| 彩种卡片 | HasMore=False／True | Content（INSTANCE_SWAP） | 開獎卡片 |
| 倒数胶囊 | State=Default／Urgent | Label | 卡片倒數 |
| 卡片内容/六合彩・赛车・KENO・时时彩 | — | — | 彩种卡片的內容插槽 |

- 彩种卡片：香港六合彩用 `HasMore=False`（4 個連結），其他彩種用 `HasMore=True`（3 個連結 + 更多 ›）。
- `Content` 插槽依彩種類型替換；號碼球、生肖、統計格文字直接在 instance 上覆寫。
- 倒數剩餘時間很短時用 `State=Urgent`（紅底）。

## 文字
- Hero 48px 標題、32px 倒數數字暫不套 text style（待補 Display 樣式）。

## 待修正（2026-12-17 檢查）
- 非 4 倍數尺寸：主視覺 767×400／945×400、倒數膠囊寬 122、「+」8×38、統計格寬 128.8。
- 24 個節點座標為小數。
- `balls`、`row` 間距綁外部 `Space/200`，改綁本檔 Space 變數。
- 6 個卡片陰影寫死，改用 effect style。
