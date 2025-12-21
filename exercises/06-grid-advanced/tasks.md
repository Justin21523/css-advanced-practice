# Unit 06｜Grid Advanced

## 學習目標
1. 理解 `auto-fill/auto-fit`、`minmax()` 的進階搭配。
2. 使用 `grid-auto-flow` 與 `dense` 理解自動排版補洞。
3. 掌握 `repeat()` 的巢狀策略與 `subgrid` 的概念（僅觀念）。
4. 使用 `align-items` / `justify-items` 與 `place-items` 控制對齊。

## 進階概念
- **隱式網格**：超出模板的項目會進入「隱式列/欄」。
- **grid-auto-flow**：控制項目填入順序（row/column/dense）。
- **dense**：會回填空洞，但可能改變視覺順序（需注意可讀性）。
- **justify-items vs align-items**：控制 item 在格子內的水平與垂直對齊。

## 詳細教學
### 1) 隱式網格與 `grid-auto-rows`
```css
.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: 120px;
}
```

### 2) 自動排版與補洞
```css
.board {
  grid-auto-flow: row dense;
}
```

### 3) 進階自適應欄位
```css
.cards {
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
}
```

### 4) 置中控制
```css
.tiles {
  justify-items: center;
  align-items: center;
}
```

## 練習題
1) **隱式列高度**
   - 目標：`.board` 建立 3 欄，超出的項目用固定高度列排下去。
   - 指定區塊：`.board`
   - 提示：`grid-template-columns` + `grid-auto-rows`

2) **補洞效果**
   - 目標：`.board` 中跨欄項目造成空洞時，用 dense 補滿。
   - 指定區塊：`.board`、`.board__item--wide`

3) **對齊控制**
   - 目標：`.tiles` 的方塊內容在格子內水平/垂直置中。
   - 指定區塊：`.tiles`
   - 提示：`place-items: center`

4) **（可選）隱式欄**
   - 目標：使用 `grid-auto-columns` 觀察隱式欄寬度。
   - 指定區塊：`.rail`

## 驗收
- 貼上你修改的 `style.css` 片段。
- 用 1-2 句話說明 `dense` 的利與弊。
- 在 360px 寬度下沒有水平捲軸。
