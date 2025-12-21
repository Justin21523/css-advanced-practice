# 單元 02｜Box Model / Display / Units

## 學習目標
1. 釐清 content/padding/border/margin 對尺寸與間距的影響。
2. 了解 `box-sizing` 差異，避免計算寬度時超出容器。
3. 熟悉常用 `display`：block、inline、inline-block、flex（本單元僅作對照）。
4. 選擇適合的長度單位：px、%/vw/vh、rem、`clamp()`。

## 核心概念
- **標準盒模型**：實際佔位 = content + padding + border + margin；`box-sizing: border-box` 會把 padding/border 計入設定的寬度。
- **display 差異**：block 會獨佔一行且可設定寬度；inline 不可設定寬高且 margin 僅左右生效；inline-block 可設定尺寸又不強制換行；flex 讓子元素在主軸排列並可撐開。
- **單位選擇**：`px` 精確、`rem` 隨根字體縮放、`%/vw/vh` 隨容器或視窗變化、`clamp(min, preferred, max)` 提供自適應區間。
- **行距與內距**：用 padding 撐開點擊區域，比單純調整 line-height 更可控。

## 最小可運行範例
- 檔案：`exercises/02-box-model-display/index.html` + `style.css`
- 預覽：`python -m http.server 8000` 後開 `http://localhost:8000`

## 練習題
1) **固定寬度卡片超框**：現在 `.card--tight` 的寬度在桌機仍有水平捲軸。調整盒模型與內距，讓卡片寬度恰好 320px（含 padding/border），且不產生水平捲軸。不得移除邊框。  
2) **行內元素間距**：將 `.pill` 改為適合在同一行展示的顯示模式，讓其寬高可調、橫向排列並保留間距，避免因空白字元造成多餘間隙。  
3) **自適應主標題**：使用 `clamp()` 讓 `.hero__title` 在手機、桌機皆可讀：最小 28px、理想 6vw、最大 44px。  
4) **可選延伸**：把 `.pricing__item` 改為 flex 版本，讓價格與按鈕在同一水平行，並保持垂直對齊；同時用 `%` 或 `rem` 微調內距，確保在 360px 手機寬仍不擁擠。

## 常見錯誤與排查
- 忘記加 `box-sizing: border-box` 導致設定的寬度不含 padding/border。  
- 誤用 inline 導致 padding 不生效、寬度無法設定。  
- `clamp()` 參數順序錯（min ≤ preferred ≤ max），或缺少單位。  
- 在 flex 內使用 `width: 100vw` 造成溢出，應以 `%` 針對容器。

## 驗收
- 貼出你修改的 CSS 片段（特別是盒模型設定、display 變更與 `clamp()`）。  
- 說明如何避免溢出、為何選用特定單位。  
- 附上螢幕截圖或描述：桌機寬與約 375px 寬下的按鈕/卡片狀態。

## 建議 commit 訊息
`feat: add box model and display unit exercises`
