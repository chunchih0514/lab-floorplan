# 實驗室平面圖製作器

這是在瀏覽器裡畫實驗室平面圖的工具，所有人畫出來的圖都會是同一種風格。它不需要伺服器、資料庫或帳號，放在 GitHub Pages 上就能用。

## 資料夾裡有什麼

| 檔案 | 用途 |
|---|---|
| `index.html` | 製作器本體 |
| `jspdf.umd.min.js` | 匯出 PDF 用的程式庫（jsPDF 2.5.1） |
| `jspdf-LICENSE.txt` | jsPDF 的授權條款（MIT） |
| `README.md` | 這份說明 |

這幾個檔案要放在同一層資料夾，不要分開。

## 先在自己電腦試用

直接雙擊 `index.html`，它會用瀏覽器打開。畫圖、匯出 PNG、PDF 和 .json 都可以用。

## 上傳到 GitHub 並開成網頁

全程都在 GitHub 網站上操作，不需要安裝任何軟體。大約需要 10 分鐘。

### 1. 註冊 GitHub 帳號

如果還沒有帳號，到 <https://github.com/signup> 註冊。免費帳號就夠用。

### 2. 建立一個新的儲存庫（repository）

1. 登入後，點右上角的 **＋**，選 **New repository**。
2. **Repository name** 填一個英文名稱，例如 `lab-floorplan`。這個名稱會出現在網址裡。
3. 選 **Public**。免費帳號只有 Public 的儲存庫可以開 GitHub Pages。
4. 其他設定不用改，按 **Create repository**。

> Public 的意思是任何人都能看到這些程式檔案。平面圖本身不會被上傳，因為每個人畫的圖只存在自己的瀏覽器裡。

### 3. 上傳檔案

1. 在剛建好的儲存庫頁面，點 **uploading an existing file** 這個連結。如果看不到，就點 **Add file → Upload files**。
2. 把 `index.html`、`jspdf.umd.min.js`、`jspdf-LICENSE.txt`、`README.md` 四個檔案一起拖進頁面。
3. 拉到頁面下方，按綠色的 **Commit changes**。

### 4. 開啟 GitHub Pages

1. 在儲存庫上方點 **Settings**。
2. 左側選單點 **Pages**。
3. 在 **Build and deployment** 底下：
   - **Source** 選 **Deploy from a branch**。
   - **Branch** 選 **main**，旁邊的資料夾選 **/ (root)**，按 **Save**。
4. 等 1 到 2 分鐘後重新整理這一頁，上方會出現 **Your site is live at …** 和一個網址，格式是：

   `https://你的帳號.github.io/lab-floorplan/`

把這個網址傳給實驗室成員，他們用瀏覽器打開就能使用。

### 5. 之後要更新製作器

回到儲存庫首頁，點 **Add file → Upload files**，上傳新版的同名檔案，再按 **Commit changes**。舊檔會被覆蓋。等 1 到 2 分鐘後網頁就會更新，成員已經畫好的圖不會受影響。

## 給實驗室成員的注意事項

- **圖存在哪裡**：平面圖會自動存在當下使用的電腦和瀏覽器裡。換電腦、換瀏覽器，或清除瀏覽器資料後，就看不到原本的圖了。
- **備份和交接**：按左上方「匯入」旁的「匯出」會存成 `.json` 檔，可以在另一台電腦用「匯入」打開，也可以寄給別人繼續修改。重要的圖建議都備份一份。
- **交出成品**：按「匯出 PNG」或「匯出 PDF」。檔名會自動取成「實驗場所編號_實驗場所名稱_日期」。
- **字型**：網頁會從 Google Fonts 載入思源黑體（Noto Sans TC）。沒有網路時會改用電腦內建的中文字型，版面不會亂掉。

## 常見問題

**網址打開是 404？**
剛開啟 Pages 時要等幾分鐘。另外，檔名必須是小寫的 `index.html`，而且要放在儲存庫的最上層，不能放在子資料夾裡。

**按「匯出 PDF」沒有反應？**
確認 `jspdf.umd.min.js` 已經上傳，並且跟 `index.html` 放在同一層。

**可以不要公開嗎？**
可以改成 Private 儲存庫，但需要付費的 GitHub 方案才能開 Pages。另一個做法是不放上網：把整個資料夾壓縮後傳給成員，請他們解壓縮後直接打開 `index.html`。
