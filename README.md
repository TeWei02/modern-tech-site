# 摩登科技 Modern Tech — 官方網站

純靜態網站（HTML + CSS，無框架、無 CDN、無外部字型），可直接部署到 GitHub Pages。

---

## 一、檔案結構

```
modern-tech-site/
├── index.html                     首頁：品牌、定位、能力、公司資訊、聯絡
├── 404.html                       找不到頁面（GitHub Pages 自動採用為 404）
├── style.css                      全站樣式（含響應式、減少動態、高對比偏好）
├── README.md                      本文件
└── assets/
    ├── favicon.svg                網站圖示（SVG）
    └── integration-diagram.svg    整合架構示意圖
```

所有資源皆以相對路徑引用，將整個資料夾放進儲存庫根目錄即可正常運作，
不需要建置流程、不需要 `npm install`，也不需要任何伺服器端程式。

---

## 二、本機預覽

直接用瀏覽器開啟 `index.html` 即可。若想以本機伺服器預覽（行為較接近實際部署）：

```bash
cd modern-tech-site
python3 -m http.server 8000
# 瀏覽 http://localhost:8000
```

---

## 三、部署到 GitHub Pages

### 步驟 1：建立儲存庫

1. 登入 GitHub，點右上角 `+` → **New repository**。
2. Repository name 建議填 `modern-tech-site`（或 `你的帳號.github.io`，見下方說明）。
3. 可見性選擇 **Public**（免費方案的 Pages 需要公開儲存庫）。
4. **不要**勾選初始化 README，建立空儲存庫即可。

### 步驟 2：上傳檔案

方式 A：網頁上傳（不需安裝 Git）

在儲存庫頁面點 **Add file → Upload files**，把 `modern-tech-site` 資料夾**裡面的所有檔案**
（`index.html`、`404.html`、`style.css`、`README.md`、`assets/`）拖進去，
確認 `index.html` 位於儲存庫**根目錄**，再按 **Commit changes**。

方式 B：使用 Git 指令

```bash
cd modern-tech-site
git init
git add .
git commit -m "建立摩登科技官方網站"
git branch -M main
git remote add origin https://github.com/<你的帳號>/<儲存庫名稱>.git
git push -u origin main
```

### 步驟 3：啟用 GitHub Pages

1. 進入儲存庫 → **Settings** → 左側選單 **Pages**。
2. **Source** 選擇 **Deploy from a branch**。
3. **Branch** 選 `main`，資料夾選 `/ (root)`，按 **Save**。
4. 等待約 1 分鐘，頁面上方會出現網址，格式為：

   `https://<你的帳號>.github.io/<儲存庫名稱>/`

5. 若網址結尾是 `<帳號>.github.io`（使用者網站），網站會位於網域根目錄；
   若為專案網站（`<帳號>.github.io/<repo>/`），本站的相對路徑設計同樣可正常運作。

### 步驟 4：確認 404 頁面

`404.html` 放在根目錄時，GitHub Pages 會自動用它回應不存在的路徑，不需額外設定。

---

## 四、自訂網域（選用）

### 情境 A：使用 apex 網域（例如 `example.com`）

1. 在儲存庫根目錄新增名為 `CNAME` 的檔案，內容只有一行網域（不含 `https://`、結尾不加斜線）：

   ```
   example.com
   ```

2. 到網域供應商的 DNS 設定，為 apex 網域建立 4 筆 **A 記錄**，指向 GitHub Pages：

   | 類型 | 名稱 | 值 |
   |---|---|---|
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |

   （若供應商支援，也可改用 `ALIAS` / `ANAME` 指向 `<帳號>.github.io`。）

3. 回到 **Settings → Pages → Custom domain** 填入網域 → **Save**。
4. DNS 生效後（可能數分鐘至 48 小時），勾選 **Enforce HTTPS**。

### 情境 B：使用子網域（例如 `www.example.com`）

1. `CNAME` 檔案內容填 `www.example.com`。
2. DNS 建立一筆 **CNAME 記錄**：

   | 類型 | 名稱 | 值 |
   |---|---|---|
   | CNAME | `www` | `<你的帳號>.github.io` |

3. 同樣在 **Settings → Pages → Custom domain** 填寫並等待驗證，再啟用 **Enforce HTTPS**。

### 注意事項

- 變更自訂網域後，若網址需要固定，建議在 `index.html` 加入 canonical 連結（可依實際網域自行補上）。
- 若同時要 `example.com` 與 `www.example.com` 都能開啟，請將其一設為主要網域，
  另一筆用 DNS 的轉址（或 GitHub Pages 內建的自動導向）處理。
- 網域驗證若失敗，先確認 `CNAME` 檔案內容沒有多餘空白或換行以外的字元。

---

## 五、內容維護

- **文字內容**：直接編輯 `index.html`，各區塊以 `<section>` 分區，並以 `aria-labelledby` 標示標題。
- **配色與字級**：集中在 `style.css` 最上方的 `:root` 變數；修改顏色時請維持正文對比 ≥ 4.5:1。
- **新增頁面**：複製 `404.html` 的頁首／頁尾結構，維持相同的 `skip-link`、`<main id="main">` 與導覽。
- **圖片**：放入 `assets/`，於 `<img>` 補上 `alt`；純裝飾性圖形請用 `alt=""` 或 `aria-hidden="true"`。

### 內容邊界

本站只使用已確認的品牌事實（公司名稱、登記地台南市、資本額新台幣 24 萬元、業務性質軟硬整合／科技類、
負責人柯德瑋、聯絡資訊）。**請勿**加入不在上列範圍的內容，例如公司網址、統一編號、客戶名單、獎項，
以及屬於其他公司或未來階段規劃的產品名稱。

---

## 六、無障礙自檢（WCAG 2.1 AA 對應）

| 項目 | 對應準則 | 實作方式 |
|---|---|---|
| 跳至主要內容 | 2.4.1 | 每頁第一個可聚焦元素為「跳至主要內容」連結，聚焦時滑入顯示，指向 `<main id="main" tabindex="-1">` |
| 語言標示 | 3.1.1 | `<html lang="zh-Hant-TW">`；英文專有名詞以 `<span class="en">` 包裹並以 `lang` 語意區隔呈現 |
| 頁面標題 | 2.4.2 | 各頁 `<title>` 皆包含頁面用途與品牌名 |
| 標題層級 | 1.3.1 / 2.4.6 | 單一 `h1`，其後 `h2` / `h3` 依序遞增不跳級 |
| 語意結構 | 1.3.1 | `header` / `nav` / `main` / `section` / `aside` / `footer` / `dl` / `address` / `figure`+`figcaption` |
| 導覽區標示 | 1.3.1 | `<nav aria-label="主要導覽">`，清單化連結 |
| 可見焦點框 | 2.4.7 | 全域 `:focus, :focus-visible { outline: 3px solid #0f4c5c; outline-offset: 3px }`；深色底按鈕改用白色焦點框加外環 |
| 鍵盤可操作 | 2.1.1 / 2.1.2 | 全站無需滑鼠即可完成瀏覽與表單填寫；未使用 hover-only 互動、無自訂 JS 攔截、無鍵盤陷阱 |
| 對比度 | 1.4.3 | 正文 `#11161a` / 白底 ≈ 16.9:1；次要文字 `#3d474f` ≈ 9.7:1；`#4e5860` ≈ 7.4:1；連結與按鈕 `#0f4c5c` 白底 ≈ 9.1:1、白字對其 ≈ 9.1:1；皆高於 4.5:1 |
| 文字縮放 | 1.4.4 | 全部尺寸使用 `rem` / `clamp()`，瀏覽器放大至 200% 不出現水平捲動、不裁切內容 |
| 響應式重排 | 1.4.10 | 320px 起即以單欄呈現；格線於 60rem / 38rem 斷點重排，無固定寬度容器 |
| 減少動態 | 2.3.3 | `@media (prefers-reduced-motion: reduce)` 關閉平滑捲動並將動畫／轉場時長壓至 0.001ms |
| 提高對比偏好 | 1.4.6 | `prefers-contrast: more` 時加深次要文字與框線顏色 |
| 圖片替代文字 | 1.1.1 | 示意圖 `<img>` 具描述性 `alt`；品牌標誌等裝飾性 SVG 標記 `aria-hidden="true"` 與 `focusable="false"`，避免重複朗讀 |
| 表單標籤 | 1.3.1 / 3.3.2 | 每個欄位以 `<label for>` 對應 `id`；補充說明以 `aria-describedby` 關聯；必填以 `required` 標示由瀏覽器提示 |
| 連結與按鈕文字 | 2.4.4 / 2.4.9 | 連結文字皆有辨識度（未使用「點我」「更多」），`mailto:` / `tel:` 為可讀的真實號碼 |
| 觸控目標 | 2.5.5（AAA 參考） | 導覽連結與按鈕最小高度 44–48px，間距足夠避免誤觸 |
| 狀態訊息 | 4.1.3 | 表單錯誤由瀏覽器原生驗證提示；送出後的郵件視窗由使用者裝置端處理，不依賴腳本 |

### 已人工驗證的操作路徑

1. 以 `Tab` 從頁首開始：跳至主要內容 → 品牌連結 → 4 個導覽連結 → 主要行動按鈕 → 區塊內連結 → 表單三個欄位 → 送出 → 頁尾連結，全程焦點框可見。
2. 以 `Shift + Tab` 反向巡覽順序正確，無焦點漏失。
3. 瀏覽器縮放 200% 與 320px 視窗寬度下，內容不重疊、不截斷、不需水平捲動。
4. 開啟系統「減少動態」後，頁內錨點跳轉改為瞬移，無過場動畫。
5. 表單僅用鍵盤即可完成填寫與送出，標籤與欄位對應正確。

> 建議上線後再以 WAVE、axe DevTools 或 Lighthouse 做一次自動化複核，並以 VoiceOver（macOS）實測朗讀順序。

---

## 七、授權與聯絡

網站內容版權屬摩登科技所有。

- Email：tewei.ko18@gmail.com
- 電話：0981614900
- 地址：台南市永康區永安二街46號
