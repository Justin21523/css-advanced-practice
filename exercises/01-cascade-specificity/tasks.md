# 單元 01｜Cascade / Specificity / Inheritance

## 學習目標
1. 讀懂 cascade 順序：來源、重要性、順序、特定性。
2. 分辨 specificity：`id > class > element`，以及行內樣式的權重。
3. 知道哪些屬性可繼承，利用繼承減少重複樣式。
4. 能用一致的命名與選擇器策略避免意外覆蓋。

## 核心概念
- **Cascade 三鍵**：來源 (user agent < 作者 < 使用者)、重要性 (`!important`)、順序（後者覆蓋前者）。
- **Specificity 值**：inline > `#id` > `.class`/偽類 > `tag`/偽元素；通配 `*` 和 `:where()` 不累加權重。
- **繼承**：排版/文字相關屬性通常可繼承（color、font、line-height）；盒模型/位置相關通常不可繼承（margin、padding、width）。
- **策略**：避免深度巢狀；用 BEM/utility 分層；用 `:where()` 包裹低權重選擇器；慎用 `!important`。

## 最小可運行範例
- 檔案：`exercises/01-cascade-specificity/index.html` + `style.css`
- 預覽：`python -m http.server 8000` 後開 `http://localhost:8000`

## 練習題
1) **觀察 cascade**：打開頁面，確認卡片標題是深藍色、段落是灰色、按鈕是亮綠。閱讀 `style.css` 中 `.hero .cta` 與 `.cta.primary` 的規則，解釋為何是這個配色。  
2) **調整 specificity**：將主按鈕的文字顏色改為深色 (#0f172a) 但保留背景色。禁止使用 `!important`，請用更高但合理的選擇器（提示：父層加 class）。  
3) **利用繼承減少重複**：目前卡片內標題與段落都有 `font-family`。把字體宣告移到可被繼承的最小範圍，刪除重複設定，確保版面不變。  
4) **延伸（可選）**：新增一個「警告」按鈕（黃底、深字、黑邊），嘗試用 BEM modifier（如 `.cta--warning`）並觀察與 `.cta.primary` 的交互。

## 常見錯誤與排查
- 只用 `!important` 解決：會掩蓋真正的權重問題，應先檢查選擇器層級與宣告順序。
- 深層巢狀導致高權重：若 `.page .main .hero .cta` 仍被覆蓋，檢查是否有更特殊的 class 或 inline style。
- 移除重複樣式後版面跑掉：確認移到可繼承的父層（如 `body` 或 `.card`）而非不會被繼承的屬性。

## 驗收
- 請貼上更新後的 `style.css` 相關片段（含你調整的選擇器），並用 1-2 句解釋為何能覆蓋原本樣式。
- 提供頁面截圖或描述：按鈕新顏色、文字字體維持原設計。
- 簡短說明你放置繼承屬性的邏輯（放哪裡、為何）。

## 建議 commit 訊息
`feat: add cascade and specificity starter unit`
