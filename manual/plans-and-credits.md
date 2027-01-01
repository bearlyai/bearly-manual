---
title: "Plans, credits, and limits"
description: "Bearly's plans and prices, which features each plan unlocks, how AI credits and the usage meter work, what you see at a limit, extra credits, how to change, switch to yearly, cancel, pause, or restore a plan bought on the web, in the iOS app, or as an organization seat, and how to pay for a year of Pro with Bitcoin or Monero, redeem the code, or recover a lost link."
canonical: "https://bearly.ai/docs/manual/plans-and-credits/"
markdown: "https://bearly.ai/docs/manual/plans-and-credits.md"
---

# Plans, credits, and limits

HTML: [https://bearly.ai/docs/manual/plans-and-credits/](https://bearly.ai/docs/manual/plans-and-credits/)

> Bearly's plans and prices, which features each plan unlocks, how AI credits and the usage meter work, what you see at a limit, extra credits, how to change, switch to yearly, cancel, pause, or restore a plan bought on the web, in the iOS app, or as an organization seat, and how to pay for a year of Pro with Bitcoin or Monero, redeem the code, or recover a lost link.

Every Bearly plan comes with an allowance of AI credits. This page covers what each plan includes, how usage is counted, what happens when you reach a limit, and where to change, cancel, or pause a plan.

## Plans at a glance

| Plan | Price | AI credits | What it adds |
| --- | --- | --- | --- |
| **Free** | $0 | A daily allowance and a monthly allowance | Light daily use of low-cost models, with a preview of most features |
| **Pro** | $20/mo | $20 of AI credits each month | Incognito chats, Routines, Best Pick, Council, your choice of voice model, and models that need Pro |
| **Analyst** | $60/mo | $60 of AI credits each month | Everything in Pro, plus Deep Research, People Search, and models that need Analyst |
| **Research** | $100/mo | $100 of AI credits each month | Everything in Analyst, plus the Ultra tier of Deep Research |
| **Max** | Organization seats only | $200 of AI credits each month | Everything in Research, for organizations that buy seats |

Yearly billing costs ten times the monthly price, so you pay for ten months and get twelve. The plan picker labels it **Yearly** **17% off**; organization billing calls it **Yearly · 2 months free**. The Business seat is the exception: a year costs $240, which is $20 a month, and organization billing calls it **Yearly · save 20%**. Current prices are also on [bearly.ai/pricing](https://bearly.ai/pricing).

You can also buy a year of Pro for $240 in Bitcoin or Monero. See [Pay with Bitcoin or Monero](#pay-with-bitcoin-or-monero).

Max is not sold to personal accounts. An organization admin buys it as a seat in the organization's **Billing** tab. See [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md).

### Organization seat prices

Organizations buy plans as seats in the organization's **Billing** tab. Pro is sold to organizations as the **Business** seat.

| Seat | Monthly | Yearly | AI credits |
| --- | --- | --- | --- |
| **Business** (up to 25 seats) | $25/seat | $240/seat | $20 each month, with everything in Pro |
| **Analyst** | $60/seat | $600/seat | $60 each month, with everything in Business |
| **Research** | $100/seat | $1,000/seat | $100 each month, with everything in Analyst |
| **Max** | $200/seat | $2,000/seat | $200 each month, with everything in Research |

An organization can have up to 25 Business seats. For more than 25, [ask for a quote](https://bearly.ai/schedule-demo?offer=quote).

A seat bought at an earlier price keeps renewing at that price. Seats you add are charged at the current price.

## What each plan unlocks

| Feature | Minimum plan | What happens on a lower plan |
| --- | --- | --- |
| [Incognito chats](https://bearly.ai/docs/manual/privacy-and-security.md#incognito-chats) | Pro | Free accounts see a preview of an incognito chat with **Upgrade to Pro** |
| [Routines](https://bearly.ai/docs/manual/capabilities/routines.md) (scheduled chats) | Pro | Free accounts see the Routines page with an upgrade prompt |
| [Best Pick](https://bearly.ai/docs/manual/capabilities/research.md) (product research) | Pro | An upgrade card appears in the chat |
| [Council](https://bearly.ai/docs/manual/capabilities/research.md) (ask several models at once) | Pro | The chat shows "Council of Experts requires Pro or higher." with **Upgrade to Pro** |
| Choosing a voice model for [voice calls](https://bearly.ai/docs/manual/chat/voice.md) | Pro | Free calls use GPT-Live 1.1, and the **Model** menu reads "Choosing a voice model needs a paid plan." |
| [Deep Research](https://bearly.ai/docs/manual/capabilities/research.md), standard tier | Analyst | **Create Plan** opens the upgrade prompt: "Deep Research (Standard) needs the Analyst plan or higher. Upgrade to unlock it." |
| Deep Research, **Ultra** tier | Research | **Run Research** opens the upgrade flow |
| [People Search](https://bearly.ai/docs/manual/capabilities/research.md) | Analyst | An upgrade card appears in the chat |
| Some chat models | Pro or Analyst, per model | Choosing the model opens an upgrade prompt instead of switching |
| **Usage** pane in Settings | Any paid plan | Free accounts see the percentage used in the account menu |
| Extra credits | Any paid plan, outside the iOS app | Not shown |

Web search, image search, reading web pages, Scholar, YouTube, X posts, SEO data, domain research, Maps, Weather, hotel search, company filings and economic data, the property, sanctions, and package lookups, the everyday lookups, document tools, and Translate Document are on every plan. They draw on the same allowance as chat; the company-filings and everyday lookups themselves are free.

If you belong to an organization, its policy can still turn a feature off even when your plan includes it. See the [policy control catalog](https://bearly.ai/docs/manual/organizations.md).

## How usage is counted

Each request uses credits according to the work it takes. A long answer from a large model, a big file, or a research tool uses more than a short reply from a fast model. The percentage meter is a better guide than counting messages.

- **Paid plans** have a monthly allowance equal to the plan's price in AI credits. There is no separate daily limit.
- **Free** has a daily allowance and a monthly allowance. The daily allowance resets at 04:00 UTC every day, and the monthly one at 00:00 UTC on the 1st. Bearly shows both times in your own time zone. Whichever you're closer to using up sets the percentage in the account menu.
- Free accounts on the same email inbox share one Free allowance, including addresses that differ only by a `+tag` or, in Gmail, by dots.
- **Personal plans** (bought on the web or in the iOS app) reset on the first day of each calendar month (UTC), not on your billing date. The **Usage** pane shows the exact reset date.
- **Organization seats** follow the seat's billing period instead.
- If you move from a paid plan to Free partway through a month, what you used earlier that month counts toward Free's monthly allowance. Free can then stay unavailable until the next month.

### Your usage at a glance

The account row at the bottom of the sidebar shows your email and, under it, your plan and how much of your allowance you've used, such as "Pro · 42%". The number turns red at 90%. **+extra** appears after it while you have extra credits. On a paid plan, **Settings** → **Usage** has the full breakdown. On Free, the sidebar also shows **Unlock more AI — Go Pro**, which opens **Billing**.

On an active, non-cancelling personal **Pro**, **Analyst**, or **Research** plan (outside organizations and seats), once you reach 95% of your monthly allowance and are still below 100%, a quiet line appears above the composer when idle: "$X left of $Y this month · resets _date_ at _time_" (in your time zone), with **Usage**, and **Claim free $5** (Pro, every 90 days), **Claim free $10** (Analyst, every 90 days), or **Claim free $20** (Research, every 60 days) when eligible—confirming "Free $_amount_ added · expires at month end"—or **Buy credits** when you can buy them. **Buy credits** opens **Settings** → **Billing** at **Extra credits**. Both the free-credit claim and **Buy credits** are hidden in the iOS app, while a plan is ending or pausing, or when no extra-credit amount fits within your plan's limit. Selecting the **×** hides the line for the rest of the UTC month.

### Which model new chats use

Free accounts start new chats on **Bearly Fast**. Paid accounts start on **Bearly Pro** until 95% of the allowance is used, then on **Bearly Fast**. A model you picked yourself is never changed. See [Models](https://bearly.ai/docs/manual/chat/models.md).

## What you see at a limit

When a request can't run, the chat shows a message and a button.

On Free, when you've used up an allowance, the chat says when free AI comes back, in your time zone: "Free AI is back at 11:00 PM." If that's on the next day, it says "tomorrow at 1:00 PM". For the monthly allowance it says "Free AI is back on December 31 at 7:00 PM." A daily limit also shows how long is left, such as "3h 12m to go". Under that, the card says what Pro adds: "Pro keeps going now: Claude Opus, GPT, Gemini and Grok, image making, transcription and Council, with no daily cap."

The card has two buttons. **Go Pro** opens **Billing**. **Wait until 11:00 PM** shrinks the card to one line with a **Go Pro** link: "Free AI is back at 11:00 PM. Your question stays here." Once the time has passed, the card says "Free AI is back. Ask again to keep going." Send your question again from the composer. Nothing reruns on its own.

Once you've used three quarters of the day's free allowance, a line under the composer warns you, once a day: "You've used most of today's free AI. It's back at 11:00 PM." It doesn't show when the monthly allowance will run out first. The **Go Pro** link opens **Billing**.

| Situation | Message | Button |
| --- | --- | --- |
| A feature needs a higher plan | "_Feature_ requires _Plan_ or higher." | **Upgrade to _Plan_** (or **View plans**) |
| Free monthly allowance used up (organizations and older versions) | "You've used this month's free allowance. It resets on _date_. Go Pro to keep going now." | **Go Pro** |
| Free daily allowance used up (organizations and older versions) | "You've used today's free allowance. It resets tomorrow. Go Pro to keep going now." | **Go Pro** |
| Free daily allowance used up (current version) | "Free AI is back at _time_." or "Free AI is back tomorrow at _time_.", with the time left and the Pro line | **Go Pro** or **Wait until _time_** (or **Wait until tomorrow at _time_**) |
| Free monthly allowance used up (current version) | "Free AI is back on _date_ at _time_.", with the Pro line | **Go Pro** or **Wait until _date_, _time_** |
| A Free account signed up with an email address Free doesn't cover. Free covers personal email, school addresses, and established company domains on Google Workspace or Microsoft 365 | "Free AI works with personal email addresses like Gmail, iCloud, Outlook and Proton. Go Pro for $20 a month to use Bearly with this address." | **Go Pro** |
| A managed-team member's domain doesn't qualify for free AI requests | **Free AI isn't available for your domain** — "Your team's domain doesn't qualify for free AI requests. A paid seat removes this limit — ask your admin about adding one. If something seems wrong, contact support@bearly.ai." | **Email admin** and **View Allowance** |
| A Free request comes from a VPN or cloud network | "Free AI doesn't work over a VPN or cloud network. Turn off your VPN to keep going free, or go Pro to use Bearly from any network." | **Go Pro** |
| A Free account's email address uses a "+" | "Free AI doesn't work with email addresses that use a "+". Sign in with your main address to keep going free, or go Pro to use this one." | **Go Pro** |
| A Free account uses a temporary email address | "Free AI doesn't work with temporary email addresses. Sign in with a personal address like Gmail or iCloud to keep going free, or go Pro to use this one." | **Go Pro** |
| A Free request trips another of Bearly's free-plan checks | "This request tripped our free-plan checks. Go Pro to continue, or email support@bearly.ai if we've misread it." | **Go Pro** |
| Paid plan credits used up, extra credits available, plan can be changed here | "That needs more credits than you have left. Buy more, or upgrade your plan." The extra-credit amounts appear as buttons. | **Upgrade Plan** |
| Paid plan credits used up, extra credits available, plan can't be changed here | "That needs more credits than you have left. Buy more to keep going." The extra-credit amounts appear as buttons. | **View Billing** |
| Paid plan credits used up, nothing to buy or billing not loaded | "That needs more credits than you have left. Open Billing to see your options." | **View Billing** |

After you add credits or change plans, go back to the chat and send the request again.

## After paid credits run out

On Pro, Analyst, Research, and Max, running out of credits doesn't stop chat. Bearly keeps **Bearly Fast** and **Bearly Pro** available at no extra charge, up to a limited amount each day and each month. A notice above the composer reads "**You're out of credits.** Chat continues with Bearly Fast or Bearly Pro. Other models, images and transcription need credits." with **Buy credits** (or **View billing** in the iOS app, while a plan is ending or pausing, or when no extra-credit amount fits within your plan's limit).

- While this applies, the model picker shows only Bearly Fast and Bearly Pro.
- Paid tools still need credits.
- **Zero Data Retention only** and your organization's model rules still apply.
- If your organization's spending limit stopped you, chat continues on **Bearly Fast** only. The notice reads "You've used your team allowance. Chat continues with Bearly Fast until it resets." with **View usage**. Your admin's limit still applies to every other model.
- With chat management on, asking Bearly which models you can use gets the same shorter list and the reason for it.
- Free accounts don't get this. They wait for the reset or upgrade.

When your credits reset or you add more, the full model list comes back.

## Extra credits

Buy extra credits when you need more than your plan includes this month.

**You need:** a paid plan whose billing you manage yourself. Extra credits aren't offered on Free, on billing managed by a team admin, or inside the iOS app. If you subscribe through the App Store, you can still buy extra credits from Bearly on the web or the desktop app.



1. Open the account menu and select **Billing**, or select **Billing** in **Usage** — this opens **Settings** → **Billing**. Selecting **Buy credits** on a low-credit notice jumps straight to **Extra credits**.
2. Under **Extra credits**, pick an amount — each option shows the credits you get and the price you pay before you check out.
3. Complete checkout, then open **Usage** — **Extra credits left** shows the new balance. In **Billing**, the **Extra credits** card shows it as "_amount_ left".



**What you get:** extra credits on top of your plan allowance. The meter in **Usage** shows them as a separate segment, and the account menu shows **+extra**.

**Limits:** you pay once, and unused extra credits end when your plan resets at the end of the calendar month, or at the end of the seat's billing period for an organization seat. Buying extra credits repeatedly in the same month costs more, and each plan has a limit on extra credits. Extra credits only work while you're on a paid plan and don't carry over a pause, so you can't buy them after canceling a plan that ends before they would expire, or while a pause is scheduled or running. The card says when your plan ends; on a plan you pay for on the web, **Reactivate** keeps it and brings the options back. If you buy extra credits often, the card may suggest a plan that includes more credits each month. A full refund of extra credits, or a payment dispute, removes them; a partial refund lowers the balance by the refunded share.

## The Billing pane

Open it from the account menu with **Billing**, or from **Settings** → **Billing**. It shows, in order: seat cards if an organization gives you a seat, the **Current Plan** card, [**Switch to yearly**](#switch-pro-from-monthly-to-yearly) on some monthly Pro plans, **Extra credits** on eligible plans, the plan picker, and, on the web and in the desktop app, [**Pay with crypto**](#pay-with-bitcoin-or-monero).

### Current Plan

The card shows your plan badge and, when a cancellation is scheduled, **Cancels on** with the date (shown in UTC for subscriptions bought on the web). While a pause is scheduled it shows **Pauses on** with the start and end dates, and during the pause **Paused until** with the date your plan comes back (see [Pause for a month](#pause-for-a-month)). It offers these buttons, and what each one does depends on where you bought the plan (see the table below):

- **Manage billing** — payment method, account details, and past invoices.
- **Restore** — re-checks your subscription, for example after buying on another device.
- **Cancel** — stops renewal. Shown on a paid plan with no cancellation scheduled, and during a pause.
- **Reactivate** — undoes a scheduled cancellation. An organization seat shows **Reinstate** instead.
- **Don't pause** — takes off a pause that hasn't started yet, with no charge.
- **Resume now** — ends a pause early and charges for the plan today. Not offered while your account has a discount or credit, or on a plan paid by invoice.

### Switch Pro from monthly to yearly

If you pay for Pro monthly, you may see **Switch to yearly · $200/year · Save $40** under **Current Plan** after your third monthly payment, or once your plan is 80 days old. The $40 is the difference between a year at $200 and twelve months at $20. The row shows an estimate of what you pay today, with the unused days of your current month taken off, and the date your year starts.



1. Select **Switch to yearly** in the row. A secure billing page opens with the final amount. It can differ slightly from the estimate.
2. Check the amount, then confirm. You're charged and your yearly plan starts right away. If you go back without confirming, nothing changes and you aren't charged.



To check the switch, choose **Yearly** in the plan picker: the **Pro** card is marked **CURRENT**. The plan renews every year at the yearly price unless you cancel.

You still get $20 of AI credits each month, not a year's worth at once. Switching doesn't reset the credits you've already used this month.

The row is for personal Pro plans bought on the web, and shows on the web and in the desktop app. You won't see it if you're in an organization, haven't used AI in the last 30 days, have a discount, or have a cancellation or pause scheduled. If the plan picker is showing, you can still choose **Yearly** there and select **Switch to yearly** on the **Pro** card. During a scheduled or running pause the picker is hidden, so select **Don't pause** or **Resume now** first, or wait for the pause to end.

### The plan picker

Choose **Monthly** or **Yearly**, then compare the cards for **Pro**, **Analyst**, and **Research**. A **Free** card appears when you're on a paid plan. Your plan is marked **CURRENT** and its button reads **Current Plan**. On the web and in the desktop app, if you bought your plan on the web and choose the other billing period, your own plan's button reads **Switch to yearly** or **Switch to monthly**. Other buttons read **Upgrade to _Plan_** (from Free), **Switch to _Plan_**, or **Purchase _Plan_** in the iOS app. Choosing **Free** on a plan you bought on the web (or on an organization seat, including in the iOS app) opens the cancel step instead of switching plans. While a pause is scheduled or running, the plan picker is hidden.

### Actions by where you bought the plan

| Bought through | Change plan | Cancel | Manage billing | Restore |
| --- | --- | --- | --- | --- |
| The web | Opens a secure billing page | **Cancel** opens the billing page's cancel flow, or **Before you go** if you see it. The plan stays until the end of the period. | Open the billing page | Refreshes your plan. If none is found: "No subscription found for this account". Sign in with the account that has the subscription. |
| The iOS App Store | Purchase in the iOS app. Bearly shows "Setting up your pro account..." while it confirms. | In the iOS app, opens Apple's subscription management | In the iOS app, open Apple's subscription management | Checks Apple for your purchase |
| An organization seat | Only an organization admin can change a seat, in the organization's **Billing** tab. An admin who holds a seat can also use these buttons in their own **Billing** pane. | For an admin: ends the seat at the end of its billing period, and **Reinstate** keeps it | For an admin: the organization's payment and invoice page | For an admin: reinstates an ending seat |
| Billing managed by a team admin | Not available | Not available | Not available | Not available |

Outside the iOS app, an App Store subscription's plan buttons read **Manage in iOS App** and can't be selected: "Plan changes for App Store subscriptions happen in the iOS app." Accounts whose billing a team admin manages see **Team-Managed Billing**: "This account's billing is managed by a team admin. Contact support for billing assistance." with **Contact Support**. When you reach **Billing** from a gated model or feature, **Team-Managed Billing** names what you tried to open and prefills **Contact Support** with it.

### When a renewal payment doesn't go through

If your card is declined when a plan bought on the web renews, the plan pauses and your account works like Free. Bearly keeps retrying the payment for a few weeks before the plan ends. Above the message box, "Your _Plan_ payment didn't go through, so _Plan_ is paused." appears with **Update card**. It opens a secure payment page for the amount due. Pay there with a new card and the plan comes back as soon as the payment clears. That card is used for future renewals. The notice isn't shown in the iOS app or for billing a team admin manages. If you subscribe through the App Store and a renewal payment fails, your plan stays active while Apple keeps your subscription in its billing grace period.

### When you have a seat and a personal plan

- A seat card reads "_Organization_ gives you a _Plan_ seat". A Pro seat is named Business.
- If both are paid, **You have two paid plans** appears with **End personal plan**. It ends the personal plan at the end of its own billing period. Nothing is canceled automatically.
- If your personal plan is higher, **Your personal plan still provides more access** explains: "Bearly uses the higher plan and never adds the allowances together."
- If the organization's payment is past due: "Team seat access is blocked until an admin fixes the payment. Every team admin has been notified."
- **Add teammates** → **Open teams** takes you to the Organizations console, where an organization buys seats on its own billing account.

## Pay with Bitcoin or Monero

You can buy a year of Pro for $240 in Bitcoin or Monero. You pay without giving us a card, name or email, and get a code to redeem on any Bearly account.

It costs more than paying by card. $240 is 12 months at the monthly price of $20, and a yearly Pro plan by card is $200. Sales are final, with no refunds.

**You need:** a web browser and a wallet with enough Bitcoin or Monero. You don't need a Bearly account to pay, only to redeem the code. Pay from a wallet you control, not an exchange. If you lose your link, you can't prove that an exchange payment is yours.



1. Open [bearly.ai/dashboard/crypto](https://bearly.ai/dashboard/crypto). You can also select **Pay with crypto** in **Settings** → **Billing**; the desktop app opens the checkout in your browser.
2. Select **Start checkout**. **Save your link before you pay** appears with your link. You have 60 minutes from here to pay.
3. Select the **Copy link** icon and save the link somewhere you'll find it again, such as a password manager. It's the only way to get your code, and anyone who has it can see the code.
4. Select **I've saved this link**, then **Continue to payment**.
5. Choose Bitcoin or Monero, and send the full amount shown before the checkout expires.
6. Open your saved link. It shows **Payment received** while the network confirms the payment, which can take up to an hour with Bitcoin. The page updates on its own, and you can close it and come back.
7. When the page shows **Your Pro code**, redeem the code. Keep the link until you have.



### Redeem a crypto code



1. Sign in to the Bearly account that should get Pro, and open **Settings** → **Billing**.
2. Under **Pay with crypto**, enter the code in **Redeem a code** and select **Redeem**. If you open your saved link in a browser where you're signed in, you can select **Redeem on _your email_** there instead.



**What you get:** 12 months of Pro, starting when you redeem. **Billing** shows the end date next to **Paid with crypto until**. The plan doesn't renew. Redeeming another code adds 12 months to the end.

**Limits:**

- **You can't redeem a code while another plan is set to renew.** The code stays valid, and you can redeem it on another Bearly account instead. What to do first depends on how you pay:
  - **Card:** cancel the plan in **Billing**, then redeem.
  - **Google Play:** cancel the plan in Google Play, then redeem.
  - **App Store:** wait until the plan ends, even if you've already canceled it.
- **The 12 months don't wait for a canceled plan to finish.** If you still have paid time left, redeem the code after that plan ends so the two don't overlap.
- **A new plan doesn't pause your crypto time.** If you buy another plan, it starts when you pay. The crypto time keeps running alongside it and isn't refunded.
- **It isn't in the iPhone or Android apps.** Pay in a web browser, and redeem on the web or in the desktop app. Pro then works everywhere you sign in to that account.
- **Pay with crypto** doesn't appear in **Billing** when a team admin manages your billing.

### If you lose your crypto link

Support can't look up your code by name or email. First, try the browser you paid in. Unless you used a private or Tor window, it may still open the page from its history.

If that doesn't work and you've already paid, you have to prove the payment is yours to get a new link:



1. Email support@bearly.ai with the day you paid, the coin, the transaction ID, and your invoice ID if you have it. A transaction ID alone isn't proof, because other people can see it.
2. Support replies with a message for you to use in the proof:
   - **Bitcoin:** sign the message in your wallet with an address the payment was sent from. Send back the address and the signature.
   - **Monero:** make a payment proof for the transaction in your wallet, with the message included. Send back the proof.
3. If the proof matches the payment, support sends you a new link. The old link and any code it showed stop working.



Support can't replace the code if you paid from an exchange or from a wallet that can't make this proof, or if the code has already been redeemed.

> **Caution — Keep your wallet keys to yourself**
> Proving a payment never takes your seed phrase or private keys. Don't send them to anyone, including Bearly support.


### If a crypto payment is short or late

A payment that's short, or that arrives after the checkout expires, can leave you without a code. If your wallet or exchange takes its fee out of the amount you send, the payment arrives short.

- **We need to check this payment** means the payment didn't match the checkout. Email support@bearly.ai with the invoice ID on the page. Support reviews these by hand.
- **This checkout expired** means no payment arrived in time. Don't send anything to that checkout, because Bearly may never see it. Select **Start a new checkout** instead. If you already sent a payment, email support@bearly.ai with the invoice ID on the page.

## Cancel, reactivate, or restore



1. Open **Settings** → **Billing** — the **Current Plan** card shows your options.
2. Select **Cancel** — on the web this opens the billing page's cancel flow; in the iOS app it opens Apple's subscription management. If you see **Before you go** instead, finish there (below).
3. Return to **Billing** — the card shows **Cancels on** and the end date. You keep the plan until then.
4. To keep the plan after all, select **Reactivate** before that date.



### If you see Before you go

Selecting **Cancel** can open **Before you go** first. It asks **What's the main reason?** with six answers, and has a box for anything else you'd like to say. Both are optional. Then choose:

- **Keep my plan** — closes it. Nothing changes.
- **Cancel plan** — schedules the cancellation right there. It confirms "Cancelled. Your plan stays on until _date_." and **Billing** shows **Cancels on**. If cancelling a plan with a scheduled plan change fails partway through after removing that scheduled change, Bearly tells you ("Your plan wasn't cancelled, but your scheduled plan change was removed. Try again to cancel it." or "We couldn't confirm your plan was cancelled, and your scheduled plan change may have been removed. Try again to cancel it.").
- **Pause for a month** — on plans that can pause (below), instead of cancelling.
- **Continue** — replaces **Cancel plan** when you bought the plan in the App Store. It opens Apple's subscription settings, where you cancel.

### Pause for a month

**Pause for a month instead** appears in **Before you go** on a monthly Pro, Analyst, or Research plan bought on the web. It isn't offered on yearly plans, trials, App Store subscriptions, or organization seats, or when the plan is already set to cancel, a renewal payment is overdue, a plan change is scheduled, or you paused in the last 183 days, even if you then selected **Don't pause**. It also isn't offered while your account has a discount or credit, on a plan paid by invoice, or while your latest renewal is still being charged. When a pause isn't offered, **Before you go** says why, for example "Pausing isn't available for plans paid by invoice." or "You paused in the last six months, so you can't pause again yet."

1. You keep your plan until the end of the month you've paid for.
2. Then your account is on Free for one month, with no charge. Your chats and files stay as they are.
3. On the date shown, your plan and its usual charge come back by themselves, and your plan renews monthly from there. Bearly emails you 3 days before, with the plan and the amount.

After you pause, Bearly confirms "Paused. Your plan stays on until _date_, then you're on Free until _date_. We won't charge you again until _date_." On the **Current Plan** card:

- **Before the pause starts**, **Pauses on** shows both dates. **Don't pause** takes the pause off with no charge, and your billing date stays the same.
- **During the pause**, the badge reads **Free** and **Paused until** shows the date your plan comes back. **Resume now** asks "Resume _Plan_ now?" with the price: your plan comes back today, and today becomes your new billing date. **Resume and pay _price_** charges your card at once; **Stay paused** keeps the pause. If the card is declined, the plan stays paused. When your account has a discount or credit, or the plan is paid by invoice, there's no **Resume now**: **Paused until** reads "Your plan comes back on its own." with the reason, and the plan returns on the date shown.
- **Plan changes wait** until the pause ends or you resume. **Manage billing** still updates your card and lists invoices.
- **Cancel before the pause starts** and the pause comes off: the plan ends at the end of the month you paid for. **Cancel during the pause** and you stay on Free with no further charge: "Cancelled. You're on Free now, and we won't charge you again."

If you subscribed in the iOS app, cancel from the iOS app. On other devices, Bearly says "You must be in the iOS app to manage your subscription." If a purchase doesn't show up, sign in with the Bearly account that bought it and select **Restore**.

> **Caution — Deleting your account and subscriptions**
> Deleting your Bearly account cancels a web subscription when the deletion runs, not when you schedule it, and doesn't cancel an App Store subscription. Unused time and credits aren't refunded. See [Delete your account](https://bearly.ai/docs/manual/privacy-and-security.md).


## The Usage pane

Paid plans get **Settings** → **Usage**. Free accounts don't have this pane.

**Current Period** shows your plan badge, the percentage used, and when credits reset (in your time zone). It also shows **Used this month**, **Monthly limit**, **Today**, and **Extra credits left** when you have extra credits. A **Billing** button opens **Settings** → **Billing**.

**Usage by service** lists the models and paid data tools you used in a month, with **Service**, **Calls**, and **Cost** columns and a **Total** row. Paid data tools are named by what they did, such as "Maps · place search" or "Weather · daily forecast". Use the month arrows to go back as far as the month you joined. An empty month reads "No usage this month."

If an organization admin set a spending limit for you, the limit shown here can reflect it.

## Related

- [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md) — seats, spending limits, and usage reports for admins
- [Models](https://bearly.ai/docs/manual/chat/models.md) — which models your plan offers
- [Manage billing and review usage](https://bearly.ai/docs/account/billing-usage.md) and [Cancel your Bearly subscription](https://bearly.ai/docs/account/cancel-subscription.md)
- [Troubleshooting](https://bearly.ai/docs/manual/troubleshooting.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Get Bearly on every device](https://bearly.ai/docs/manual/get-bearly.md)
- [Next: Tour the workspace](https://bearly.ai/docs/manual/workspace-tour.md)
- [Related: Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md)
- [Related: Privacy and security controls](https://bearly.ai/docs/manual/privacy-and-security.md)
- [Related: Automate with Routines](https://bearly.ai/docs/manual/capabilities/routines.md)
- [Related: Research the web, papers, people, products, and places](https://bearly.ai/docs/manual/capabilities/research.md)
