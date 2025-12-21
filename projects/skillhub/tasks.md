# SkillHub｜總練習小專案

## 專案目標
用你已學過的內容完成一個小型儀表板網站，涵蓋：
- cascade / specificity / inheritance
- box model / display / units
- flex（對齊、等寬、wrap）
- grid（自適應欄位、跨欄、areas、dense）
- RWD（斷點與 clamp）

## 我已提供
- `index.html`：完整結構
- `style.css`：基礎視覺風格與元件樣式

## 你必須完成的部分（重點）
1) **Header 佈局（Flex）**
   - 目標：品牌左、導覽中、按鈕右，且垂直置中
   - 作用區塊：`.site-header`、`.site-header__nav`、`.site-header__actions`
   - 提示：`margin-left: auto` 或 `justify-content: space-between`

2) **Hero 雙欄（Grid）**
   - 目標：文字區與面板區形成兩欄，窄螢幕堆疊
   - 作用區塊：`.hero`
   - 提示：`grid-template-columns: 1.2fr 0.8fr`

3) **Stats 等寬與換行（Flex）**
   - 目標：`.stat` 等寬，窄螢幕可換行
   - 作用區塊：`.stats`、`.stat`
   - 提示：`flex: 1 1 180px` + `flex-wrap`

4) **Course Grid（Grid 自適應）**
   - 目標：桌面多欄、窄螢幕自動變少
   - 作用區塊：`.course-grid`
   - 提示：`repeat(auto-fit, minmax(220px, 1fr))`

5) **重點卡跨欄**
   - 目標：`.course-card--feature` 橫跨兩欄
   - 作用區塊：`.course-card--feature`

6) **Dashboard Areas（Grid Areas）**
   - 目標：主區塊與側欄分開排版，小螢幕改為單欄
   - 作用區塊：`.dashboard`、`.dashboard__main`、`.dashboard__aside`

7) **RWD 斷點**
   - 目標：在 600px 以下堆疊、間距調整、字級保持可讀
   - 提示：使用 `@media (max-width: 600px)`

## 進階加分（可選）
- **dense 補洞**：在 `.course-grid` 使用 `grid-auto-flow: dense`
- **更乾淨的繼承**：把重複的 `color` / `font-size` 移到外層

## 驗收
- 360px 寬度下沒有水平捲軸
- 主要區塊在桌面/手機都清楚
- 說明你用到的 flex 與 grid 策略
