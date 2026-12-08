# 客韻聲林 — 客語拼音對照與歌曲創作靈感工作站

純 HTML、CSS、JavaScript 的靜態單頁應用程式，無建置步驟、無外部 API。可直接開啟 `index.html`；Google Fonts 載入失敗時會使用系統字型。

## 專案結構

```text
.
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   └── data.js
└── README.md
```

## 功能

- 五腔選單、詞彙即時搜尋與聲母／韻母／聲調篩選；含 50 組詞彙卡片及瀏覽器語音合成。
- 客語歌曲企劃生成器：主題、曲風、腔調、情緒參數，生成故事、歌詞、拼音、意譯和 Suno／Udio 英文 Prompt。
- 押韻字庫、客語拼音調值曲線示意、localStorage 創作筆記本與 TXT 匯出。
- 桌機雙欄與手機單欄版面、深色模式。

## 拼音資料說明

客語拼音方案以教育部《客家語拼音方案》為設計依據，四縣腔拼音、詞形及 IPA 欄位在此作為學習示例。教育部教學資料列出的四縣腔常見調值包含陰平 24、陽平 11、上聲 31、去聲 55、陰入 2、陽入 5；網頁曲線只呈現簡化調型。五腔並非以相同拼音簡單替換即可完整轉換：資料中海陸腔選單目前沿用部分四縣腔示例，大埔、饒平、詔安腔也尚未逐詞校訂，頁面會標示參考／待校。日語假名、韓語諺文在不同客語發音之間沒有唯一對應，故不假造其逐詞轉寫。此版不提供這兩者欄位。正式教學、出版或錄音前，請以教育部客家語辭典、腔調字典與母語者逐詞確認字音、聲調、IPA、白話字和例句；中文注音、漢語拼音及白話字欄位僅供近似比照，並非標準轉寫。入聲與連讀變調需依實際腔調、語流及母語者判斷。參考：[哈客網路學院客語音標簡介](https://elearning.hakka.gov.tw/hakka/pinyin)、[教育部客語能力認證拼音教材](https://elearning.hakka.gov.tw/hakka/files/downloads/15.pdf)。

語音按鈕使用瀏覽器 `SpeechSynthesis` 的國語語音作為示範，不是客語 TTS。網頁不會把使用者草稿傳送至伺服器；資料儲存在目前瀏覽器的 `localStorage`。

## 本機使用

下載或 clone 本專案後，直接用瀏覽器開啟 `index.html`。也可以使用任何靜態 HTTP 伺服器預覽；不需要安裝 Node.js、套件或編譯工具。

## GitHub 推送

先在 GitHub 建立一個空 Repository，將下方 `<你的 GitHub 使用者名稱>` 和 `<Repository 名稱>` 換成實際值：

```bash
cd HW01
git init
git add .
git commit -m "Build Hakka Sound & Song Lab"
git branch -M main
git remote add origin https://github.com/<你的 GitHub 使用者名稱>/<Repository 名稱>.git
git push -u origin main
```

若此資料夾已經有 Git Repository，略過 `git init`，先用 `git status` 查看目前狀態；如已設定遠端，略過 `git remote add origin ...`。

## 部署至 Render Static Site

1. 登入 [Render Dashboard](https://dashboard.render.com/) 並將 GitHub 帳號連線。
2. 選 **New + → Static Site**，選取剛推送的 Repository。
3. 設定 **Branch** 為 `main`、**Root Directory** 留白、**Build Command** 留白、**Publish Directory** 填 `.`。
4. 選擇免費方案，按 **Create Static Site**。等待部署完成後，Render 會提供 `https://<名稱>.onrender.com` 公開網址。
5. 後續推送到 `main` 時 Render 會自動重新部署。
