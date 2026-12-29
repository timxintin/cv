# 專案進度紀錄（PROGRESS.md）

> 專案：`timxintin/cv`（中英雙語個人履歷靜態網站）
> 正式網址（GitHub Pages）：`https://timxintin.github.io/cv/`
> 規範：每次任務收工後，於最上方新增本次改動紀錄。

---

## 2026-12-29

### R7｜建立 PROGRESS.md 並同步推送
- 新增 `PROGRESS.md` 記錄至今各輪改動，供後續維護與交接使用。
- 確認工作區乾淨、無臨時測試檔，提交並推送至 `https://github.com/timxintin/cv`（`main` 分支）。

### R6｜初始化 Git Repo 並推送至 `timxintin/cv`
- 站內網址（`index.html`、`robots.txt`、`sitemap.xml`、`README.md`）統一更新為 `https://timxintin.github.io/cv/`。
- 初始化本地 Git（`main` 分支），新增 `.gitignore` 排除本地備份檔 `個人履歷網站.html`、`cloudflared*`、`*.log`、`*.tmp` 與截圖檔。
- 推送 6 個公開檔案（`.gitignore`、`.nojekyll`、`README.md`、`index.html`、`robots.txt`、`sitemap.xml`）至 `origin = https://github.com/timxintin/cv.git`（未將 Token 寫入 `.git/config`，無 force push）。
- 備註：GitHub Pages 由使用者至 `https://github.com/timxintin/cv/settings/pages` 手動開啟（Branch：`main` / `/ (root)`）。

### R5｜全螢幕主題連動開場動畫與幾何視覺強化
- 新增全螢幕開場幕布（淺色白底／深色黑底）：`YL` 幾何圓環與菱形 SVG 描線、`00 → 100` 進度條、左右雙門裂開揭露 Hero（約 1.9 秒，支援點擊／`Esc` 跳過、`sessionStorage` 同次瀏覽只播一次、`prefers-reduced-motion` 與列印自動跳過）。
- 新增章節標題遮罩滑入、區塊間捲動描線幾何 SVG 分隔線、學歷作用中卡片左側垂直強調線、經歷條列錯位進場、專案 3D 回正與證照卡 3D 彈簧浮現。
- 實測 1440px／390px 確認證照卡全數 `opacity: 1`、EN 模式 0 中文字、無自訂游標、Hero 姓名維持正常專業大小。

### R4｜驗收 8 項問題全面修復與效能優化
- 修復 `.cert-card` 因 CSS `opacity: 0` 與 `gsap.from` 衝突導致不可見之嚴重問題，全站改為明確 `gsap.fromTo` 並確保 JS 失效時內容預設可見。
- 修正 `.glass-sweep` 層級（移至 `main` 後方且移除 `backdrop-filter`），不遮擋文字。
- 手機 `< 900px` 經歷區 `.stage-wrap` 改為 `position: static` 並隱藏 `.scroll-dial`，完全不遮擋內文。
- 專案區移除會互相覆蓋說明的 sticky 堆疊，改為獨立間距的 3D 捲動浮起卡片。
- 修正學歷左側 sticky 面板同步邏輯（改以視窗 42% 閱讀線比對最近卡片）。
- 全面清查並移除所有主履歷以外的自創引言與描述，文字 100% 對齊主履歷。
- 效能優化：Lenis 改為按需喚醒 RAF（閒置 0 耗電）、移除捲動卡片的 `backdrop-filter`、停用所有無限循環 CSS 動畫。

### R3｜GSAP ScrollTrigger + Lenis 與 Kurogane 設計語彙套用
- 引入 GSAP 3.12.7 + ScrollTrigger + Lenis（CDN），加入各區塊背景色調漸變、方向性導覽底線、左上角 `YL` 幾何徽章、Hero → 學歷雙門展開轉場、學歷 SVG 時間軸描線、語言能力 SVG 圓環與分數跳動。
- 依指示維持正常專業大小的 Hero 姓名並移除自訂準星游標。
- 建立背景 `python -m http.server 8787` 與 `cloudflared` quick tunnel 供手機即時預覽。

### R2｜一般企業 HR 定位改版與對齊主履歷
- 移除演藝相關內容與舞台隱喻，主色系改為沉穩深藍＋暖金點綴。
- 重排資訊架構：Hero 後優先呈現 **01 學歷** 與 **02 語言能力（獨立專區）**，接續經歷、專案、獎項證照、聯絡方式。
- 所有中英文字、學位名稱、日期格式、校名全稱、美式拼寫與證照資訊均對齊主履歷，並確保 EN 模式 0 中文字殘留。
- 另存 `index.html` 並建立 `.nojekyll`、`robots.txt`、`sitemap.xml`、`README.md`。

### R1｜初版體檢與基礎工程升級
- 修復閒置 60fps 空轉、列印 PDF 空白與無障礙 `aria-hidden` 衝突。
- 新增手動深淺色切換、手機漢堡選單、一鍵複製 Email（含 Toast）、列印／PDF 按鈕、SVG Favicon、OG 與 JSON-LD 結構化資料。
