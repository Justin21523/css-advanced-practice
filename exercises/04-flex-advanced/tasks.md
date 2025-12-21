# Unit 04｜Flex Advanced

## 學習目標
1. 分辨 `flex-basis`、`width`、`min-width` 的優先順序與互動。
2. 熟悉 `flex-wrap` 與 `align-content` 的多列佈局控制。
3. 了解 `flex-shrink` 的實際影響與常見踩雷。
4. 進階應用：`auto margin`、`order` 與內容溢出策略。

## 進階觀念
- **基準寬度**：`flex-basis` 會先決定項目理想寬度，再計算 grow/shrink。
- **width 與 basis**：若同時設定，`flex-basis` 會覆蓋 `width`（除非 `flex-basis: auto`）。
- **min-width 限制**：即使 shrink，`min-width` 也可能阻止縮小造成溢出。
- **多列對齊**：`align-content` 只在「有多列」時生效，控制列與列之間的分布。

## 練習題
1) **卡片最小寬度策略**
   - 目標：`.product` 等寬排版，最小 220px，螢幕變窄時能換行不溢出。
   - 指定區塊：`.product-row`、`.product`
   - 提示：`flex: 1 1 220px` + `flex-wrap: wrap`
   - 教學步驟：
     1. 讓 `.product-row` 成為 flex 容器並允許換行。
     2. 用 `gap` 統一間距，避免使用 `margin` 疊加。
     3. 設定 `.product` 為 `flex: 1 1 220px`，確保最小寬度與等寬分配。
     4. 若出現溢出，先檢查是否有 `min-width` 或固定 `width` 阻擋縮小。

2) **基準寬度與縮小行為**
   - 目標：`.feature` 有固定基準 260px，但窄螢幕仍可縮小。
   - 指定區塊：`.feature-row`、`.feature`
   - 提示：設定 `flex-basis` 與 `min-width` 的差異。
   - 教學步驟：
     1. 讓 `.feature-row` 成為 flex 容器，設定 `gap` 方便觀察。
     2. 在 `.feature` 上使用 `flex-basis: 260px` 建立基準寬度。
     3. 確認 `flex-shrink` 不為 0，讓窄螢幕能縮小。
     4. 刻意不要設定 `min-width: 260px`，避免縮小被限制。

3) **多列對齊**
   - 目標：`.badge-row` 產生兩列時，列與列之間平均分配空間。
   - 指定區塊：`.badge-row`
   - 提示：用 `align-content: space-between`，並確保有多列。
   - 教學步驟：
     1. 讓 `.badge-row` 成為 flex 容器，並開啟 `flex-wrap: wrap`。
     2. 設定 `gap` 控制徽章間距。
     3. 使用 `align-content: space-between` 讓多列平均分配高度。
     4. 若只有一列，看不到效果，請縮小視窗觸發換行。

4) **（可選）閱讀順序與視覺順序**
   - 目標：把 `.order__meta` 放到視覺最後，但維持 DOM 順序。
   - 指定區塊：`.order`、`.order__meta`
   - 提示：使用 `order`，但保留可讀性。
   - 教學步驟：
     1. 先把 `.order` 設成 flex 容器並對齊。
     2. 給 `.order__meta--highlight` 設定較大的 `order`，讓它視覺最後。
     3. 保留 DOM 原順序，避免影響螢幕閱讀器。

## 驗收
- 貼上你修改的 `style.css` 片段。
- 用 1-2 句話說明你如何避免溢出與維持可讀性。
- 在 360px 寬度下沒有水平捲軸。
