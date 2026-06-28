# 串接指南 ③：Padlet MCP

> 目標：把 Padlet 串接成 AntiGravity 能操控的工具，之後用一句話就能建課程牆、分區、投票、貼 AI 插圖。
> 對應：三師爸 AntiGravity 基本功 EP07（全面接管 Padlet）。

## 先懂一個詞：MCP
**MCP（Model Context Protocol）= 幫你的 AI 多裝一個它本來不會的「外掛技能」。**
把 Padlet 接成 MCP 之後，AntiGravity 就能像操作自己的工具一樣操控你的 Padlet——你只要用自然語言講。

## 課前
- [ ] 已註冊 Padlet 帳號

## 步驟（約 8 分鐘）

1. **打開 AntiGravity 的 MCP 設定**
   - 進到 AntiGravity 的設定 → MCP / 工具串接區。`【MCP 設定路徑以現場版本為準】`

2. **加入 Padlet MCP server**
   - 新增一個 Padlet 的 MCP server，並依指示填入連線資訊 / 授權你的 Padlet 帳號。
   - 可能需要 **Padlet API Key / 授權**。`【取得方式與欄位以現場版本為準】`

3. **重新載入 / 確認工具已出現**
   - 設定後讓 AntiGravity 重新讀取工具，確認 Padlet 工具已可用。

4. **✅ 驗證**
   - 對 AntiGravity 說：
     > 「用 Padlet 幫我建一個測試牆，標題『AntiGravity 研習測試』。」
   - 登入 Padlet 看是否出現這面牆 = 成功。

## 之後怎麼用（課程牆自動化）
- 「幫我建一個課程牆，分『課前資源／體驗區／作業展示／提問回饋』四區，並各放一段說明。」
- 「在作業展示區開一個投票，讓學員票選最喜歡的成果。」
- 「幫每一區配一張 AI 插圖。」

## 疑難排解
- 工具沒出現：確認 MCP server 設定正確、已重新載入、授權未過期。
- 權限不足：確認 Padlet 帳號方案是否支援該動作。
- *MCP 對新手較抽象，建議講師現場先示範一次完整流程，再讓學員跟做。*
