# 串接指南 ②：GitHub

> 目標：讓 AntiGravity 能把你寫好的網頁／程式／教材推上 GitHub，作為你的「程式碼倉庫」，也是把成果發佈上線的基礎。
> 對應：三師爸 Claude 基本功 EP04、EP05。

## 為什麼要這個
GitHub 是「一桌三櫃」裡的**程式碼櫃**——所有做好的網頁、應用程式都放這裡，之後還能一鍵發佈成網站（GitHub Pages）。

## 課前
- [ ] 已註冊 GitHub 帳號
  - *卡關提醒：註冊時的圖形驗證過不了 → 把畫面截圖貼給 AI，請它指出怎麼解。*

## 步驟（約 9 分鐘）

1. **確認 git 已可用**
   - 對 AntiGravity 說：「幫我確認這台電腦有沒有裝 git，沒有的話幫我裝。」

2. **登入 / 授權 GitHub**
   - 由**你本人**完成 GitHub 登入授權（帳號密碼/瀏覽器授權）。`【授權方式以現場版本為準】`
   - 設定你的 git 使用者名稱與 email（AntiGravity 可代為設定本地 config）。

3. **建立測試 repo 並推送**
   - 對 AntiGravity 說：
     > 「幫我在這個資料夾建一個測試檔 `hello.md`，初始化 git，建立一個 GitHub repo `antigravity-test`，然後 push 上去。」

4. **✅ 驗證**
   - 到 GitHub 網頁打開 `antigravity-test`，看得到 `hello.md` = 成功。

## 之後怎麼用
- 「把這個教學網頁發佈到 GitHub Pages」→ 學員就有一個公開網址。
- 跨電腦接續工作：在另一台 `git clone` 同一 repo 繼續。

## 安全提醒
- 含個資/隱私的內容（學生資料、逐字稿等）請用 **Private repo**，不要公開。
