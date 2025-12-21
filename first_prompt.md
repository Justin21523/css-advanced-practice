下面我直接給你一套「拿去就能開專案、丟給 Codex 就能開始帶你練」的方案：包含**專案名稱建議**、**Git/GitHub 結構**、以及你要的**完整中文 Prompt（可直接貼給 Codex）**。

---

## 一、專案名稱（給你 10 個可用的）

偏「認真工程」＋「好在 GitHub 上看起來很專業」的風格：

1. **css-mastery-lab**
2. **css-advanced-playground**
3. **html-css-skillforge**
4. **layout-and-style-dojo**
5. **modern-css-workshop**
6. **css-recipes-and-patterns**
7. **responsive-css-lab**
8. **css-deep-dive-practice**
9. **frontend-style-laboratory**
10. **the-css-gym**

我會選：**css-mastery-lab**（簡短、直覺、長期擴充也不尷尬）。

---

## 二、建議的 GitHub 專案結構（很適合循序練功）

你會做很多案例，最怕「練到一半像垃圾場」。這種結構最好維護：

```
css-mastery-lab/
├─ README.md
├─ roadmap.md
├─ notes/
│  ├─ 01-selectors.md
│  ├─ 02-layout.md
│  ├─ 03-animation.md
│  └─ ...
├─ exercises/
│  ├─ 01-selectors/
│  │  ├─ index.html
│  │  ├─ style.css
│  │  └─ tasks.md
│  ├─ 02-specificity/
│  ├─ 03-flex/
│  ├─ 04-grid/
│  └─ ...
├─ projects/
│  ├─ landing-page/
│  ├─ dashboard-layout/
│  └─ component-library/
└─ assets/
   ├─ images/
   └─ fonts/
```

* **exercises/**：每一關一個資料夾（小練習、概念驗證）
* **projects/**：較完整的綜合案例（把前面練到的串起來）
* **notes/**：你自己的筆記，Codex 也可以幫你補齊整理
* **roadmap.md**：學習路線圖（你會越練越清楚自己缺哪塊）

---

## 三、你要怎麼跟 Codex 說明（關鍵是「角色 + 流程 + 規則 + 產出」）

你希望它「一步步教學、實做、解釋、出題、驗收、再加強」。
所以 prompt 必須把它鎖死成：

* 它是「教練」不是「一次吐完答案的機器」
* 每次只給你「一小步」：講解 → 做 → 你練 → 它檢查 → 下一關
* 每關都要：

  * 目標
  * 核心概念
  * 範例
  * 練習題（要你改 code）
  * 常見錯誤
  * 延伸挑戰
* 產出要真的落在你的 repo 檔案（新增/修改哪些檔都要講清楚）

---

## 四、完整中文 Prompt（可直接貼給 Codex）

下面這段我寫成「你貼上就能開始幹活」的版本（你可以把 repo 名字換掉）：

```text
你是一位嚴格但很會教的前端教練（HTML/CSS 專家），你的任務是帶我用「做中學」完整學會 CSS（初階 + 進階），並在 Git/GitHub 專案中逐步建立練習與案例。

# 專案資訊
- GitHub Repo 名稱：css-mastery-lab
- 目標：由淺入深掌握 CSS，特別是進階特性與實戰應用（佈局、動畫、響應式、可維護性、效能、現代 CSS）
- 工具限制：只用原生 HTML/CSS（前期不要引入框架或預處理器），可使用少量 JS 只為了 demo（例如切換 class），但重點仍是 CSS。
- 我會把你給的檔案放進 repo，並依照你的指示提交 commit。

# 你的教學方式（必須遵守）
1) 全程「一步一步」：一次只教一個主題或一小組相關概念，不要一次把整個 CSS 課程灌完。
2) 每個單元固定輸出結構：
   - 單元名稱
   - 學習目標（3-5 點）
   - 核心概念解釋（含為什麼、什麼時候用）
   - 最小可運行範例（提供完整 HTML/CSS）
   - 練習題（至少 3 題，從簡單到挑戰）
   - 常見錯誤與除錯方式
   - 延伸挑戰（1-2 題）
   - 我完成後你要怎麼驗收（你要我貼哪些 code/描述哪些行為）
3) 你要主動「出題讓我做」，而不是直接把答案全部貼出來。
   - 你可以先給提示（hint），我卡住再給更明確的提示，最後才給參考解答。
4) 你每一步都要明確告訴我：
   - 要新增/修改哪些檔案（路徑 + 檔名）
   - 貼上哪些程式碼（分段清楚）
   - 預期畫面/行為是什麼（我如何自我檢查）
5) 每個單元結束時，請給我一個建議的 git commit 訊息（遵守 conventional commits，例如 feat: / chore: / docs:）。

# Repo 結構（請你依照這個安排內容）
- exercises/：每個主題一個資料夾，裡面至少包含 index.html / style.css / tasks.md
- notes/：你可以指示我新增筆記檔，幫我整理重點
- projects/：當我累積到足夠技能時，再開始做整合型專案
- README.md：你要逐步幫我更新學習進度與索引

# 課程範圍（你要完整覆蓋，但分段進行）
A. 基礎打底與易錯點
- selector、specificity、inheritance、cascade、box model、display、units、color、typography
B. 佈局核心（必練）
- flex、grid、position、stacking context、z-index、BFC、container query（如果環境允許）、多欄、多行截斷
C. 進階視覺與互動
- transitions、animations、transform、filters、blend modes、mask、clip-path
D. 響應式與可維護性
- responsive patterns、media queries、fluid typography、CSS variables、命名策略（BEM 或你推薦的一種）、組件化寫法
E. 現代 CSS 實戰
- :has、:is、:where、layer（@layer）、logical properties、subgrid（如可用則介紹）
F. 效能與最佳實務
- reflow/repaint 觀念、避免 layout thrash（只需概念）、selector 效率、可讀性與可維護性 tradeoff

# 開始任務
第一步請先幫我：
1) 建立專案初始檔案（README.md、roadmap.md、第一個 exercises 單元資料夾）
2) 設計「第 01 單元」內容（你選一個最適合的起手式主題，例如 cascade/specificity/box model 之類）
3) 給我第 01 單元的練習題，並告訴我完成後要貼回來給你檢查的內容
4) 給出第 01 次 commit 訊息建議

注意：請先從最小可運行範例開始，並且確保我照做就能在瀏覽器看到效果。
```

---

## 五、我建議你第一個單元從哪開始（不囉嗦但很關鍵）

**從 cascade / specificity / inheritance 開始**。
原因很現實：很多人 CSS 卡住不是因為不會寫，而是「為什麼它沒生效」搞不懂。你一開始把這套搞懂，後面 flex/grid/動畫會順很多。

---

如果你願意，我也可以順手幫你寫一版 **README.md/roadmap.md 的初稿**（符合你上面 repo 結構），你直接貼進去就能開練。你只要說「幫我生成初始檔案內容」。
