---
title: "總是要先有開始，一個週日晚上，用不到三小時建好了自己的數位大本營"
description: "受《無路之路》啟發，記錄我如何比較架構、買下網域、踩了六個小坑，最後把 Astro v7 網站與電子報系統正式上線的真實過程。"
pubDate: 2026-12-20
pillar: pathless-path
tags:
  - personal-brand
  - website-launch
  - learn-in-public
  - astro
draft: false
featured: false
newsletterSent: false
---

受《無路之路》（*The Pathless Path*）後，心裡一直留著一個念頭：**不要把所有的思考與輸出都留在演算法平台裡，試著累積一個真正屬於自己的空間。**

過去我總覺得這件事得「想清楚定位」才能開始。今晚（2026 年 12 月 20 日）晚上七點半，我決定反過來做——先花一個晚上，藉由 Gemini 的協助，把基礎設施蓋好，移除沒有地方寫作紀錄的藉口，之後再一邊寫、一邊長出輪廓。

## 第一個決定：為什麼選 Astro，而不是 Ghost？

動手前，我比較了兩個高自主權的方案：**Ghost 自架版**與 **Astro 靜態網站＋Cloudflare**。

Ghost 的編輯器很漂亮，原生也內建電子報和會員制，但仔細算完隱藏成本後，發現自架不僅要維護 VPS 主機和資料庫，群發電子報還綁定 Mailgun，光處理設定和防風控就會吃掉不少注意力。

最後我選了 **Astro＋GitHub＋Cloudflare**：

## 買下網域的那一刻，事情突然變真實了

晚上八點多，我在 Cloudflare Registrar 同時查到 `yannic.blog`（$20.20/年）和 `yannic.app`（首年 $8.20，續約 $14.20/年）都還能用一般價格註冊。

想了一下，決定兩個都先收下來：`yannic.blog` 當作寫作與公開筆記的主站，`yannic.app` 留給未來可能會做的 AI 小工具或實驗專案。付款、點擊 ICANN 驗證信的那一刻，這件事就不再只是筆記本裡的想法了。

## 實戰踩到的六個小坑（以及它們教我的事）

真正開始寫 code 到上線，前後花了不到兩個小時，中間當然沒有一路順風：

- Node 版本太舊 — 專案要求 `>=22.23.4`，我裝的是 `v22.17.0`，升級後解決
- `.txt` 陷阱 — 某個設定檔被存成 `.txt`，`BaseLayout.astro` 一直讀不到
- `zsh` 註解之亂 — 複製貼上時 `#` 被當成註解，`command not found` 出現了三次
- Cloudflare Workers 介面 — 預設是 `Build → Compute`，要改成 `Assets` 才能部署靜態網站
- `npx wrangler deploy --assets=dist` — 指令不難，但第一次看到錯誤訊息會愣住
- NewsletterForm.astro — 從 Buttondown 換到 Kit 時，表單元件要手動改 action URL

## 十點整，網站上線了

從七點半發問到晚上十點出頭，現在這個網站已經具備了我需要的全部功能：**自有網域、Markdown 寫作流程、RSS 訂閱、自動部署，以及可以帶著走的電子報名單。**

它現在還很陽春，只有極簡的排版和一篇文章——也就是你正在讀的這一篇。

但這正是我喜歡這個起點的原因：**沒有完美的準備，只有開始動手的紀錄。** 如果你想一起觀察這場實驗接下來會長成什麼樣子，歡迎在下方留下你的 Email。
