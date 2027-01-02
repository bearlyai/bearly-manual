---
title: "Fix common problems"
description: "What a Bearly message or symptom means and what to do about it — upload and PDF password errors, failed answers, a paused queue, slow many-step tasks and Code Mode, usage limits and out-of-credits notices, hidden models, missing features, desktop-only tools, locked encrypted chats, routines that didn't run, connectors, email and text, Deep Research, Full access, Chrome control, voice, the live interpreter, dictation, meetings, sharing, and sign-in."
canonical: "https://bearly.ai/docs/manual/troubleshooting/"
markdown: "https://bearly.ai/docs/manual/troubleshooting.md"
---

# Fix common problems

HTML: [https://bearly.ai/docs/manual/troubleshooting/](https://bearly.ai/docs/manual/troubleshooting/)

> What a Bearly message or symptom means and what to do about it — upload and PDF password errors, failed answers, a paused queue, slow many-step tasks and Code Mode, usage limits and out-of-credits notices, hidden models, missing features, desktop-only tools, locked encrypted chats, routines that didn't run, connectors, email and text, Deep Research, Full access, Chrome control, voice, the live interpreter, dictation, meetings, sharing, and sign-in.

These instructions cover Bearly on the web and desktop, including the web app in a phone browser.

Find the message or symptom you see, then follow the fix. Text in quotes is exactly what Bearly shows; words in italics stand for a name or number that changes. If nothing here matches, select **Send to support** or **Get help** under a failed answer ([Send a chat to support](https://bearly.ai/docs/manual/privacy-and-security.md#send-a-chat-to-support) explains what goes), use **Give feedback** in the account menu, or email support@bearly.ai.

## Files and attachments

| You see | Why | What to do |
|---|---|---|
| "Unable to upload and process." on a file | The upload or the file's analysis didn't finish | Remove the file with the **×** on it, then attach it again |
| A file is rejected as too large | Chat attachments can be up to 1000 MB each | Make it smaller, for example by splitting a long PDF or exporting a shorter video, then attach it again |
| "Encrypted chats take files up to 100 MB. Use a standard chat for files up to 1 GB." | Encrypted chats take files up to 100 MB; standard chats take up to 1 GB | Remove the file, then attach it in a chat with standard encryption, or attach a smaller copy |
| "Password required." and "Enter the PDF password. Bearly uses it once to unlock this file." | The PDF is password-protected | Type the password in **PDF password** and select **Unlock and add** |
| "That password didn't work." | The password was wrong | Type it again. Remove the file to cancel |
| "Unable to unlock this PDF." | Bearly couldn't unlock the file, or was busy unlocking others | Remove it, wait a minute, and attach it again. If it still fails, save an unlocked copy from an app that opens the PDF, and attach that copy |
| The send button does nothing while a file shows "Uploading" or "Analyzing." | Messages can't go out until every file is ready | Wait until the file finishes, then send |
| No **Attach files** in the **+** menu and no **Take photo** | Your organization turned off **File uploads** | Ask your organization's admin |
| "Your team's policy turns off file uploads." (for example, on a file you dropped on the chat) or "Project files are disabled by your organization." | An organization setting blocks uploads or project files | Remove the file with the **×** on it, then ask your organization's admin |
| "A file wasn't added" (or "_N_ files weren't added") when a chat opens from one of Bearly's tool pages | Your organization turned off **File uploads**, so photos and other non-text files were left out. The text and any text files arrived | Describe what the file showed in your message, or ask your organization's admin |
| "You need writer access to add files to this Project." | Your role in the project can't add files | Ask the project's owner for writer access |
| A recording is too large to transcribe | The recording exceeds an attachment or transcription processing limit | Split or compress the recording, then transcribe each part |
| "Some assets could not be transcribed" | One or more files in the request failed | Ask Bearly to transcribe the files that failed again |
| Edit Video turns down your clip | Edit Video takes a 16:9 or 9:16 clip of 1 to 15 seconds, measured exactly, 240 to 3840 pixels on each side, and up to 50 MB. A 15.1-second clip or a square one doesn't fit | Trim, crop, or compress the clip, or add bars to change its shape, then ask again |
| "This video was blocked by the model's safety filters…", "Gemini Omni can't add speech when it's given a reference video…", "Couldn't find the video to edit. Try uploading it again.", or "The video model could not finish this request. Try again later." | Bearly names why a video request failed instead of always advising a retry | Reword the prompt for safety filters, remove speech or the reference video for Gemini Omni, re-upload a missing source video, or retry for a provider outage ("Try again later.") |

## Answers, the queue, and long chats

| You see | Why | What to do |
|---|---|---|
| **Tuning notes** in chat activity | Bearly is sending its team a note about a tool problem or a missing capability | Keep chatting; no action is needed |
| "An error occurred. Please wait and try again." with **Get help** | The answer failed | Wait a moment, then select **Rerun with same model** under your message, or pick another model from the **Rerun** menu. **Get help** opens a support dialog |
| "The connection dropped before the reply finished. Try again.", "The model service couldn’t finish this reply. Wait a moment, then try again.", "Bearly couldn’t finish this reply. Try again.", or "The model’s response couldn’t be used. Try again." | The connection, model service, or response failed before the reply finished | Wait a moment and select **Retry**, or rerun on another model from the **Rerun** menu |
| "A content filter stopped this reply." or "_Model_ declined this request." | A provider's content filter stopped the reply, or the model itself declined the request | Select **Edit message** to rephrase your prompt, or **Run again** (or try another model from the **Rerun** menu). A model's own refusal isn't sent back on later turns |
| "Image from _hostname_ not shown: this address isn't in your messages or anything Bearly read." | Bearly holds remote images in replies whose exact address hasn't appeared in your messages, a search result, or a page it read | Select **Show** if you recognize and trust the site |
| "Something went wrong" when opening a chat | The chat page could not finish loading | If the page failed to download, Bearly can try again when you return to its window or reconnect. If the error stays, select **Reload**, then open the chat again |
| "Unable to load message." | That message couldn't be shown | Open the command menu (<kbd>⌘</kbd> <kbd>K</kbd> or <kbd>Ctrl</kbd> <kbd>K</kbd>) and choose **Refresh Chat** |
| "Queue paused — the last message failed." | Bearly stops the queue instead of sending into an error | Deal with the failed message, then select **Send now** on the next waiting one. The queue also restarts after a later answer finishes cleanly |
| "Queue paused — usage limit reached." | You hit a usage limit | Wait for the reset or add credits (see [Usage limits and credits](#usage-limits-and-credits)), then select **Send now** |
| "Queue paused." | You pressed **Stop** twice within 2 seconds | Select **Send now** on a waiting message to restart it |
| "Queue full — send, edit, or remove a waiting message first" and **Queue is full** | The queue holds up to 4 waiting messages | Use **Send now**, **Edit queued message**, or **Remove from queue** on one |
| "Clear the composer to edit this message" | You can only pull a queued message back into an empty composer | Clear the composer, then select **Edit queued message** |
| Only **Stop** and **Send** while Bearly works, and **Send** reads "Send after this reply" | This chat can't take a new message while an answer runs, such as an end-to-end encrypted chat, so **Send** waits for the answer to finish | Let it finish, or select **Stop** and then send |
| A message you sent shows under **Adding to this answer** above the composer | Bearly reads a message added to a running answer once its current tool finishes | Wait, or select **Undo** to move it to **Up next** |
| Several messages sent while Bearly was answering got one answer | **Send** adds each message to the answer that's running | To get a separate answer for each, select **Queue** instead |
| **Running on another device** above the composer | An answer running on another device hasn't updated for 2 minutes; that device may be closed or offline | Open the chat on that device, or select **Stop** here and send again |
| **Still waiting for a reply** above the composer | The answer running in this window hasn't updated for 2 minutes | Keep waiting, or select **Stop**, then **Retry** on the stopped answer (or **Continue**, if you added a message while it ran) |
| **Stopped responding in another tab** (**window** in the desktop app) above the composer | An answer running in another tab or window on this computer hasn't updated for 2 minutes, often after the computer slept | Select **Stop**, then send again |
| "**Not sent.** Another tab started a chat first. Send again." above the composer | You sent the first message of a New Chat in two tabs at once, and the other tab's arrived first | Your message is still in the box, in a fresh New Chat. Select **Send** to start your own chat |
| "Couldn't open this chat." with **Retry** | The chat couldn't load | Check your connection and select **Retry** |
| "Waiting for this chat to sync." with **Retry** | The chat hasn't caught up with the server yet | Wait; it opens on its own once it catches up. Or select **Retry** |
| "This chat has changes from a newer version of Bearly. Update Bearly to keep using it." | This copy of Bearly is older than one that already changed the chat | Reload the page, or update the desktop app |
| **Message not sent** — "Your message is back in the message box. Try sending it again." or "Bearly couldn’t save your message. Copy it from the message box, reopen the chat, and try sending it again." | The message couldn't be sent or saved | Send it again; if Bearly couldn't save it, copy your text, reopen the chat, and try sending again |
| Bearly stops searching the web partway through an answer | Web Search runs at most twice per answer | Ask a follow-up, and the next answer can search again |
| An answer has no web sources | The chat's **Web** setting is **Off**, which also removes `/web-search` | Open the sliders button and set **Web** to **Auto** |
| Bearly seems to forget the start of a long chat | Once a chat is long, Bearly shortens older tool results and long earlier messages, then drops the oldest messages if that isn't enough | Ask Bearly to [search earlier messages](https://bearly.ai/docs/manual/chat/answers.md#search-earlier-messages) for a word you remember, restate the key facts, or start a new chat with a short summary of this one. If this chat's sliders menu shows **History**, you can also choose **Agentic (Compaction)**; "Conversation compacted so you can keep going" is normal there. See [Long conversations and History](https://bearly.ai/docs/manual/chat/settings.md#long-conversations-and-history) |
| A task that reads or checks many things, such as every chat in a project, takes a long time, with one tool call after another in **Steps** | The chat's **Execution Mode** is **Classic**, which calls tools one at a time | Open the sliders button, set **Execution Mode** to **Code Mode**, and send the request again. See [Execution Mode](https://bearly.ai/docs/manual/chat/settings.md#execution-mode) |
| A new chat shows **Code Mode** under **Execution Mode** and you didn't select it | Code Mode is the default for new web chats | Nothing to fix. To use Classic in a chat, open the sliders button and set **Execution Mode** to **Classic**; the choice is saved for that chat. See [Execution Mode](https://bearly.ai/docs/manual/chat/settings.md#execution-mode) |
| **Execution Mode** shows a lock and can't be changed | Your organization turned off **Code Mode**; hover the lock to see "Set by your team's policy" | Ask your organization's admin |
| The AI used a different file or tool than you meant | It chose on its own | Name the file with `@` and the tool with `/` or `@`. See [Write, attach, and send](https://bearly.ai/docs/manual/chat/compose.md#reference-tools-files-and-skills) |

## Usage limits and credits

| You see | Why | What to do |
|---|---|---|
| "You've used this month's free allowance. It resets on _date_. Go Pro to keep going now." | The Free plan's monthly allowance is used up | Wait for the date shown, or select **Go Pro** |
| "You've used today's free allowance. It resets tomorrow. Go Pro to keep going now." | The Free plan's daily allowance is used up. Daily allowances reset at 04:00 UTC | Wait for the reset, or select **Go Pro** |
| "You've used today's free allowance. It's back in about _N_ hours. Go Pro to keep going now." | The Free plan's daily allowance is used up. It resets at 04:00 UTC | Wait for the reset, or select **Go Pro** |
| "Free AI is back at _time_." or "Free AI is back tomorrow at _time_." | The Free plan's daily allowance is used up. It resets at 04:00 UTC, shown in your time zone | Wait for the time shown, or select **Go Pro** |
| "Free AI is back on _date_ at _time_." | The Free plan's monthly allowance is used up. It resets at 00:00 UTC on the 1st, shown in your time zone | Wait for the date shown, or select **Go Pro** |
| "You've used most of today's free AI. It's back at _time_." | You've used three quarters or more of today's Free allowance | Keep going until the limit, or select **Go Pro** |
| "Free AI works with personal email addresses like Gmail, iCloud, Outlook and Proton. Go Pro for $20 a month to use Bearly with this address." | Free covers personal email, school addresses, and established company domains on Google Workspace or Microsoft 365, and this account's address didn't qualify | Select **Go Pro**, or use Free from an account with a personal address (like Gmail, iCloud, Outlook, or Proton) or a school address |
| **Free AI isn't available for your domain** — "Your team's domain doesn't qualify for free AI requests. A paid seat removes this limit — ask your admin about adding one. If something seems wrong, contact support@bearly.ai." | Your managed-team account's domain isn't eligible for free AI requests | Select **Email admin** to ask about a paid seat, **View Allowance** to see your current allowance, or email support@bearly.ai if something looks wrong |
| "Free AI doesn't work over a VPN or cloud network. Turn off your VPN to keep going free, or go Pro to use Bearly from any network." | Free requests can't come from a VPN or a cloud provider's network | Turn off the VPN and send the request again, or select **Go Pro** |
| "This request tripped our free-plan checks. Go Pro to continue, or email support@bearly.ai if we've misread it." | Another Free-plan safety check flagged the request | Email support@bearly.ai if it's a mistake, or select **Go Pro** |
| "That needs more credits than you have left. Buy more, or upgrade your plan." or "That needs more credits than you have left. Buy more to keep going." | Your paid plan's credits are used up | Choose an extra-credit amount in the message, or select **Upgrade Plan** or **View Billing** |
| "That needs more credits than you have left. Open Billing to see your options." | Your credits are used up and extra credits aren't offered here | Select **View Billing** |
| "You're out of credits. Chat continues with Bearly Fast or Bearly Pro. Other models, images and transcription need credits." | Your paid credits ran out. Chat keeps working on those two models; other models and paid tools need credits | Keep chatting on Bearly Fast or Bearly Pro, or select **Buy credits** (or **View billing**) to buy extra credits or upgrade |
| "You've used your team allowance. Chat continues with Bearly Fast until it resets." | You reached your organization's spending limit | Keep chatting on Bearly Fast, or ask an admin to raise your limit |
| "Your plan can’t make images." in the image editor | Your plan's allowance or credits don't cover the image run | Wait for your allowance to reset, buy extra credits, or upgrade |
| "Your team's model rules leave no model that can make this image." or "… leave no Zero Data Retention model Bearly can use for this by itself. To use another model, ask for the image in the chat and name one, such as _model_." in the image editor | Your organization's model rules block every model that could make or edit this image, or every one Bearly may pick without you naming it. Nothing was sent | If the message names a model, ask for the image in the chat and name that model. Otherwise ask your organization's admin |
| New chats start on Bearly Fast instead of Bearly Pro | On a paid plan at 95% of your usage or more, the default model moves to Bearly Fast | Pick Bearly Pro in the model picker. A model you chose yourself doesn't change |
| No **Extra credits** card | Extra credits aren't offered on Free, with billing managed by a team admin, or inside the iOS app | Buy extra credits in the web app or the desktop app. App Store subscribers can buy them there too |
| "Extra credits only work while you're on a paid plan, so you can't buy them now. Keep your plan to buy extra credits." or "Extra credits don't carry over a pause, so you can't buy them now." under **Extra credits** | You canceled your plan and it ends before the credits would expire, or your plan is pausing | Select **Reactivate**, **Don't pause**, or **Resume now**, when shown, to keep your plan active, then buy extra credits. Otherwise, buy them after you subscribe again |
| "You've reached your plan's $_amount_ limit on extra credits. Need more? Email support@bearly.ai." | You've reached the most extra credits your plan allows this month | Use the credits you have, upgrade, or email support@bearly.ai if you need more |
| "The smallest amount would pass your plan's $_limit_ limit on extra credits. You have $_amount_ this month. Need more? Email support@bearly.ai." | You still have room below your plan's monthly extra-credits limit, but the smallest amount sold would pass it | Use the credits you have, upgrade, or email support@bearly.ai if you need more |
| **Manage in iOS App**, greyed out | Your plan was bought in the App Store | Change or cancel it in the iOS app |
| "No subscription found for this account" and "Sign in with the account that has the subscription, or choose a plan." after **Restore** | This account has no subscription | Sign in with the account that bought the plan |
| "This account's billing is managed by a team admin. Contact support for billing assistance." | A team admin controls your billing | Ask your admin, or select **Contact Support** |
| "Your _Plan_ payment didn't go through, so _Plan_ is paused." | Your card was declined when your plan renewed | Select **Update card** and pay with a new card. The plan comes back as soon as it's paid |
| "Your plan is paused. Resume it in Settings → Billing, then change plans." | You tried to change plans while a pause is scheduled or running | In **Settings** → **Billing**, select **Don't pause** or **Resume now**, or wait for the pause to end, then change plans |
| "Your switch to yearly didn't open, and nothing was charged. Check your plan and try again." | The switch you saw no longer applies, for example because your plan changed or a new billing month started | Check **Current Plan** in **Settings** → **Billing**. If the row with today's estimate is still under it, check the new amount and select **Switch to yearly** there again |
| "Your card was declined. Update it in Manage billing, then try again." after **Resume and pay** | The charge to end your pause early didn't go through, so the plan stays paused | Select **Manage billing**, update your card, then select **Resume now** again |
| "Pausing isn't available for your plan right now. Refresh the page to see your options." | Your plan changed after **Before you go** opened | Close it and select **Cancel** again to see the current options |
| "Your plan wasn't cancelled, but your scheduled plan change was removed. Try again to cancel it." (or "We couldn't confirm your plan was cancelled, and your scheduled plan change may have been removed. Try again to cancel it.") | Cancelling a plan that had a scheduled plan change failed after removing the scheduled change | Select **Cancel plan** again to finish cancelling (or use the billing-page cancel option if shown) |
| "Your pause changed while this page was open, so nothing was changed or charged. Your options are up to date now." | The pause started, or was taken off on another device, while **Billing** was open | Use the button the **Current Plan** card shows now |
| "Team seat access is blocked until an admin fixes the payment. Every team admin has been notified." | Your organization's payment is past due | Ask an organization admin to fix the payment |
| "This account renews a plan by card.", "This account renews a plan through Google Play." or "This account pays for a plan through the App Store." when you redeem a crypto code | A code can't be redeemed while another plan is set to renew. An App Store plan counts until it ends | Cancel the card or Google Play plan, or wait for the App Store plan to end, then redeem. Or redeem on another Bearly account. The code stays valid. See [Redeem a crypto code](https://bearly.ai/docs/manual/plans-and-credits.md#redeem-a-crypto-code) |
| **Open this page from the browser you paid in** | This browser doesn't have the key to your Bitcoin or Monero checkout | Open the link you saved before you paid. If you lost it, see [If you lose your crypto link](https://bearly.ai/docs/manual/plans-and-credits.md#if-you-lose-your-crypto-link) |
| **We need to check this payment** | A Bitcoin or Monero payment was short, late, or didn't match the checkout | Email support@bearly.ai with the invoice ID on the page. See [If a crypto payment is short or late](https://bearly.ai/docs/manual/plans-and-credits.md#if-a-crypto-payment-is-short-or-late) |
| **You have two paid plans** | Your team seat already includes your personal plan's access | Select **End personal plan** if you don't need it; it ends at its own period end, and nothing is canceled automatically |

See [Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md).

## Models

| You see | Why | What to do |
|---|---|---|
| "ZDR on · Some models hidden" at the top of the model picker | **Zero Data Retention only** is on, so only zero-retention models show | Pick a listed model, or select **Change** to open **Privacy and security** and turn the setting off |
| "ZDR on until settings sync · Some models hidden", or "Settings sync is unavailable. Zero Data Retention routes remain required until Bearly reconnects." | Bearly can't load your settings, so it keeps zero-retention models only to be safe | Check your connection and wait for Bearly to reconnect |
| "Managed account · Some models hidden" | Your organization's policy limits which models you can use | Pick a listed model, or ask your admin |
| "Your organization allows only ZDR models · Some models hidden" | Your organization turned on **Zero Data Retention only**, so only zero-retention models show. Your own setting is locked on with "Your organization requires this." | Pick a listed model. Only an organization admin can turn it off |
| "_Model_ needs the _Plan_ plan or higher. Upgrade to use this model and unlock the rest of its tier." | The model is above your plan | Upgrade from the **Billing** pane that opens, or choose another model |
| A model marked **Unavailable** | The model is suspended | Select **Read the announcement** for details, and choose another model |
| The chat answers with a different model than the one you picked | Your choice isn't allowed right now (organization policy, **Zero Data Retention only** in your settings or your organization's, or plan), so Bearly uses the first available model in the list without changing your saved choice | Pick a model that's allowed |
| "Your team’s policy blocks this model. Choose _models_." (or "Choose an available model from the model picker.") | Your organization's model policy blocks the chat's model | Pick one of the listed models or another available model from the model picker |
| No model button in the composer, and no **Model** in **This chat** | Your organization or project fixed the model | Ask the project owner or your admin |
| **Read Aloud isn't available**, or "Your organization's model policy doesn't allow any speech model, so audio can't be created." | Your organization's policy denies every voice engine | Ask your admin |
| "Your organization's model policy doesn't allow _engine_. Choose another speech model." in Voice Studio | The engine you picked isn't allowed, but another is | Pick another engine in the studio's model switch |
| "No speech model that meets your Zero Data Retention only setting is available, so audio can't be created.", or "_Engine_ doesn't meet your Zero Data Retention only setting. Choose another speech model." | **Zero Data Retention only** allows only the **Studio**, **OpenAI** and **AssemblyAI** voice engines, and your organization's policy may deny them | Pick **Studio**, **OpenAI** or **AssemblyAI** in Voice Studio; if all are refused, ask your admin or turn the setting off |
| "Your organization allows only Zero Data Retention models, and _engine_ isn't one. Choose another speech model.", or "… and none of them is available for speech, so audio can't be created." | Your organization requires **Zero Data Retention only**, which leaves only the **Studio**, **OpenAI** and **AssemblyAI** voice engines, and its policy may deny them too | Pick **Studio**, **OpenAI** or **AssemblyAI** in Voice Studio; if all are refused, ask your admin |

See [Choose and compare models](https://bearly.ai/docs/manual/chat/models.md).

## A feature or command is missing

When a `/` command or a control you expect isn't there, one of these is usually why:

- **Your plan.** Routines, Council of Experts, Best Pick, and choosing a voice model need Pro or higher. Deep Research (Standard) and People Search need Analyst; Deep Research Ultra needs Research. Above-plan features show "_Feature_ requires _Plan_ or higher." or "_Feature_ needs the _Plan_ plan or higher. Upgrade to unlock it." with an upgrade button. See [Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md).
- **Your organization.** An admin can turn off any feature, and a `/` reference can't bring it back. See [Organizations](https://bearly.ai/docs/manual/organizations.md).
- **The desktop app.** Work locally, Computer Use, Bearly Browser, Chrome control, installed skills, and running routines need it. See [Desktop-only features](#desktop-only-features-on-the-web-or-a-phone).
- **What's in the chat.** The document tools appear once the chat or its project has a file. **Read aloud** appears on answers that are all text.
- **The chat's settings.** Web Search, Image Search, and Read Site need **Web** set to **Auto** in the sliders button. Scholar runs only when **Scholar** is **Auto**; `/scholar` forces it for one message. **Code Mode** applies from the message after you choose it in **Execution Mode**.
- **An encrypted chat.** Search Docs and Memories aren't available there. See [End-to-end encrypted chats](#end-to-end-encrypted-chats).

Messages that mean an admin turned something off:

| You see | What to do |
|---|---|
| "Routines are turned off by your team's policy." | Ask your admin to allow **Routines** |
| "Disabled by policy." on a project setting | Ask your admin |
| "Your team's policy turns off _feature_.", such as image generation or web search, from a script or an API call | Ask your admin to turn that feature on. Your organization's feature switches apply to scripts and API keys as well as the app; see [Organizations](https://bearly.ai/docs/manual/organizations.md#which-policy-applies) |
| "Dictation is disabled by your team" or "Your team has disabled audio transcription." | Ask your admin to allow **Cloud dictation** |
| "Disabled by your workspace" in **Chrome extension** settings | Ask your admin to allow **Chrome extension browser** |
| "Your team policy does not allow a publishing audience." | Ask your admin to allow **Public links** or **Share with people and teams** |
| "Member lookup is disabled by an organization admin." | Ask an admin to change **Member directory** |
| "Your organization doesn't allow new end-to-end encrypted chats. Your existing ones stay available." | Ask your admin to allow **End-to-end encryption** |

Other chats that look broken:

| You see | Why | What to do |
|---|---|---|
| A chat with no message box or message controls | You can only read this chat, or its project is locked with a password | Ask the project owner for more access, or unlock the project with its password |
| "Default settings are not available in project chats. Use Project Settings to configure." | Project chats use the project's settings, not **New chats** | Change the defaults in the project's **Settings** |

## Desktop-only features on the web or a phone

| You see | Why | What to do |
|---|---|---|
| "Use the desktop app" or "_Feature_ needs the Bearly desktop app." with **Get Bearly** | The feature runs only in the desktop app | Install the desktop app from **Settings** → **Get desktop app**, then use the feature there |
| "Use Bearly on desktop" or "_Feature_ needs Bearly on a Mac, Windows, or Linux desktop." | Same, on a phone, a tablet, or the iOS app | Open Bearly on a computer with the desktop app |
| **Work locally** opens the download pane: "Work locally lets Bearly read, edit, and run files in a folder you choose — available on the Bearly desktop app." | Local files need the desktop app | Install the desktop app |
| "npm MCP servers require the Bearly desktop app." or **Desktop required** | npm connector servers run on your computer | Add the server in the desktop app |
| "Use Skills in the desktop app" | An older web or desktop version before Skills saved in Bearly rolled out, or a desktop-only local skill | Refresh Bearly on the web or update the desktop app. Local installed skills and scripts still need the desktop app |
| No `/computer` in the `/` menu | Computer Use controls apps on your computer, so it's offered only in the desktop app | Ask from a chat in the desktop app |
| "Records your microphone. To record Zoom, Meet or Teams calls, get the desktop app." under **Start recording** | Recording a call's computer audio needs the desktop app | Use **Call + microphone** in the desktop app on Windows or macOS 13 or later, or record your microphone where you are |
| "_Feature_ needs a newer Bearly desktop app." or **Update Bearly** | Your desktop app is too old for the feature | Select **Update** at the top of the window if it shows, or install the latest version from bearly.ai |
| "This version of the Bearly desktop app does not support Browser." | Same, for Bearly Browser | Update the desktop app |
| "Update Bearly to continue" — "This copy of Bearly is older than one already used on this computer." | An older copy opened after a newer one | Install the latest version from bearly.ai and open it. Until then, you can start new chats in your browser at bearly.ai/dashboard |
| "We can't reach Bearly." in the desktop app | The app can't load Bearly | Check your connection and select **Try again**. If your connection works, quit and reopen Bearly |

## End-to-end encrypted chats

Signing in isn't enough to open your encrypted chats. A new device needs approval from one you already use, your recovery phrase, or a passkey.

### I can't find Privacy & Security on my phone

The iPhone and Android apps hide this row before first setup. [Set up end-to-end encryption in a browser or the desktop app](https://bearly.ai/docs/manual/privacy-and-security.md#set-it-up-on-your-first-device). If you already set it up, check that you're signed in to the same account in both places. Then [approve the phone app](https://bearly.ai/docs/manual/privacy-and-security.md#approve-a-new-device).

### "Approve this device to open this chat"

You see a lock on encrypted chats in the sidebar, **Encrypted chats locked** at the top of the sidebar, or "Encrypted chats are locked on this device" under the new-chat composer. This browser or app hasn't been approved yet. Browsers and apps need separate approval, even on the same computer, and clearing a browser's site data removes its approval.



1. On the locked device, select **Approve** next to either message, or **Approve this device** in **Settings** → **Privacy and security** — this starts an approval request, which lasts ten minutes.
2. On a device that's already approved, open **Settings** → **Privacy and security** and select **Approve a device** — you can now pick the new device.
3. Choose the new device and enter the **Verification code** the new device shows — the new device can then open your encrypted chats. If the approved device is a phone, select "Using an approved phone? Scan instead" on the new device, then use **Scan QR code** under **Approve a device** in Bearly on the phone.
4. With no approved device at hand, use your recovery phrase or a saved passkey on the new device instead.



| You see | Why | What to do |
|---|---|---|
| No Search Docs or **Memories** in an encrypted chat | They aren't available in encrypted chats | Use **Read Doc**, **Scan Doc**, or **Summarize Doc**, or start a chat with standard encryption |
| An encrypted chat doesn't appear in **Search chats and files** | Search leaves encrypted chats out | Find it in the sidebar |
| "Remove attachments before changing encryption" | A draft's encryption can't change once it has files | Remove the files, switch the lock, then attach them again |
| Get Video won't take a YouTube link in an encrypted chat | In encrypted chats, Get Video works only through Bearly's servers, which don't take YouTube links | Download it from a standard chat in the desktop app |
| "Files over 25 MB can't be shared from an encrypted chat yet." | Publishing from an encrypted chat has smaller limits | Share a smaller file, or publish from a standard chat |
| The desktop app stays locked on encrypted chats | Desktop versions 5.2.8 and earlier can't hold the device key | Update the desktop app |

**Lost access?** Lose every approved device, your recovery phrase, and any saved passkey, and nobody can recover your encrypted chats, including Bearly. Keep your recovery phrase somewhere safe. If you've lost it but still have an approved device, select **Replace recovery phrase** in **Settings** → **Privacy and security** and save the new one; the old phrase stops working. Where it's offered, **Store a passkey in my keychain** adds a passkey as a second way back in. See [Privacy and security](https://bearly.ai/docs/manual/privacy-and-security.md).

## Routines

### A routine didn't run

Routines run only in the desktop app, on the device the routine is installed on, while the app is open.



1. Open the routine and check **Run location** — "Not installed anywhere — it won't run." means no device runs it.
2. In the desktop app, select **Install on this device**, or **Move to this device** if another computer owns it — this device now runs the schedule.
3. Keep the desktop app open at the scheduled times — a closed or sleeping computer can't run it.
4. Select **Run now** on the routine's page to test it — this runs the last saved version on this computer right away.



After the computer wakes or the app reopens, Bearly runs at most one catch-up for the latest missed time and lists older ones as "Skipped — device was away". Runs don't wait for end-to-end encryption, so a device that isn't approved for encrypted chats still runs its routines.

| You see | Why | What to do |
|---|---|---|
| **Not installed** or **Overdue** on a routine | No device is running it, or a scheduled run is more than an hour late | Install it on a desktop device and keep the app open |
| "Runs in the desktop app. **Get it**" on the web or a phone | Routines can be managed anywhere but run only in the desktop app | Install the desktop app and the routine on it |
| "Skipped — previous run was still going" | A run was still going when the next time came; runs stop after 25 minutes | Simplify the instructions, or space runs further apart |
| "Routine paused" — "_name_ failed twice in a row. Open Routines to resume it." or **Failing** | Two runs in a row failed | Open the latest run to see why, fix the instructions or tools, select **Resume**, then **Run now** to test |
| "Paused — its chat was deleted." | The routine's chat was deleted and couldn't be recreated | Select **Resume** |
| **Full access needs review** and "Paused for permission review. Review Full access or choose Standard below, then resume the schedule." | The routine changed after you turned on Full access, or that approval no longer holds on this device | Select **Review full access** or **Use Standard**, then **Resume** |
| "Runs go without a browser because the instructions or these settings changed after you approved them. Save to approve them again." | Browser access is tied to the exact instructions you approved | Select **Save** and approve again |
| "It stopped at _site_ because that site isn't approved for this routine. To allow more, edit the routine's browser access." | Runs use only the exact sites you listed; a subdomain is a separate site | Add the site under **Browser access** → **Sites** (up to 20) |
| "Bearly Browser is off in this device's settings, so this run didn't use it. Turn on Enable Browser and Allow chats to use Browser in Settings." | The device's browser settings are off | **Settings** → **Browser**: turn on **Enable Browser** and **Allow chats to use Browser** |
| "Routines can't use Chrome yet, so this run didn't use it. Use Bearly Browser instead." | Routines can't control Chrome | Turn on **Bearly Browser** under the routine's **Browser access** |
| "Your organization doesn't allow Routines to use Bearly Browser, so this run didn't use it." | **Browser in Routines** is off for you | Ask your admin |
| "Routines are a Pro feature." | Routines need Pro or higher | Select **Go Pro** |
| A routine can't run Python, make a chart, or generate images | Scheduled runs have a smaller toolset | Have it write a CSV or an HTML Page, or continue in the routine's chat afterwards. See [Building blocks](https://bearly.ai/docs/manual/combine/building-blocks.md#routines-run-a-smaller-toolset) |
| No email or text after a run | **Email each result** or **Text each result** is off, texts need a verified phone, or the notification filter held it back ("Stayed quiet — nothing met your bar") | Turn on the delivery you want, verify your phone in **Settings** → **Phone and SMS**, or loosen the **Notification filter**. Every run is still in the routine's chat |
| You can't turn on another routine | Up to 10 routines can be active | Pause or delete one |

See [Routines](https://bearly.ai/docs/manual/capabilities/routines.md).

## Connectors and skills

| You see | Why | What to do |
|---|---|---|
| **Web browser required** — "Use Bearly in a web browser to connect and use services that require sign-in. Connections stay in the profile where you set them up." | Services that need a sign-in can't be connected in the iOS app or in an Android app's built-in browser | Connect it in a regular browser or the desktop app |
| A connector you connected elsewhere asks you to **Connect** again | "Connections stay in the profile where you set them up." | Select **Connect** here |
| A connected service isn't used in a chat | A connector does nothing until it's on for that chat | Open the **Connectors** chip and turn it on (**Active**) |
| **Retry** next to a connector | The connection failed | Select **Retry** |
| "Managed by your team policy" | Your admin added this server for you | Ask your admin to change it |
| Your installed skills aren't in the `@` or `/` menu | Local desktop-installed skills work only in the desktop app | Use the desktop app, or copy a text-only local skill with **Use on all your devices** in **Chat Settings** → **Skills**. Skills saved in Bearly and built-ins (**Visualize**, **Bearly AI Models**) work on the web, mobile web, and desktop app |
| An organization's shared skills don't appear in your chats | Accounts managed by another organization receive only that organization's skills. Otherwise, if your email isn't on the organization's domain and an admin added you directly instead of inviting you, its skills wait for your approval | If another organization manages your account, you receive only that organization's skills. Otherwise, open **Chat Settings** → **Skills**, check the organization's name and creator email on the notice above your skills, and select **Turn on** if you know it (or toggle each organization sharing skills with you under **Organization skills**) |

See [Connectors and skills](https://bearly.ai/docs/manual/capabilities/connectors-and-skills.md).

## Email and text

| You see | Why | What to do |
|---|---|---|
| A **Set up text messages** card instead of a text | No verified phone number | **Settings** → **Phone and SMS** → **Set up text messages**, and add a US or Canadian mobile number |
| **Action needed** and **Verify your phone again** | Bearly needs you to accept the current texting terms | Follow the steps in **Settings** → **Phone and SMS** |
| Texts stopped arriving | Texts were turned off, for example by replying STOP | Verify your number again in **Settings** → **Phone and SMS** |
| A routine sent no more texts today | Routines can send up to 3 texts in 24 hours | Use **Email each result** for more updates |
| An email to a teammate wasn't sent | Bearly emails teammates only in a managed organization, found by their exact name or address | Use their exact name or email, or have the email sent to you and forward it |
| An email with attachments wasn't sent | Attachments are limited to 10 files, 20 MB each and 20 MB in total, and an email whose attachments all fail isn't sent | Attach fewer or smaller files, or share a large file with **Share file** instead |
| Email stops working after many sends | Up to 20 emails an hour, each to up to 25 recipients | Wait an hour, or combine messages |

See [Email and text](https://bearly.ai/docs/manual/capabilities/email-and-text.md).

## Research tools

| You see | Why | What to do |
|---|---|---|
| "You can't start another Deep Research run right now. Wait for any run in progress to finish, or check your plan's usage." | You can run one Deep Research at a time, and runs count against your usage | Wait for the current run to finish, and check **Settings** → **Usage** |
| **Create Plan** or **Run Research** opens an upgrade | Standard needs Analyst, checked when you select **Create Plan**; **Ultra** needs Research, checked when you select **Run Research** | Upgrade, or turn **Ultra** off and run Standard if your plan allows it |
| "Deep Research is handling too many requests right now. Wait a few minutes, then try again." or "Deep Research is temporarily unavailable on our side. Try again later." | A temporary problem on Bearly's side | Try again later |
| "Deep Research stopped before it finished." or "Research failed." | The run didn't complete | Type `/deep-research` to start a new run |
| "PDF email didn't send · _reason_" | The report finished but the email failed | Select **View PDF** in the chat |
| No way to cancel a running Deep Research | There's no cancel button once a run starts | Wait. The run keeps going, and the chat picks it back up after a refresh, a restart, or a switch to another device |
| People Search asks you a question before searching | With only a name, it needs one detail to tell people apart | Add a detail such as an employer, a city, or a role |
| Scholar shows "abstract only" for a paper | Bearly could read only that paper's abstract | Ask Bearly to read the paper's open-access PDF if Scholar lists one, or open the paper from its link |
| YouTube's **Find** or **Check claims** is missing | They need web search allowed and some usage left; **Check claims** also needs file uploads | Ask your admin about **Chat web search** and **File uploads**, or wait for your allowance to reset |
| YouTube's **Download to play here** or **Get transcript** is missing | They work only in the desktop app, in a chat that can take files | Open the chat in the desktop app, or ask your admin about **File uploads** |
| Best Pick shows "Limited store coverage in _country_" | Bearly has no store data for that country, so the pick comes from the product catalog and web searches | Check the price at a local store before you buy |
| "That site asked for a bot check instead of showing the page." or "That page only loads its content in a browser." | Read Site got a bot check or an empty page that needs JavaScript, not the content | In the desktop app, ask Bearly to open the link in Bearly Browser. Otherwise download the page or file yourself and attach it |
| A Council of Experts answer reads "This model couldn't answer." | One expert failed; Council needs at least 2 that answer | Ask again, or change the lineup in the panel's **Council settings** |

See [Research](https://bearly.ai/docs/manual/capabilities/research.md).

## Permissions and Full access

| You see | Why | What to do |
|---|---|---|
| **Full access** with a **Paused** badge | The server or this device can't grant Full access right now. The chat keeps your choice and asks before using tools meanwhile | Open **Permissions** and read the notice; the next rows cover each one |
| "Update Bearly to keep using Full access on this device. Until then, Bearly asks before using tools." | The desktop app is too old | Update the desktop app |
| "Your team turned off Full access. Bearly asks before using tools until your team turns it back on." | Your admin turned it off | Ask your admin |
| "Your organization does not allow this tool." when Full access is requested for a tool | Your organization's policy turns that tool off, so Full access can't cover it | Ask your admin to turn the tool on in your policy |
| "Full access isn't available right now. Bearly asks before using tools until it is, then turns Full access back on." | A temporary block | Nothing to do; it turns back on by itself. You can also select **Resume full access** |
| **Start new chats in Full access** shows "Full Access is not available yet.", "Full Access is unavailable for this account.", or "Your team administrator turned off Full Access." | Full access isn't available to your account here | Use **Ask first**, or ask your admin |
| "Could not check Full Access availability. Try again when connected." | Bearly couldn't reach its server | Check your connection and try again |
| Full access still asks before some actions | It never covers deleting, connecting a new service, reading your other chats, sending messages or spending past a reply's limits, translations that show a price first, People Search lookups, Computer Use safety checks, routine consent, or certificate warnings | Answer the card. For sending and spending, **This chat** or **Always** stops the cards |
| You chose **This chat**, and another device asks again | **This chat** answers stay on the device where you gave them | Answer it there too, or choose **Always** to cover every device |
| Cards offer only **Once**, with "Your team requires asking each time." | Your organization doesn't allow Full access for you, so **This chat** and **Always** aren't offered either | Answer each card, or ask your admin about [Agent access](https://bearly.ai/docs/manual/organizations.md) |
| In **Code Mode**, you answered a step's card with **Once**, and cards still come up during the step | The step's card covers the kinds of action it lists. Deleting, reading your other chats, and the per-reply limits always ask on their own, and with "Your team requires asking each time." each action asks for itself | Answer each card. See [One card for a whole step](https://bearly.ai/docs/manual/capabilities/permissions.md#one-card-for-a-whole-step) |
| **Send more messages?**, **Make more images or speech?**, or another "more" card mid-answer | The reply passed its [per-reply limit](https://bearly.ai/docs/manual/capabilities/permissions.md#per-reply-limits) | **Once** for one more, or **This chat** to stop asking in this chat |

See [Permissions](https://bearly.ai/docs/manual/capabilities/permissions.md).

## Bearly Browser, Chrome, and Computer Use

Bearly may also offer an [install card in a desktop chat](https://bearly.ai/docs/manual/capabilities/browser-and-computer.md#install-the-chrome-extension-from-chat).

| You see | Why | What to do |
|---|---|---|
| "Chrome extension not connected" in **Settings** → **Chrome extension** | Chrome control needs the Bearly extension in Chrome | Select **Install Chrome extension**, then keep Chrome and the desktop app open until it says "Connected to Chrome". The extension doesn't need its own sign-in for this |
| "Chrome extension not connected" stays on a Windows PC with the extension installed | Windows desktop versions 5.2.13 and earlier can't connect to Chrome | Update the desktop app to 5.2.14 or later, then keep Chrome and the desktop app open |
| "Finishing secure connection…" | Pairing is in progress | Wait; the status updates on its own |
| **Update Bearly** in the Chrome pane | This desktop version can't manage the connection | Update the desktop app |
| Chrome steps fail in a chat with Full access, and Bearly says the extension needs an update | The extension is too old for Full access | Update the extension in Chrome, or switch the chat to **Ask first** |
| Chrome's debugger banner stays on after the chat ends | Finishing or closing a chat doesn't detach Bearly from Chrome tabs | Ask Bearly to detach from the tab, or quit Chrome or the desktop app |
| A Chrome step fails | The action didn't complete, often because Bearly isn't attached to that tab | Ask Bearly to attach to the tab again, then retry |
| "Browser can keep up to eight tabs open." | Bearly Browser holds up to 8 tabs across chats | Close tabs you don't need |
| No **Browser** pane under **Settings** → **Desktop app** | Your organization turned off **Browser** | Ask your admin |
| Bearly Browser isn't signed in to a site you use | Bearly Browser keeps its own sign-ins | Sign in inside Bearly Browser, or use **Import browser cookies** in **Settings** → **Browser** |
| "Computer Use needs Accessibility and Screen Recording access. Open System Settings → Privacy & Security and enable Bearly in Accessibility and Screen Recording, then try again." The message can name only one of them | macOS hasn't granted Bearly those permissions | Turn on Bearly in each place the message names, then ask again |
| "Computer Use is already working on another task." | One Computer Use task runs per chat | Wait, or select **Stop** on the **Computer** chip |
| Bearly says Computer Use needs macOS 13 or later, and names the macOS version this Mac has | Computer Use doesn't run on macOS 12 or older | Update macOS, then ask again |
| No **Windows Computer Use helper** section under **Settings** → **Runtime** | The helper isn't on this PC, and Bearly no longer installs it | Nothing to fix. Computer Use works without the helper |
| A Windows administrator prompt about the Computer Use helper appears a few seconds after Bearly opens, without you selecting anything | From desktop version 5.2.15, Bearly asks Windows once to remove the helper from a PC that still has it | Approve it to remove the helper. If you decline, the helper stays and Bearly doesn't ask again; **Remove** stays under **Settings** → **Runtime** → **Windows Computer Use helper**. Computer Use works either way |
| "Windows did not remove the Computer Use helper. Administrator approval may have been cancelled." | The Windows administrator prompt was declined, or Windows couldn't finish removing it | Select **Remove** again under **Settings** → **Runtime** → **Windows Computer Use helper** and approve the prompt. Computer Use works either way |
| A message that Computer Use's models are blocked by your workspace's model policy | Your organization allows none of the models Computer Use needs | Ask your admin |

See [Browser and computer use](https://bearly.ai/docs/manual/capabilities/browser-and-computer.md).

## Voice and dictation

| You see | Why | What to do |
|---|---|---|
| **Start voice call** unavailable: "Voice isn't available in this app.", "Voice needs a secure connection.", or "No microphone is available." | Calls need a microphone, a secure connection, and an app version that supports them | Connect a microphone, and open Bearly at bearly.ai or in an up-to-date desktop app |
| "Voice is temporarily unavailable in Firefox. Use Chrome or the desktop app." | Voice calls don't work in that browser | Use another browser or the desktop app |
| **Call failed** — "Voice connection failed." | You started a voice call while offline or Bearly couldn't reach the voice service | Check your connection and start a new call |
| "Choosing a voice model needs a paid plan." | Free calls always use GPT-Live 1.1 | Upgrade to Pro or higher to choose the model |
| "Your team's model settings leave no voice for calls." | Your organization's model list leaves out OpenAI, and allows neither GPT 6 Luna on Azure nor, on a paid plan, Grok Voice | Ask a team admin to allow **All models served by Azure AI Foundry** |
| A call ended by itself | Calls end after 30 seconds of silence, including while muted, or with "Voice connection stalled." | Start a new call |
| "This voice session reached its limit. Start a fresh one anytime." | Each call has a usage limit | Start a new call |
| "Voice can start once this reply finishes." on **Start voice call** | In most chats, a call can't start while an answer runs or messages wait to send | Wait for the answer, or select **Stop**, then start the call |
| "Voice hit its action limit for this turn." | A single turn can run a limited number of tool steps, and the call ends when it runs out | Start a new call and ask again, or continue by typing |
| A spoken "yes" doesn't approve a card | Some voice models can't take a spoken answer, and some cards, such as routine permissions, must be answered on screen | Answer the card on screen |
| Bearly won't open the live interpreter, or **Start interpreting** shows "Your organization turned off the live interpreter." | Your organization has turned off **Live interpreter** or **Voice** | Ask your admin |
| "The interpreter doesn't speak one of these languages yet. Pick another pair and try again." | One of the two languages isn't available | Select a language on the card to pick another, then **Try again** |
| "Microphone access is off. Turn it on in your browser or system settings, then try again." on the interpreter card | The browser or system blocked the microphone | Allow the microphone for Bearly, then select **Try again** |
| "The connection dropped. Try again to keep going; the transcript stays." | The interpreter lost its connection | Select **Try again**; new lines join the same card |
| "This session reached its limit. Start a fresh one anytime." on the interpreter card | A session ends after 60 minutes or at its usage limit | Ask Bearly for a new session |
| The interpreter card reads **Interpreted** before you stopped it | A session ends after 10 minutes muted, or when you start a voice call or a session in another chat | Ask Bearly for a new session |
| The original line under a translation is cut short | The written original sometimes stops before the speaker did | Nothing to fix: the translation isn't affected |
| The dictation microphone opens **Settings** | Dictation is off by default | Turn on **Enable dictation** in **Settings** → **Chats** → **Dictation** |
| "Microphone access failed. Check your browser or system permission." | The browser or system blocked the microphone | Allow the microphone for Bearly in your browser or system settings; in the iOS app, in iOS Settings |
| "Transcription is unavailable. Try again." or "Dictation could not finish. Try again." | Dictation failed | Try again |
| Dictation stops on its own | Dictation stops after 10 minutes | Start it again |
| "Some of your words may be missing." with "What Bearly heard is in your message." | The connection dropped during dictation and hadn't come back when you stopped. Bearly puts what it heard in the composer and doesn't send it, even with **Send immediately** | Read the draft, then add what's missing |
| "Transcription reached its usage limit." with "What Bearly heard is in your message." | Dictation hit a usage limit. What it heard is in the composer, not sent | Read the draft and send it yourself |
| The push-to-talk key does nothing in other apps | Dictation works only while Bearly is focused | Click into Bearly first |

See [Voice](https://bearly.ai/docs/manual/chat/voice.md).

## Meetings

| You see | Why | What to do |
|---|---|---|
| "Computer audio is not supported on this device. Bearly will record your microphone only." | Computer audio needs Windows, or macOS 13 or later | Record with the microphone, or use a supported computer |
| "Screen Recording access is off, so Bearly will record your microphone only." | macOS needs Screen Recording to capture computer audio | Turn on Screen Recording for Bearly in macOS settings |
| "Microphone access is required to start recording." with **Open microphone settings** | The desktop app can't use the microphone | Select **Open microphone settings**, allow Bearly, then start again |
| "You closed the microphone prompt. Try again and choose Allow." | The browser's microphone prompt was closed without an answer | Select **Try again** and choose **Allow** |
| "Microphone is blocked for this site." with steps for your browser | The browser blocked the microphone for Bearly | Follow the steps in the message to allow the microphone, then select **Try again**. The steps for each browser are in [Meetings](https://bearly.ai/docs/manual/capabilities/meetings.md#if-the-microphone-is-blocked) |
| "Microphone is off for Bearly. Turn it on in your phone’s Settings, under Bearly, then try again." | The iOS app doesn't have microphone access | Turn on **Microphone** in iOS **Settings** → **Bearly**, then select **Try again** |
| "Your microphone couldn’t start." or "Bearly couldn’t find a microphone." | Another app is using the microphone, or none is connected | Close the other app or pick another input in your system settings, or connect a microphone, then select **Try again** |
| "Recording stopped at 3 hours, the longest a recording can run." | Recordings are capped at 3 hours; everything recorded is kept | Start a new recording to continue |
| "14 min wasn’t recorded, because this device was locked or asleep, or Bearly was in the background." while recording, or "14 min not recorded" beside the timer | A sleeping computer, a locked phone, or a phone showing another app can't record | Recording is on again. Keep Bearly open with the screen on |
| "14 min of this meeting wasn’t recorded, from 12:48." on a recording | The same, found after the meeting; the time is where the gap starts in the audio | The missing part can't be recovered. The rest is saved. See [Meetings](https://bearly.ai/docs/manual/capabilities/meetings.md#if-part-of-the-meeting-wasnt-recorded) |
| "Recording stopped because this device was asleep, or Bearly was in the background, for 5 hr 9 min." | The sleep ended the recording. In a browser on Windows, any sleep can do this. Elsewhere, Bearly stops a recording started 3 hours ago or more when you've been away at least 10 minutes | What came before is saved. Start a new recording to continue |
| "Recording stopped because the microphone was disconnected or turned off." | The microphone went away and Bearly couldn't open another | What came before is saved. Connect a microphone, then start a new recording |
| "This device needs at least 250 MB free before starting a recording." | Recording needs at least 250 MB free on the device | Free up space, then start again |
| "Live transcript paused at the account limit. Audio recording continues." | Your allowance ran out | Keep recording; the audio is saved. Add credits or wait for the reset before the next recording |
| **Retry upload** on a recording | The upload didn't finish; the audio is still on this device | Select **Retry upload** |
| A browser refresh stopped the recording: "Recording stopped at 8:41, when Bearly was closed or reloaded." | Refreshing stops capture in a browser; what was saved stays | Avoid refreshing while recording, or use the desktop app, which keeps recording across reloads |
| "You’ve used today’s free AI." or "You’ve used this month’s free AI." on a recording | The Free plan's allowance ran out before the final transcript was done; the recording is saved | Select **Go Pro** to finish it now, or wait until free AI is back and select **Finish transcript** |
| "The summary couldn’t be written. Your transcript is unchanged." | Writing the summary failed | Select **Try again** |
| A recording has **Create summary** instead of a summary | Automatic summaries come from the device that made the recording, once its final transcript is ready; older recordings don't have one | Select **Create summary** |
| **Ask about this meeting** and **Add to chat…** say "Available once the transcript is ready." | They wait for the final transcript | Wait for **Transcribing** to finish |
| "File uploads are turned off by your organization" on a meeting | Your organization turned off **File uploads**, which Ask, **Add to chat…**, and **Add to project** need | Use **Copy** or **Download transcript**, or ask an admin |

See [Meetings](https://bearly.ai/docs/manual/capabilities/meetings.md).

## Sharing and Pages

| You see | Why | What to do |
|---|---|---|
| **Publish** is greyed out: "Use Share to add a preview image and conversation brief before publishing an update." | A Page must be prepared before it's published | Select **Share file** on the Page or **Share** in the chat's top-right corner; preparation starts right away |
| "Choose a Page under 9 MB or a file under 300 MB." | The item is too large to share | Share a smaller version |
| "Using simple artwork; review it before publishing" | Artwork couldn't be generated | Check the preview, then publish or **Prepare again** |
| "Building stopped. Nothing was published." | You selected **Stop building** or stopped the reply from the chat | Select **Prepare again** |
| "Your plan can't make a Page right now. The chat shows why and what to do next." | Your plan doesn't cover preparing a Page | Select **Back to chat** and follow the message there |
| No **Share** button | The chat is read-only, or your organization turned off **Sharing** | Ask the project owner or your admin |
| **Allow cookies to open this Page.** — "You signed in, but your browser didn't keep the cookie this Page needs. Allow cookies for bearly.sh, then open the Page's link again." | Private Pages sign in on `bearly.ai` and set a cookie for `bearly.sh`, which your browser blocked | Allow cookies for `bearly.sh` in your browser settings, then open the Page's link again |

See [Pages and Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md).

## Projects and organizing chats

| You see | Why | What to do |
|---|---|---|
| "Unarchive this chat before deleting it." or "Delete · unarchive first" | Archived chats can't be deleted | Select **Unarchive**, then **Delete** |
| A chat won't move into a project | Chats can't move into an archived project | Unarchive the project first |
| A project's chats are read-only and its tabs ask for a password | The project is locked with a password | Enter the project's password. **Lock all data** in **Settings** → **Profile** locks every password-protected project again |
| "Only owners can manage encryption." | Only a project's owners can change its password | Ask the owner |
| "Only project writers and owners can change shared project settings." | Your role can't change shared settings | Use **Your chat settings** on the project's **Settings** tab, or ask the owner |
| **A folder sync is waiting** on a project's **Files** tab | Synced folders only run automatically on the device that set them up, and need confirmation again after signing out or if a collaborator added a folder matching this computer | Select **Resume** only if you set up that folder sync yourself; otherwise select **Not now** |
| A synced folder lost access on your computer | The operating system needs you to grant access to the folder again | In the desktop app (5.3.0 or later), open the synced folder's **…** → **Edit…**, select **Choose folder again…**, and pick the same folder ("Folder access restored.") |
| "You can only share with organizations you're a member of. Nothing was shared." | You can share projects only with organizations and groups you belong to | Join the organization first, or share with an organization you're a member of |
| **Install this project's skill?** or **Couldn't install here** on a shared project's **Settings** tab | In the desktop app, local skills added by a shared-project collaborator ask once per device before installing (and refuse `file://`, bare local, and UNC paths) | Select **Install** only if you trust the source. If the row shows **Couldn't install here**, read the reason under it |

See [Projects](https://bearly.ai/docs/manual/projects.md).

## Sign-in and devices

| You see | Why | What to do |
|---|---|---|
| The Loading page says “Your organization allows Bearly only on its own network. Connect to it, then reload.” | Your organization requires you to use its network to open Bearly | Connect to your organization’s network, then select **Reload** |
| Only an email field on the sign-in screen in the earlier web-based iOS app | The earlier app signs in with an emailed code only | Enter your email, then the code |
| "Codewords invalid. Make sure you typed them in correctly." | The three-word code didn't match | Paste or type the three words exactly as emailed |
| "This code has expired. Send another code below, …" | A code works for 30 minutes after it's sent | Select **Send another code** and use the code from the newest email, or sign in with Microsoft or Google where they're offered |
| "Too many sign-in attempts. Wait a few minutes and try again." | Too many wrong codes were entered in a short time | Wait a few minutes, then enter the code again |
| No code email after a few minutes | Some school and work email systems hold messages for several minutes | Check spam, or wait: the code still works when it arrives within 30 minutes. A minute after the **Check your email** screen opens, **Send another code** emails a new one. If the screen then says "Either code works", use whichever email arrives first; otherwise use the newest. You can also sign in with Microsoft or Google instead |
| **Your browser blocked Bearly**, **Choose Allow in your browser**, **Sign in with email in Bearly**, or **Desktop sign-in didn't finish** | On Desktop 5.2.5 and later, Google and Microsoft sign-in redirects straight back to the app without a browser prompt. Older desktop builds hand off locally, which browsers (especially Safari) can block | Update the desktop app to 5.2.5 or later, follow the on-screen unblock steps and select **Retry desktop sign-in**, or return to Bearly and sign in with an emailed code |
| **You're already signed in** after you go back to Google's page and choose an account | The first Google sign-in finished, and each sign-in works once | Select **Return to Bearly** to keep the account shown, or **Use another account** to sign in with a different one |
| "Open a webpage" or dimmed buttons in the browser extension | Browsers don't let extensions read protected pages such as browser settings or extension stores | Open an ordinary `http` or `https` web page |
| **Disconnect Bearly** couldn't reach Bearly | Each browser gets its own extension key, and revoking it online failed | Open **Settings** → **Devices** → **Browser extension and API keys** in Bearly and remove that browser extension's key there |
| "Bearly will soon need macOS 13 or later. Update macOS in System Preferences to keep getting Bearly updates and security fixes." | Desktop 5.2.16 and later need macOS 13 or later; Macs on macOS 12 or older stay on 5.2.15 and no longer receive updates or security fixes | Update macOS; **How to update** opens Apple's steps. You can close the note to hide it |
| A device you don't recognize in **Settings** → **Devices** | Your account is signed in there | Select **Sign out** on it, or **Sign out all other devices** |
| The browser extension shows **Connect Bearly** again, or says "You were signed out. Connect Bearly to continue." | It was disconnected, or its key was removed under **Settings** → **Devices** → **Browser extension and API keys**. Your extension conversations and settings stay | Open the extension and select **Sign in with Bearly** |
| "Bearly needs to update to continue." in the browser extension | The extension is older than Bearly allows | Update the extension in Chrome, then try again |

See [Get Bearly](https://bearly.ai/docs/manual/get-bearly.md) and [Privacy and security](https://bearly.ai/docs/manual/privacy-and-security.md).

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Use Bearly from scripts and agents](https://bearly.ai/docs/manual/api-and-agents.md)
- [Next: Glossary](https://bearly.ai/docs/manual/glossary.md)
- [Related: Privacy and security controls](https://bearly.ai/docs/manual/privacy-and-security.md)
- [Related: Work with answers](https://bearly.ai/docs/manual/chat/answers.md)
- [Related: Tune a chat: settings, style, reasoning, and memory](https://bearly.ai/docs/manual/chat/settings.md)
- [Related: Write, attach, and send](https://bearly.ai/docs/manual/chat/compose.md)
