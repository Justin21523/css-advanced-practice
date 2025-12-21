# Unit 05｜Grid Basics

## 學習目標
1. 理解 grid container 與 grid item 的角色差異。
2. 熟悉 `grid-template-columns`、`grid-template-rows` 與 `gap`。
3. 會用 `fr`、`minmax()`、`repeat()` 建立彈性欄位。
4. 理解 `grid-column` / `grid-row` 的跨欄與定位。

## 核心概念
- **Grid 是 2D**：同時控制列與欄，適合版面骨架。
- **fr 單位**：在可用空間中分配比例。
- **minmax()**：用最小/最大界線保護欄位尺寸。
- **auto-fit/auto-fill**：自動填滿欄位，常用於卡片自適應。

## 詳細教學
### 0) Grid 心智模型
- 先想「欄與列」：先畫出欄數與列數。
- 再想「間距」：用 `gap` 統一控制。
- 最後才做「跨欄/跨列」與特例調整。

### 0.5) Grid 運作原理（重點理解）
- **先有格線**：`grid-template-columns` 與 `grid-template-rows` 先建立「格線」。
- **再放項目**：每個 item 依序放入格子（自動排版）。
- **自動排版**：當你沒有指定位置時，Grid 會依 DOM 順序填入。
- **跨欄/跨列**：指定 `grid-column` / `grid-row` 改變占用的格線範圍。

### 0.6) Grid Line 與 Grid Track
- **Grid line**：格線（分隔線）。
- **Grid track**：格線之間的區域（就是欄與列）。
- `repeat(3, 1fr)` 代表有 3 個 track，會產生 4 條 line。

### 0.7) Auto-placement 規則
- 預設從左到右、由上到下依序填入。
- 若指定跨欄，後續項目會跳到下一個可用位置。
- 可用 `grid-auto-flow: dense` 讓空洞被補滿（但可能改變視覺順序）。

### 0.8) 常見單位與比例
- `fr`：可用空間比例分配。
- `%`：相對於容器可用寬度。
- `minmax()`：給「最低保障 + 最大彈性」。

### 0.9) auto-fit / auto-fill 的實際差異
- **auto-fit**：空欄會被壓縮，卡片撐滿列。
- **auto-fill**：空欄保留，可能留下空白軌道。
- 用途：卡片自適應通常選 `auto-fit`。

### 1) 建立 Grid 容器
```css
.grid {
  display: grid;
  gap: 12px;
}
```

### 2) 欄位設定
基本三欄：
```css
.grid {
  grid-template-columns: repeat(3, 1fr);
}
```

### 3) 彈性欄位
自動縮放的卡片欄：
```css
.grid {
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
}
```

### 4) 跨欄/跨列
指定項目跨兩欄：
```css
.card--wide {
  grid-column: span 2;
}
```

### 5) auto-fit vs auto-fill
- `auto-fit`：會把空欄壓縮為 0，讓項目撐滿。
- `auto-fill`：會保留空欄位置，視覺上可能留空。
- 卡片自適應通常選 `auto-fit`。

### 6) 列高與自動列
- `grid-auto-rows` 控制「自動生成列」的高度。
- 搭配圖片牆固定高度會更整齊。
```css
.gallery {
  grid-auto-rows: 120px;
}
```

### 7) 常見踩雷
- 忘了 `display: grid` 會讓其他設定無效。
- `minmax()` 最小值太大會造成溢出。
- 跨欄卡片在窄螢幕可能超出，需搭配 media 或自適應欄位。

### 8) 小型觀察練習（理解原理）
1. 把 `.grid-cards` 的 `auto-fit` 改成 `auto-fill`，觀察空欄是否保留。
2. 把 `minmax(200px, 1fr)` 的最小值改成 `280px`，看看小螢幕是否溢出。
3. 對 `.card--feature` 加 `grid-column: span 2`，觀察後續項目如何重新排位。

## 練習題
1) **自適應卡片列**
   - 目標：`.grid-cards` 在桌面三欄，窄螢幕自動縮成二欄/一欄。
   - 指定區塊：`.grid-cards`
   - 提示：`repeat(auto-fit, minmax(200px, 1fr))`

2) **跨欄重點卡**
   - 目標：`.card--feature` 橫跨兩欄，其他卡片保持單欄。
   - 指定區塊：`.card--feature`

3) **圖片牆**
   - 目標：`.gallery` 形成 4 欄，並用 `grid-auto-rows` 建立固定列高。
   - 指定區塊：`.gallery`

4) **（可選）區域命名**
   - 目標：`.dashboard` 用 `grid-template-areas` 排版主內容與側欄。
   - 指定區塊：`.dashboard`、`.dashboard__main`、`.dashboard__aside`

## 驗收
- 貼上你修改的 `style.css` 片段。
- 在 360px 寬度下沒有水平捲軸。
