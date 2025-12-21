# Unit 03｜Flex Layout

## 學習目標
1. 了解 flex container 與 flex items 的角色差異。
2. 熟悉主軸/交叉軸與 `justify-content`、`align-items`、`gap` 的用途。
3. 用 `flex`（grow/shrink/basis）控制項目寬度與換行。
4. 透過 `margin-left: auto`、`order`、`align-self` 做單一項目對齊。

## 核心概念
- **主軸 vs 交叉軸**：`flex-direction` 決定主軸方向；`justify-content` 控主軸分配，`align-items` 控交叉軸對齊。
- **flex 三要素**：`flex-grow`（放大）、`flex-shrink`（縮小）、`flex-basis`（基準寬度）。
- **常用技巧**：`gap` 做一致間距；`margin-left: auto` 把後方項目推到最右；`align-self` 單獨調整某一項。

## 詳細教學
### 1) Flex 容器與項目
- 容器：設定 `display: flex` 的元素。
- 項目：容器內的直接子元素（只有直屬子層會被排成 flex）。

```css
.container {
  display: flex;
}
```

### 2) 主軸/交叉軸與對齊
- `flex-direction: row` 時，主軸是水平，交叉軸是垂直。
- `justify-content` 控主軸的分配方式（起點/中間/兩側分散）。
- `align-items` 控交叉軸的對齊方式（上/中/下）。

常見組合：
```css
.container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}
```

### 3) flex-grow / flex-shrink / flex-basis
- `flex-grow`：可用空間分配比例（0=不長大）。
- `flex-shrink`：空間不足時縮小比例（1=可縮）。
- `flex-basis`：項目理想的基準寬度。

常用簡寫：
```css
/* 等寬卡片，最小 180px，可換行 */
.item {
  flex: 1 1 180px;
}
```

### 4) 單一項目對齊技巧
- `margin-left: auto`：把自己推到最右（前面剩餘空間都歸它）。
- `align-self`：只改單一項目的交叉軸位置。
- `order`：只改視覺順序，不改 DOM 順序（慎用）。

```css
.actions {
  margin-left: auto;
}
```

### 5) 換行與避免溢出
- 項目過多時，使用 `flex-wrap: wrap`。
- 搭配 `min-width` 或 `flex-basis` 控制換行門檻。

```css
.row {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}
```

### 6) 心智模型
- 先決定主軸方向。
- 再決定主軸分配（`justify-content`）。
- 最後決定交叉軸對齊（`align-items`）。

## 最小可跑範例
- 檔案：`exercises/03-flex-layout/index.html` + `style.css`
- 預覽：`python -m http.server 8000` 後開 `http://localhost:8000`

## 練習題
1) **工具列對齊**
   - 目標：品牌在左、導覽在中、按鈕在最右且垂直置中。
   - 指定區塊：`.toolbar`、`.toolbar__nav`、`.toolbar__actions`
   - 限制：請用 `flex` 與 `gap` 解決，避免用 `position`。

2) **等寬統計卡片**
   - 目標：`.stat` 在桌面等寬排列，窄螢幕可換行且不溢出。
   - 指定區塊：`.stats`、`.stat`
   - 提示：嘗試 `flex: 1 1 180px` 或類似設定。

3) **媒體列內容對齊**
   - 目標：縮圖、標題與按鈕同列，按鈕靠最右。
   - 指定區塊：`.media`
   - 提示：`margin-left: auto` 很好用。

4) **（可選）晶片間距**
   - 目標：讓 `.chip-row` 的間距由 `gap` 控制，移除 `.chip` 的外距。
   - 指定區塊：`.chip-row`、`.chip`

## 驗收
- 貼上你修改的 `style.css` 片段。
- 用 1-2 句話說明每題你選擇的 flex 策略。
- 在 360px 寬度下沒有水平捲軸。
