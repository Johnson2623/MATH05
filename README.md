# 數學圖解動畫問答 Prompt 產生器 v2（免費版 → Pro 級畫質）

這是一套**零外部依賴**、可直接部署到 **GitHub Pages** 或嵌入 **Google Sites** 的靜態網頁工具包，專為讓 **Gemini 免費版** 也能穩定產出如 Pro 版般精準、流暢且不破圖的數學互動動畫網頁與圖解問答而設計。

## v2 核心升級亮點

1. **「免費版 → Pro 級畫質」強效工程開關（預設開啟）**：自動注入參數化 SVG 座標公式、雙表徵同步聯動、資料驅動防斷尾架構、SVG 防裁切契約與靜默自我檢查。
2. **雙回合模式（`twoturn`）**：把「讀圖驗算＋動畫腳本」與「全力寫程式碼」拆成兩回合，大幅減少免費版常見的算錯、破圖、座標重疊與程式截斷。
3. **4 種模式切換**：雙回合網頁 / 單回合網頁 / 純對話動畫分鏡（ASCII/Unicode 視覺圖解，免開 HTML）/ Live 語音伴學。
4. **60 題全升級工程藍圖**：國小低年級、中高年級、國中各 20 題，每題皆內建 `primitives`（SVG 積木公式）、`motion`（轉場物理）、`dualSync`（雙表徵同步）、`trap`（必考迷思陷阱）與 `control`（滑桿／切換／點擊互動）。
5. **5 鍵免費版救援指令包**：斷尾接續、修白畫面/Bug、修 SVG 裁切重疊、升級 Pro 動畫質感、重新驗算。
6. **設定記憶功能**：自動以 `localStorage`（含 `try/catch` 沙盒保護）記住常用的學段、年級、模式與風格。

## 檔案清單

- `index.html`：主程式 — 數學圖解動畫問答 Prompt 產生器 v2
- `pineapple_cake_math.html`：v2 範例 — 鳳梨酥分數應用題（支援「看顆數 / 看分數比例」雙視角即時同步與修正版防連點重播）
- `MASTER_PROMPTS.md`：獨立萬用母提示詞與 5 句免費版救援指令
- `.nojekyll`：讓 GitHub Pages 略過 Jekyll 處理，直接載入靜態網頁
- `README.md`：本說明文件

## 上傳到 GitHub Pages 步驟

1. 若已有原本的 Repository，可直接進該專案點 **Add file → Upload files**，將解壓縮後的 5 個檔案拖進去覆蓋上傳，按下 **Commit changes** 即可自動升級為 v2！
2. 若為全新建立：點右上角 **「+」→「New repository」**，選 **Public**，上傳解壓縮後的檔案本身（勿連外層資料夾），接著到 **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**。
3. 等待約 1～2 分鐘，開啟 `https://<你的GitHub帳號>.github.io/<專案名稱>/`。
