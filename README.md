# Drip Witness · 點滴見證人

*© 2026-12-14 Han Yu (Heidi) Wang · MIT License · Simulation only — not for patient care · 僅為模擬，不可用於病人照護*

## What I built
Some IV pumps can give the wrong dose while the screen still looks normal and no alarm sounds. I built a simulated second check that doesn't trust the screen: it weighs the IV bag, notices changes nobody at the bedside made, and turns recall notices into plain "do this now" cards.

**Everyday comparison:** like putting a kitchen scale under the IV bag — the screen says how fast it should drip; the scale shows how fast it really does.

![The pump screen keeps saying all is well; the real bag drifts away after the tubing slips; the witness speaks up](images/screen-vs-bag.png)

**Result:** in simulation, it caught almost every quiet failure, usually within minutes, and rarely raised a false alarm.
**Limit:** everything is simulated — no real pump or patient — and small drifts are missed more often.

## Where I'm heading
I worked as a nurse and have hung these bags myself. Next, I want to test the idea with a real bag scale on a practice pump, and ask bedside nurses how a warning should sound at 3 a.m. so it actually helps.

---

## 我做了什麼
有些輸液幫浦會在螢幕看起來正常、也沒響警報的情況下給錯劑量。我做了一個不相信螢幕的模擬「第二道檢查」：秤點滴袋的重量、發現床邊沒人動卻被改的設定，並把召回公告變成白話的「現在該做什麼」小卡。

**生活比喻：** 就像在點滴袋下放一個廚房秤——螢幕說該滴多快，秤告訴你實際滴多快。

**結果：** 在模擬中，它幾乎抓到所有「不響的故障」，通常幾分鐘內，而且很少誤報。
**限制：** 全部是模擬，沒有真幫浦或病人；小幅偏差較常漏掉。

## 接下來的方向
我當過護理師，親手掛過這些點滴。下一步想用真的秤和練習用幫浦測試，並請床邊護理師告訴我，凌晨三點的提醒該怎麼說才真的有幫助。

---

**Contact · 聯絡：** please use this repo's **Discussions** tab · 請到本專案的 **Discussions** 留言。

**Credits · 致謝：** ideas for the failure types came from public U.S. FDA recall notices (summarized in my own words); built with NumPy and Matplotlib. · 故障類型的想法來自美國 FDA 公開召回公告（以我自己的話整理）；使用 NumPy 與 Matplotlib。
