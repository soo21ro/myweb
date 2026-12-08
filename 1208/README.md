# 山歌簿 Songbook

客語拼音對照與歌曲創作靈感網頁。純 HTML、CSS、JavaScript 製作，無需安裝套件，可直接部署至 Vercel。

## 本機預覽

直接以瀏覽器開啟 `index.html`，或在專案資料夾啟動任何靜態檔案伺服器。

## 部署到 Vercel

將此資料夾推送至 GitHub，在 Vercel 匯入該 repository。Framework Preset 選 Other，Build Command 留空，Output Directory 設為 `.`。

## 內容說明

- 拼音對照表目前是介面示例資料，採用近似客語拼音與調號的展示方式，不是完整或權威字典。實際拼寫、調值及詞彙讀音會依腔調和地區不同，正式使用前請由客語教師或在地說話者校訂。
- 歌詞段落為創作草稿示意，可在 `script.js` 編輯詞條、主題、曲風及範例歌詞。
- 音樂 Prompt 由瀏覽器端依選項組合，沒有呼叫外部 AI API。
