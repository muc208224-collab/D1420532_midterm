# 2026 網頁設計期中考｜影展專題網站 Vibe Coding 紀錄

## 一、專案資訊
- **專題主題**：大二影展專題介紹《光影漫遊》
- **架構特色**：包含頂部多分頁導覽列（首頁、參展片單、場次與報名）、側邊欄策展資訊、CSS Grid System 版面配置、RWD 行動裝置適應、完整 SEO 與 Open Graph 標籤。
- **檔案配置**：CSS 切割為 `reset.css`、`layout.css`、`components.css`、`rwd.css` 並置於 `css/` 資料夾；所有圖片置於 `images/` 資料夾。

## 二、使用的 Vibe Coding Prompt 指令

### 1. 網站架構與 CSS Grid / RWD 規劃指令
> 「請幫我設計一個大二影展專題介紹網站，包含首頁、參展片單、場次與報名三個 HTML 分頁。版面需具備頂部導覽列、側邊欄與主內容區，請使用 CSS Grid System（grid-template-areas）建構，並將 CSS 拆分成 reset.css、layout.css、components.css、rwd.css 放入 css 資料夾，所有圖片放在 images 資料夾。手機版（820px 以下）請將側邊欄與導覽列改為單欄自適應排列，確保文字與按鈕完整顯示不破版。」

### 2. SEO 與社群分享標籤強化指令
> 「請為我的影展專題 HTML 頁面補上完整的 SEO Meta 標籤（title、description、canonical）以及 Open Graph（og:title、og:description、og:image、og:url、og:type）標籤，並確保 HTML 標籤符合語意化結構（header、nav、aside、main、footer）。」

## 三、人工檢查與調整項目
1. 檢查所有圖片路徑（`images/...`）與樣式表路徑（`css/...`）皆使用相對路徑，並確認檔名大小寫完全一致（避免 Linux 伺服器大小寫區分導致破圖）。
2. 使用 Chrome 開發者工具切換 iPhone / iPad 裝置尺寸測試 RWD 顯示效果，確認分頁切換與側邊欄資訊皆完整呈現。