# Drip Witness · 點滴見證人

*© 2026-12-14 Han Yu (Heidi) Wang · All rights reserved · Simulation only — not for patient care · 僅為模擬，不可用於病人照護*

## What I built
Some IV pumps can give the wrong dose while the screen still looks normal and no alarm sounds. I built a simulated second check that doesn't trust the screen: it weighs the IV bag, notices changes nobody at the bedside made, and turns recall notices into plain "do this now" cards.

**Everyday comparison:** like putting a kitchen scale under the IV bag — the screen says how fast it should drip; the scale shows how fast it really does.

![The pump screen keeps saying all is well; the real bag drifts away after the tubing slips; the witness speaks up](images/screen-vs-bag.png)

**Quieter rooms, and real breaks:** nurses say pumps are loud and can't reach their phone. So warnings go quietly to the nurse's phone first (room, pump and medicine — never the patient's name), then to a buddy nurse if no one answers. A nurse can tap "on break" and her pumps go to the buddy nurse, so the break stays a break. If a phone is on silent, dead or out of signal, the message moves on to the next nurse right away, and the most urgent warnings can ring through silent mode.

**Result:** in simulation, it caught almost every quiet failure, usually within minutes, rarely raised a false alarm, and let the rooms stay nearly silent.
**Limit:** everything is simulated — no real pump, patient or phone system — small drifts are missed more often, and only nurses can say whether it really feels calmer.

## Where I'm heading
I worked as a nurse and have hung these bags myself. Next, I want to test the idea with a real bag scale on a practice pump, and ask bedside nurses how a warning should sound at 3 a.m., and how many phone messages a night is too many.

---

## 我做了什麼
有些輸液幫浦會在螢幕看起來正常、也沒響警報的情況下給錯劑量。我做了一個不相信螢幕的模擬「第二道檢查」：秤點滴袋的重量、發現床邊沒人動卻被改的設定，並把召回公告變成白話的「現在該做什麼」小卡。

**生活比喻：** 就像在點滴袋下放一個廚房秤——螢幕說該滴多快，秤告訴你實際滴多快。

**更安靜的病房，真正的休息：** 護理師說幫浦太吵，又沒辦法傳訊息到手機。所以提醒會先安靜地傳到負責護理師的手機（只寫房號、幫浦和藥名，不寫病人姓名），沒人回應再轉給搭檔護理師。護理師按一下「休息中」，她的幫浦就先交給搭檔，休息時間才真的是休息。如果手機靜音、沒電或沒訊號，訊息會立刻轉給下一位護理師，最緊急的提醒還能穿過靜音模式響起。

**結果：** 在模擬中，它幾乎抓到所有「不響的故障」，通常幾分鐘內，很少誤報，病房幾乎可以保持安靜。
**限制：** 全部是模擬，沒有真幫浦、病人或手機系統；小幅偏差較常漏掉，護理師是否真的比較輕鬆，要問護理師才知道。

## 接下來的方向
我當過護理師，親手掛過這些點滴。下一步想用真的秤和練習用幫浦測試，並請床邊護理師告訴我，凌晨三點的提醒該怎麼說，一晚收到幾則訊息會太多。

---

**Contact · 聯絡：** please use this repo's **Discussions** tab · 請到本專案的 **Discussions** 留言。

**Credits · 致謝：** ideas for the failure types came from public U.S. FDA recall notices (summarized in my own words); built with NumPy and Matplotlib. · 故障類型的想法來自美國 FDA 公開召回公告（以我自己的話整理）；使用 NumPy 與 Matplotlib。

---

**Proof of authorship · 作者證明**
On 2026-12-15 the full private project had this fingerprint. It reveals nothing about the work, but proves I had this exact version on this date. · 2026-12-15 時，完整私人專案的「數位指紋」如下。它不透露任何內容，但能證明我在這一天就擁有這個版本。

```
private commit: 98f9f3dffa35342dd96c7483223f9ac5bcd15b04
SHA-256 of "git archive --format=tar 98f9f3dffa35342dd96c7483223f9ac5bcd15b04": 0dd9fb58a2c8db9f4d415b95acdba3e197c206c987059bc5c936b06c53f06f1c
```
