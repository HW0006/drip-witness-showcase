# Drip Witness · 點滴見證人

*© 2026-12-14 Han Yu (Heidi) Wang (design test added 2026-12-15) · All rights reserved · Simulation only — not for patient care · 僅為模擬，不可用於病人照護*

## What I built
Some IV pumps can give the wrong dose while the screen still looks normal and no alarm sounds. I built a simulated second check that doesn't trust the screen: it weighs the IV bag, notices changes nobody at the bedside made, and turns recall notices into plain "do this now" cards.

**Everyday comparison:** like putting a kitchen scale under the IV bag — the screen says how fast it should drip; the scale shows how fast it really does.

![The pump screen keeps saying all is well; the real bag drifts away after the tubing slips; the witness speaks up](images/screen-vs-bag.png)

**Quieter rooms, and real breaks:** nurses say pumps are loud and can't reach their phone. So warnings go quietly to the nurse's phone first (room, pump and medicine — never the patient's name), then to a buddy nurse if no one answers. A nurse can tap "on break" and her pumps go to the buddy nurse, so the break stays a break. If a phone is on silent, dead or out of signal, the message moves on to the next nurse right away, and the most urgent warnings can ring through silent mode.

**Result:** in simulation, it caught almost every quiet failure, usually within minutes, rarely raised a false alarm, and let the rooms stay nearly silent.
**Limit:** everything is simulated — no real pump, patient or phone system — small drifts are missed more often, and only nurses can say whether it really feels calmer.

## Where I'm heading
I worked as a nurse and have hung these bags myself. Next, I want to test the idea with a real bag scale on a practice pump, and ask bedside nurses how a warning should sound at 3 a.m., and how many phone messages a night is too many.

## Can an AI design the drip itself? (added 2026-12-15)
I also built a small exam: ten gravity drips to set up (how high to hang the bag, how tight to squeeze the roller clamp), checked in four steps by a checker that tries hard not to be fooled. Designs came from random guessing, a computer optimizer, and Claude working by hand.

**Everyday comparison:** like checking a new kitchen scale with known weights instead of trusting its display. I also hid three cheating designs to see if they would be caught.

![Four checks an AI-designed IV setup must pass](images/design-test-ladder.png)

**Result:** the optimizer fooled the quick formula but under-delivered once vein pressure and a draining bag were counted; Claude's hand designs held up and it said "use a pump" for the one impossible task; all three cheats were caught.
**Limit:** simulation with assumed values only, and the same chat wrote the tasks, the checker and Claude's designs, so it is not an independent test.

---

## 我做了什麼
有些輸液幫浦會在螢幕看起來正常、也沒響警報的情況下給錯劑量。我做了一個不相信螢幕的模擬「第二道檢查」：秤點滴袋的重量、發現床邊沒人動卻被改的設定，並把召回公告變成白話的「現在該做什麼」小卡。

**生活比喻：** 就像在點滴袋下放一個廚房秤——螢幕說該滴多快，秤告訴你實際滴多快。

**更安靜的病房，真正的休息：** 護理師說幫浦太吵，又沒辦法傳訊息到手機。所以提醒會先安靜地傳到負責護理師的手機（只寫房號、幫浦和藥名，不寫病人姓名），沒人回應再轉給搭檔護理師。護理師按一下「休息中」，她的幫浦就先交給搭檔，休息時間才真的是休息。如果手機靜音、沒電或沒訊號，訊息會立刻轉給下一位護理師，最緊急的提醒還能穿過靜音模式響起。

**結果：** 在模擬中，它幾乎抓到所有「不響的故障」，通常幾分鐘內，很少誤報，病房幾乎可以保持安靜。
**限制：** 全部是模擬，沒有真幫浦、病人或手機系統；小幅偏差較常漏掉，護理師是否真的比較輕鬆，要問護理師才知道。

## 接下來的方向
我當過護理師，親手掛過這些點滴。下一步想用真的秤和練習用幫浦測試，並請床邊護理師告訴我，凌晨三點的提醒該怎麼說，一晚收到幾則訊息會太多。


## AI 能設計點滴本身嗎？（2026-12-15 新增）
我還做了一份小考試：十個重力點滴要設定（點滴袋掛多高、滾輪夾夾多緊），再用一套盡量不被騙的四步驟檢查器批改。設計的來源有三種：亂猜、電腦最佳化工具，以及 Claude 手算。

**生活比喻：** 就像用已知重量的砝碼測試新的廚房秤，而不是相信它自己顯示的數字。我也偷偷放了三個作弊設計，看會不會被抓到。

![AI 設計的點滴裝置要通過四層檢查](images/design-test-ladder-zh.png)

**結果：** 最佳化工具騙過了快速公式，但算進靜脈壓和點滴袋慢慢滴空後就給太少；Claude 手算的設計站得住，遇到唯一做不到的那題也說「要用輸液幫浦」；三個作弊設計全部被抓到。
**限制：** 只有模擬，數值都是假設的；題目、檢查器和 Claude 的設計都出自同一段對話，所以不是獨立的測試。

---

**Contact · 聯絡：** please use this repo's **Discussions** tab · 請到本專案的 **Discussions** 留言。

**Credits · 致謝：** ideas for the failure types came from public U.S. FDA recall notices (summarized in my own words); built with NumPy, SciPy and Matplotlib; drip flow uses Poiseuille's law. · 故障類型的想法來自美國 FDA 公開召回公告（以我自己的話整理）；使用 NumPy、SciPy 與 Matplotlib；點滴流量使用 Poiseuille 定律。

---

**Proof of authorship · 作者證明**
On 2026-12-15 the full private project had this fingerprint. It reveals nothing about the work, but proves I had this exact version on this date. · 2026-12-15 時，完整私人專案的「數位指紋」如下。它不透露任何內容，但能證明我在這一天就擁有這個版本。

```
private commit: 98f9f3dffa35342dd96c7483223f9ac5bcd15b04
SHA-256 of "git archive --format=tar 98f9f3dffa35342dd96c7483223f9ac5bcd15b04": 0dd9fb58a2c8db9f4d415b95acdba3e197c206c987059bc5c936b06c53f06f1c
```

After the design test was added (2026-12-15) · 加入設計考試後（2026-12-15）：

```
private commit: 9024eece1f34498f4a14dd48514757d9ab68e8e2
SHA-256 of "git archive --format=tar 9024eece1f34498f4a14dd48514757d9ab68e8e2": 8d312d8b5b39ecf9489d4e34568ddd5dd77a894ad51bf9cd5e7e8c8b6313cb14
```
