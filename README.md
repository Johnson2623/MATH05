# 數學圖解動畫問答 Prompt 產生器（小一～國三）

這是一套**零外部依賴**、可直接部署到 **GitHub Pages** 或嵌入 **Google Sites** 的靜態網頁工具包，幫助學生將數學題目圖片搭配專屬 Prompt 交給 Gemini，轉化為圖形動畫與蘇格拉底式互動問答。

## 檔案清單

- `index.html`：主程式 — **數學圖解動畫問答 Prompt 產生器**（內建低年級、中高年級、國中各 20 題，共 60 題常見卡關問題、關鍵字搜尋、分類篩選、最多 3 題複選、指定題號／位置欄位與一鍵複製）
- `pineapple_cake_math.html`：互動動畫解題範例 — 國小五年級分數應用題（鳳梨酥禮盒剩下的幾分之幾）
- `.nojekyll`：避免 GitHub Pages 啟用 Jekyll 編譯，讓靜態網頁原樣快速載入
- `README.md`：本說明文件

## 如何在 GitHub Pages 上執行

1. 登入 GitHub，按右上角 **「+」→「New repository」**。
2. 輸入專案名稱（例如 `math-gemini-prompt`），選擇 **Public**（免費版 GitHub Pages 需為公開），按下 **Create repository**。
3. 在本機**解壓縮這個 ZIP 檔**，點選頁面上的 **「uploading an existing file」**（或 **Add file → Upload files**）。
4. 把解壓縮後的 `index.html`、`pineapple_cake_math.html`、`.nojekyll`、`README.md` 直接拖進專案根目錄，拉到底下按 **Commit changes**。
   > 注意：請上傳解壓縮後的**這幾個檔案本身**，不要連同外層資料夾一起拖進去，否則首頁網址會多一層路徑。
5. 點上方 **Settings** → 左側選單 **Pages**。
6. 在 **Build and deployment → Source** 選擇 **Deploy from a branch**；**Branch** 選擇 `main`、資料夾選 `/ (root)`，按 **Save**。
7. 等待約 1～2 分鐘後重新整理該頁面，上方就會出現你的專屬網址：
   `https://<你的GitHub帳號>.github.io/<專案名稱>/`

## 其他使用方式

- **本機離線開啟**：解壓縮後直接雙擊 `index.html` 即可在瀏覽器使用。
- **嵌入 Google Sites（協作平台）**：直接複製 `index.html` 的完整原始碼，貼到 Google Sites 的「內嵌 → 內嵌程式碼」區塊即可（內建雙重複製備援，相容 iframe 與 iOS Safari）。

## 搭配題目照片的小技巧

- 若整頁考卷有許多題目，建議送出前先在手機相簿或電腦（Windows: `Win + Shift + S`／Mac: `Cmd + Ctrl + Shift + 4`）裁切出單一題目，四周保留約半公分白邊以免切到負號、小數點或幾何代號。
- 若直接上傳整頁考卷，可填寫 `index.html` 中的「**要問圖片中的哪一題？**」欄位（例如 `第 3 題`、`右下角紅圈`），系統會自動把定位指令寫進 Prompt。
