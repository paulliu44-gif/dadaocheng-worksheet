LINE 小程式（LIFF）版本｜部署與設定指南
更新日期：2026-01-08

你拿到的是一個「靜態網站」專案：index.html
它已經內建 LIFF SDK，並加了兩個小功能：
- 頁首顯示目前是否在 LINE 內開啟（liffBadge）
- 「LINE 分享到聊天室」按鈕（使用 shareTargetPicker，會把你目前版本的「課堂分享稿」分享出去）

一、先把網頁上線（必須是 HTTPS）
推薦最簡單：GitHub Pages 或 Netlify（免費）
A) GitHub Pages（最常用）
1) 建立一個 GitHub repo（例如 dadaocheng-worksheet）
2) 把本專案中的 index.html 上傳到 repo 根目錄
3) Repo Settings → Pages → Deploy from branch → 選 main / root
4) 取得網址（例如 https://你的帳號.github.io/dadaocheng-worksheet/ ）

B) Netlify（拖拉就好）
1) 到 Netlify 建站
2) 直接把這個資料夾拖進去上傳
3) 取得 https 網址

二、建立 LIFF App（在 LINE Developers）
1) 到 LINE Developers 建立 Provider
2) 建立 Channel（建議選 Messaging API）
3) 進入該 Channel → LIFF → Add
4) 設定：
   - LIFF app name：大稻埕互動式學習單
   - Size：Full（或 Tall）
   - Endpoint URL：填你上線的網址（例如 https://.../ 或 https://.../index.html）
   - Scopes：如果你不需要登入/取資料，可以先不勾 profile
5) 建立後會得到 LIFF ID

三、把 LIFF ID 填回 index.html
打開 index.html，搜尋：
  const LIFF_ID = "YOUR_LIFF_ID";
把 YOUR_LIFF_ID 改成你拿到的 LIFF ID
再重新上傳/部署一次。

四、把「小程式連結」丟到班群
在 LIFF 設定頁可以看到 LIFF URL：
學生點開就是在 LINE 裡使用（像小程式）。

五、常見注意
- 「加入主畫面」：iOS/Android 可以在瀏覽器加入主畫面，但在 LINE 內通常以 LIFF 使用即可。
- 分享按鈕：shareTargetPicker 需要 LINE 版本支援，若按鈕是灰色代表不支援或不在 LINE 內。
- 作答儲存：仍使用瀏覽器 localStorage（同一台裝置/同一個 LINE 內建瀏覽器會保留）。

想加的功能（我也可以幫你加）：
- 交作業一鍵「傳 JSON 到老師的 LINE 官方帳號/群組」（需要額外設定）
- 用 LINE 登入，讓同一個學生在不同手機也能找回作答（要配後端/資料庫）
