<div align="center">

<img src="assets/banner.svg" alt="摩登科技 Modern Tech" width="100%"/>

[中文](README.md) · [English](README.en.md) · [官網](https://modern-tech-4b4g0077-8886s-projects.vercel.app)

</div>

## 示範 · Demo

<div align="center">

<img src="assets/demo.svg" alt="示範 · Demo" width="820"/>

</div>

```mermaid
flowchart LR
    A[教材圖表] --> B[版面解析]
    B --> C[觸覺版面]
    C --> D[壓電致動]
```



# 摩登科技 Modern Tech — 官方網站（靜態版）

純靜態、零 JavaScript、零外部依賴的單頁官網，可直接託管於 GitHub Pages。

- 首頁：`index.html`
- 樣式：`style.css`（單一檔案，含響應式與系統偏好支援）
- 錯誤頁：`404.html`（GitHub Pages 會自動套用於不存在的路徑）
- 圖示與示意圖：`assets/favicon.svg`、`assets/integration-diagram.svg`

## 論文與預印本 · Papers & Preprints

五篇研究論文已於 Figshare 公開發布（預印本，**非同行評審**；模擬與實測在文中分開標明，AI 輔助已揭露）。作者 Te-Wei Ko，Modern Tech, Tainan, Taiwan。ORCID [0009-0003-1348-3558](https://orcid.org/0009-0003-1348-3558)。

| 論文 | DOI |
| :--- | :--- |
| Universal Compilation: A Unified Framework for Cross-Species Signal Translation via a Programmable Matter Interface | [10.6084/m9.figshare.35387482](https://doi.org/10.6084/m9.figshare.35387482) |
| A Programmable Matter Tactile Interface: Piezoelectric Array Shape Rendering for Non-Visual Reading | [10.6084/m9.figshare.35387794](https://doi.org/10.6084/m9.figshare.35387794) |
| Tactile Chart Reading: An Information-Theoretic Model of Chart Comprehension on Refreshable Tactile Displays | [10.6084/m9.figshare.35387863](https://doi.org/10.6084/m9.figshare.35387863) |
| Energy Extraction from a Discrete Time Crystal: A Floquet Model and Its Efficiency Limits | [10.6084/m9.figshare.35387914](https://doi.org/10.6084/m9.figshare.35387914) |
| Can a Photon That Never Arrives Change a Molecule? A Null-Test Bench for Counterfactual Photochemistry | [10.6084/m9.figshare.35387968](https://doi.org/10.6084/m9.figshare.35387968) |

### 純軟體實測（2026-12-18，真跑數字）

- **萬物編譯**：Sharma et al. 2024 抹香鯨 coda 真實數據 8,719 筆，前六類 6,648 筆，kNN 分類準確率 **0.980**（balanced acc 0.927）、最近質心 0.808。分類準不證明語意翻譯，跨物種語意對齊仍缺配對真值。
- **觸覺圖表**：Open-Meteo ERA5 台南 2025 全年逐時氣象 n=8,760，96×40 呈現日均溫 R² **0.960**；二階高度（binary pin）R² 全為負、不可用，多階高度是必要條件。論文模擬值偏樂觀，已據實對照。
- **效能**：觸覺一幀 96×40 中位 **0.265 ms**（VM 實測），遠低於模擬致動刷新週期 11.5 ms，瓶頸在硬體不在軟體。手機/MCU 實機延遲未量。
- 硬體五項指標（行程位移、刷新率、致動電壓、循環耐久、圖表理解提升）仍未量測，產品仍為 PoC。

## 一、檔案結構

```
modern-tech-site/
├── index.html                     首頁（品牌、定位、能力、公司資訊、聯絡）
├── style.css                      全站樣式
├── 404.html                       找不到頁面（樣式內嵌，見下方說明）
├── README.md                      本文件
└── assets/
    ├── favicon.svg                網站圖示
    └── integration-diagram.svg    軟硬整合架構示意圖
```

`404.html` 的樣式採內嵌寫法：GitHub Pages 會在任何不存在的網址上回應這份檔案，
瀏覽器解析相對路徑時會以「請求的網址」為基準，若改用 `style.css` 相對連結，
在多層網址（例如 `/專案/不存在/路徑/`）下會抓不到樣式。內嵌可確保錯誤頁在任何層級都正常呈現。

## 二、本機預覽

直接以瀏覽器開啟 `index.html` 即可，無需建置、無需啟動伺服器、無 npm 安裝。

## 三、部署到 GitHub Pages

1. 在 GitHub 建立新儲存庫，將本資料夾內的 6 個檔案（含 `assets/`）上傳到儲存庫根目錄。
   若使用命令列：

   ```bash
   git init
   git add .
   git commit -m "Modern Tech website"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/<儲存庫名稱>.git
   git push -u origin main
   ```

2. 進入儲存庫 **Settings → Pages**。
3. **Source** 選擇 `Deploy from a branch`，**Branch** 選 `main`、資料夾選 `/ (root)`，按 **Save**。
4. 約 1 分鐘後，網站會發佈於 `https://<你的帳號>.github.io/<儲存庫名稱>/`。

### 自訂網域（選用）

1. 於 **Settings → Pages → Custom domain** 填入網域並儲存（會在根目錄產生 `CNAME`）。
2. 於 DNS 設定：
   - 根網域：`A` 記錄指向 GitHub Pages 的 IP（185.199.108.153、185.199.109.153、185.199.110.153、185.199.111.153）。
   - 子網域：`CNAME` 記錄指向 `<你的帳號>.github.io`。
3. 勾選 **Enforce HTTPS**（憑證簽發可能需要數十分鐘）。

> 本儲存庫未預設任何公司網址或 `CNAME`，避免出現不存在的網址。

## 四、內容邊界

本站僅陳列可公開確認的公司資訊：

| 項目 | 內容 |
| --- | --- |
| 公司名稱 | 摩登科技（Modern Tech） |
| 登記地 | 台南市 |
| 資本額 | 新臺幣 24 萬元 |
| 業務性質 | 軟硬整合、科技類 |
| 負責人 | 柯德瑋（Te-Wei Ko） |
| 電子郵件 | tewei.ko18@gmail.com |
| 電話 | 0981614900 |
| 地址 | 台南市永康區永安二街46號 |

**未放入且不得自行添加**：客戶名單、合作案例與其數據、獎項與認證、統一編號、公司網址、
未經確認的門牌或分機、任何未提供的數字與成效指標。實際專案範圍、時程與費用一律於洽談後確認。

另：其他階段規劃的產品名稱不屬於本公司官網內容，本站不得出現。

## 五、視覺設計規範

- **色彩**：深色系（`#070b0e` / `#0b1116` / `#16232b`）與淺色系（`#ffffff` / `#f2f6f7` / `#e7eff2`）
  交替分區，強調色為 `#6fd8e8`（深底）與 `#0d4f5e`（淺底），兼顧質感與對比。
- **層級**：單一 `h1`；`h2` 為區塊標題並以 `clamp()` 流體縮放；`h3` 為卡片標題。
  區塊以「編號 + 標籤」建立節奏（01 關於／02 能力／03 公司資訊／04 聯絡）。
- **版面**：容器 `max-width: 78rem`；首屏 12 欄式雙欄（文案 + 資訊卡），能力區自動排版卡片格線，
  公司資訊為分格網格，聯絡區為雙欄（聯絡清單 + 表單卡）。
- **質感來源**：CSS 漸層、多層 radial-gradient 光暈、`mask` 網格底紋、層疊陰影、內嵌 SVG 裝飾與示意圖。
  **全部為本地或純 CSS/SVG**，無外部圖片、無外部字體（僅系統字體鏈）、無 CDN、無 `@import`。
- **動效**：首屏以 0.6–0.8 秒單向淡入上移；區塊以 CSS 捲動時間軸（`animation-timeline: view()`）進場，
  不支援的瀏覽器直接顯示內容（漸進增強）；懸停為位移 2–5px 與顏色過場。
  當系統設定 `prefers-reduced-motion: reduce` 時，所有動畫與轉場完全關閉（`animation: none; transition: none`）。
- **響應式**：斷點 `68rem` ／ `52rem` ／ `36rem`，320px 起即可單欄閱讀。

## 六、無障礙（WCAG 2.1 AA）

| 準則 | 作法 |
| --- | --- |
| 2.4.1 跳過區塊 | 每頁第一個可聚焦元素為「跳至主要內容」，指向 `<main id="main" tabindex="-1">` |
| 2.4.7 焦點可見 | 全域 `:focus-visible` 3px 外框，並依所在區塊切換顏色（淺底 `#0d4f5e`／深底 `#9ff0fb`） |
| 2.1.1 / 2.1.2 鍵盤 | 零 JS、無 hover-only 互動、無鍵盤陷阱；導覽、按鈕、表單皆為原生元素 |
| 1.3.1 / 3.3.2 表單 | 三欄位皆有 `<label for>` 對應 `id`，補充說明以 `aria-describedby` 連結，必填欄位標 `required` |
| 1.1.1 非文字內容 | 架構示意圖具描述性 `alt`；品牌標記、裝飾線條等 SVG 標 `aria-hidden="true"` 與 `focusable="false"` |
| 3.1.1 語言 | `<html lang="zh-Hant-TW">`；英文專有名詞以 `.en` 標示 |
| 1.3.1 / 2.4.6 結構 | 單一 `h1`，標題層級不跳級；各 `section` 以 `aria-labelledby` 綁定自身標題 |
| 1.4.4 文字縮放 | 全站 `rem` 與 `clamp()`，瀏覽器放大至 200% 不破版 |
| 1.4.10 重排 | 320px 單欄可用，無水平捲動 |
| 2.3.3 動態 | `prefers-reduced-motion: reduce` 完全關閉動效 |
| 1.4.6 對比偏好 | `prefers-contrast: more` 加深次要文字與框線 |
| 2.5.5 觸控目標 | 導覽連結、按鈕、輸入框最小高度 44–52px |

### 對比度實測值（相對亮度比，皆 ≥ 4.5:1）

| 前景／背景 | 比值 |
| --- | --- |
| 內文 `#101619` / 白 | 18.25:1 |
| 內文 `#101619` / `#f2f6f7` | 16.77:1 |
| 次要內文 `#3f4b53` / 白 | 8.96:1 |
| 次要內文 `#3f4b53` / `#f2f6f7` | 8.24:1 |
| 次要內文 `#3f4b53` / 漸層底 `#eaf1f3` | 7.84:1 |
| 連結 `#0d4f5e` / 白 | 9.14:1 |
| 連結 `#0d4f5e` / `#f2f6f7` | 8.40:1 |
| 區塊標籤 `#0d4f5e` / `#e7eff2` | 7.85:1 |
| 深底內文 `#eef3f5` / `#0b1116` | 16.97:1 |
| 深底內文 `#eef3f5` / 卡片 `#16232b` | 14.34:1 |
| 深底次要 `#bcc9d1` / `#0b1116` | 11.22:1 |
| 深底次要 `#bcc9d1` / 卡片 `#131e24` | 10.02:1 |
| 深底弱化 `#9fb0ba` / `#0b1116` | 8.49:1 |
| 深底弱化 `#9fb0ba` / `#16232b` | 7.17:1 |
| 強調 `#6fd8e8` / `#0b1116` | 11.45:1 |
| 強調 `#6fd8e8` / 卡片 `#131e24` | 10.22:1 |
| eyebrow 文字 `#9ff0fb` / 膠囊底 `#142329` | 12.54:1 |
| 主標題白 `#ffffff` / `#0b1116` | 18.99:1 |
| 主按鈕文字 `#062028` / `#6fd8e8` | 10.17:1 |
| 主按鈕懸停文字 `#04222a` / `#8ee6f3` | 11.65:1 |
| 送出按鈕白字 / `#0d4f5e` | 9.14:1 |
| 送出按鈕懸停白字 / `#08343e` | 13.37:1 |
| 導覽連結 `#d3dee4` / 頁首實底（最差估計 `#262b2f`） | 10.44:1 |
| 示意圖標籤 `#6fd8e8` / `#0b1116` | 11.45:1 |
| 示意圖次要 `#bcc9d1` / `#131e24` | 10.02:1 |
| 示意圖子標籤 `#9ff0fb` / 中層底 `#15252b` | 12.27:1 |
| 高對比偏好：`#1c2529` / 白 | 15.60:1 |

非文字元素（WCAG 1.4.11，門檻 3:1）：

| 元件 | 比值 |
| --- | --- |
| 輸入框邊界 `#6b757c` / 白 | 4.71:1 |
| 輸入框懸停邊界 `#64747d` / 白 | 5.08:1 |
| 卡片邊界 `#54747f` / `#0b1116` | 3.78:1 |
| 卡片邊界 `#54747f` / 卡片底 `#131e24` | 3.38:1 |
| 資訊格線 `#7d888f` / 白 | 3.63:1 |
| 焦點框 `#0d4f5e` / 白 | 9.14:1 |
| 焦點框 `#9ff0fb` / `#0b1116` | 14.77:1 |

## 七、維護

- 修改顏色請直接調整 `style.css` 最上方 `:root` 變數；新增文字請沿用既有標籤結構，
  以維持對比度與層級。
- 新增內容前請先確認前述「內容邊界」，不得加入未提供的事實或數字。
- 本專案無建置流程、無相依套件；修改後直接提交即可。
