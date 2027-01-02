---
title: "Talk to Bearly: dictation, voice calls, and the live interpreter"
description: "How to speak to Bearly instead of typing, with push-to-talk dictation into the message box, live voice calls that can run actions, and a live interpreter for a spoken conversation between two languages, plus Read aloud, every Dictation and Voice setting, plan and platform requirements, and limits."
canonical: "https://bearly.ai/docs/manual/chat/voice/"
markdown: "https://bearly.ai/docs/manual/chat/voice.md"
---

# Talk to Bearly: dictation, voice calls, and the live interpreter

HTML: [https://bearly.ai/docs/manual/chat/voice/](https://bearly.ai/docs/manual/chat/voice/)

> How to speak to Bearly instead of typing, with push-to-talk dictation into the message box, live voice calls that can run actions, and a live interpreter for a spoken conversation between two languages, plus Read aloud, every Dictation and Voice setting, plan and platform requirements, and limits.

You can talk to Bearly in two ways. **Dictation** turns what you say into text in the message box, so you can check it before sending. A **voice call** is a live spoken conversation in which Bearly answers out loud and can run the chat's tools while you talk. The **live interpreter** is for talking with another person: Bearly says each of your lines aloud in their language, and each of theirs in yours. **Read aloud** works the other way and plays an answer to you.

| You want | Use | Control |
| --- | --- | --- |
| To speak a message and review it before it's sent | [Dictation](#dictation) | Microphone icon in the top-right corner of the message box, or hold <kbd>Right Shift</kbd> |
| A back-and-forth conversation out loud, hands-free | [Voice call](#voice-calls) | **Start voice call** (sound-wave icon) next to Send |
| To talk with someone who speaks another language | [Live interpreter](#live-interpreter) | Ask in the chat, for example "Interpret for me, English and Spanish" |
| To hear an answer | [Read aloud](#read-aloud) | **Read aloud** under the answer |

## Dictation

Dictation is push-to-talk speech to text. Speak, and Bearly writes the words into the message box, optionally cleaning up punctuation and phrasing first.

**Use it when:** writing a long prompt faster than you can type, describing a problem while looking at something else, or capturing an idea mid-thought.

**You need:** any plan. Admin controls **Dictation** and **Cloud dictation** (under **Media & Creativity**). Works on the web app, phone browsers, the desktop app, and the iOS app.



1. Select the microphone icon in the top-right corner of the message box — the first time, it opens **Settings** → **Dictation**, because dictation starts off.
2. Turn on the switch at the top of the **Dictation** pane — the pane reads "Click the dictation button to start or stop. You can also hold Right Shift while you speak."
3. Back in the chat, select the microphone and speak — a rising tone plays, the icon becomes a filled square, and a strip at the top shows "Listening…" with your words as they come in.
4. Select it again to stop — a falling tone plays, and the text fills the message box.



To dictate without clicking, hold <kbd>Right Shift</kbd> while you speak and let go when you're done. A brief tap doesn't start it, and pressing any other key cancels. The shortcut works while the Bearly window is focused; there's no system-wide shortcut.

While dictation works, the strip shows its progress: "Preparing transcription…", "Opening microphone…", "Connecting to transcription…", "Listening…", "Finishing transcript…", and, with cleanup on, "Cleaning up with" the model's name.

**What you get:** your words in the message box, ready to edit and send, or sent straight away if you chose **Send immediately**.

**Limits:** a recording stops on its own after 10 minutes. If something goes wrong you'll see "Microphone access failed. Check your browser or system permission.", "Transcription is unavailable. Try again.", or "Dictation could not finish. Try again."

### Dictation settings

Open **Settings** → **Dictation** (in the **Chats** section). Settings sync across your devices.

| Setting | What it does | Default |
| --- | --- | --- |
| Switch at the top of the pane | Turns dictation on | Off |
| **Language** | The language you speak. **Auto-detect** lets Bearly work it out; pick a language if your words come back in the wrong one. Settings says so if the language you pick or your system language isn't supported | **Auto-detect** |
| **Keyboard shortcut** ("Hold while Bearly is focused.") | The push-to-talk keys. Select the shortcut, then at "Press your shortcut" hold the keys you want (1 to 6 keys) and let go. The switch beside it turns push-to-talk off | <kbd>Right Shift</kbd> |
| **After dictation** | **Fill the composer** puts the text in the message box. **Send immediately** sends it as a normal message, with all the chat's tools | **Fill the composer** |
| **Transcript cleanup** ("Fix punctuation and phrasing with a fast, low-reasoning model.") | Tidies the transcript before it reaches the message box. **Model** picks the cleanup model from those your plan and organization allow. **Instructions** ("Applied after transcription. The original audio is not sent.") tells it how | Off |
| **Vocabulary** ("Names, acronyms, and technical terms.") | Terms the cleanup model should spell correctly. Used only when cleanup is on | Empty |
| **Replacements** ("One exact spoken → written pair per line.") | Swaps exact words you say for what you want written, matched as whole words and ignoring case, before and after cleanup | Empty |

Write each replacement on its own line with an arrow; `=>` works too:

```text
bearly → Bearly
q four → Q4
acme corp => ACME Corporation
```

If cleanup fails, Bearly uses the raw transcript without a message, so you never lose what you said.

The pane also says: "Live audio is sent through Bearly for transcription." If your organization has turned off **Cloud dictation**, the pane says "Your team has disabled audio transcription." and the microphone shows "Dictation is disabled by your team". With **Dictation** off, there's no microphone icon and no **Dictation** pane.

## Voice calls

A voice call is a live conversation: you talk, Bearly answers out loud, and you can interrupt it at any point. During the call Bearly can use the same tools as the chat, such as web search, images, Run Python, Pages, and connectors, and it asks for approval the same way.

**Use it when:** thinking a problem through out loud, practicing a pitch or interview, getting step-by-step help while your hands are busy, or asking Bearly to look something up and build something without typing.

**You need:** any plan; calls use your plan allowance. Admin control: **Voice** (under **Media & Creativity**). A microphone and a secure connection. Works in the web app, phone browsers, the desktop app, and the iOS app; not in Firefox ("Voice is temporarily unavailable in Firefox. Use Chrome or the desktop app.").



1. Select **Start voice call** — the sound-wave icon just left of Send. Allow microphone access if asked.
2. Talk — you can start right away. The message box becomes a call bar that shows "Listening", "Thinking", or "Speaking", a timer, and the model's name. While the call connects, it shows "Listening" with "Connecting…" under it, and Bearly answers what you said once the call connects.
3. Interrupt whenever you like — start talking and Bearly stops to listen.
4. Use **Mute microphone** and **Unmute microphone** as needed, including while the call connects; nothing you say while muted is sent. Pick a different microphone from the call bar; Bearly remembers your choice on that device.
5. Select **End call** when you're done.



If the connection fails before the call starts, Bearly sends what you said as a normal message instead. The call bar shows "Voice couldn't connect. Sending what you said as a message…" and then "Voice couldn't connect, so what you said was sent as a message." If the message can't be sent, your words come back to the message box, or to the queue if you've already typed something there, so nothing you said is lost. This needs your organization to allow **Dictation** and **Cloud dictation**; without them, words said before a call that never connects aren't sent.

**What you get:** a call card in the chat with the status, length, and model, and **Show transcript** with "You:" and "Bearly:" lines. In web calls, a Bearly reply you interrupted mid-sentence is marked "· Cut off" in the transcript. Later typed messages in the chat can see that transcript. The card has no audio playback.

### What Bearly can do during a call

- **Run actions.** It works through the chat's tools one at a time. Each question can take up to 12 action rounds; past that Bearly answers with what it has, and the call stays open for your next question.
- **Ask for approval.** The call bar shows "Approval needed". Some voice models accept spoken answers: "yes", "no", "don't ask me again" (the same as **This chat**), or "stop". Others need you to select the on-screen approval card. Connector sign-in always happens on screen.
- **Use the chat so far.** A call starts with the chat's recent turns as background, including what each side said in earlier calls in the chat (keeping the newest turns whole), so you can pick up a typed or spoken conversation by voice.
- **Name its sources.** When Bearly looks something up during a call, it says where the information came from, such as "according to the planning memo", instead of reading out source markers or links.

### Ask Bearly to show you pictures

During a voice call in the web app, say “Show me the Eiffel Tower at night.” Bearly can show up to four pictures at a time, each with a short label. It can use pictures it finds during the call or images it generated earlier in the same chat.

While you're on the call, the pictures appear inside the call card in place of Bearly's icon, and they stay in a card below the call after you hang up. Select a picture during or after the call to see it larger. For a web result, select the arrow in the corner to open the source page. Other image search results stay in the chat too.

Bearly can't show pictures during a call in an end-to-end encrypted or incognito chat.

<ThemeScreenshot
  lightSrc="/images/docs/manual/chat/voice/call-pictures-light.png"
  darkSrc="/images/docs/manual/chat/voice/call-pictures-dark.png"
  alt="Below the call transcript, a card shows the two themes the caller asked to compare, labeled Light and Dark."
/>

### Choose the voice model

Open **Settings** → **Voice** (in the **Chats** section). It reads "Voice calls use this model to listen, answer, and run actions. Calls use your plan allowance."

- On paid plans, pick **GPT-Live 1.1** (the default), **Gemini 3.8 Live**, **Gemini 3.8 Live Extended Thinking**, **Gemini 4 Live**, or **GPT-Live 1.2** under **Model** ("Takes effect on your next call.").
- On the Free plan, calls use **GPT-Live 1.1** and the list shows "Choosing a voice model needs a paid plan." See [Plans and credits](https://bearly.ai/docs/manual/plans-and-credits.md).
- Each model speaks in its own voice; there's no separate voice picker.
- If a call switches to a backup model, the call bar adds "· fallback" after the model name.

With your own **Zero Data Retention only** setting on, **GPT-Live 1.1** and **GPT-Live 1.2** calls run with zero data retention. The Gemini voice models keep standard retention, and you can still pick them. When your organization requires **Zero Data Retention only**, every call runs with zero data retention: on **GPT-Live 1.2** if you picked it, and on **GPT-Live 1.1** otherwise. With either on, each model in the list shows "Zero data retention" or "Standard retention".

If the private service has no room for **GPT-Live 1.2**, the call uses **GPT-Live 1.1** there instead. If that's full too, the call doesn't start and says "Private voice is busy. Try again in a minute." Bearly never moves it to a service that keeps data. GPT 6 Luna writes the answers. If your organization's model list leaves out GPT-Live or GPT 6 Luna on Azure, calls use **Grok Voice** instead, which also has zero data retention, if you have a paid plan and the list allows it. Otherwise the call doesn't start and says your team's model settings leave no private voice. A team admin can fix that by allowing **All models served by Azure AI Foundry** in the model list. Dictation keeps working either way. See [Zero Data Retention for an organization](https://bearly.ai/docs/manual/organizations.md#zero-data-retention).

The iPhone and Android apps don't show these labels yet. There, your own setting covers GPT-Live calls once you've opened Bearly on the web or in the desktop app with the setting on. Voice calls can't start in those apps while your organization requires **Zero Data Retention only**.

Calls also follow your organization's model list, whatever your privacy settings. If the list leaves out OpenAI, calls never run on OpenAI. They run on Azure when the list allows GPT 6 Luna there. If it doesn't, a call in the web or desktop app uses **Grok Voice** when you have a paid plan and the list allows it, or doesn't start and says "Your team's model settings leave no voice for calls." A team admin can fix that by allowing **All models served by Azure AI Foundry**. See [how model lists cover voice](https://bearly.ai/docs/manual/organizations.md#which-policy-applies).

**Limits:**

- A call ends after 30 seconds of silence, including while you're muted.
- If you start a call while offline, it fails and ends right away with **Call failed** and "Voice connection failed."
- If the connection stops making progress, the call ends with "Voice connection stalled."
- Each call has a usage limit. When it's reached, the call bar shows "Voice limit reached" and the card says "This voice session reached its limit. Start a fresh one anytime." In most chats, the card reads **Call ended** instead.
- In most chats, **Start voice call** is unavailable while Bearly is answering or messages are waiting to send; its tooltip reads "Voice can start once this reply finishes."
- In most chats, if your organization turns off **Voice** during a call, the call ends before Bearly runs its next action.
- On iOS the screen stays awake during a call, and the call doesn't continue in the background.
- If the button is unavailable, its tooltip says why: "Voice isn't available in this app.", "Voice needs a secure connection.", or "No microphone is available." Older desktop app versions without microphone support show no button; update the app.
- Voice calls don't run in [Routines](https://bearly.ai/docs/manual/capabilities/routines.md).

## Live interpreter

The live interpreter lets you hold a spoken conversation with someone who speaks another language. Each of you talks in your own language. Bearly says every line aloud in the other language and writes both versions into a card in the chat, so you can read along.

**Use it when:** talking with a contractor, a landlord, a doctor's receptionist, a shop, or a relative, in person with one device between you.

**You need:** any plan. A session uses your plan allowance by the minute of audio, the same way voice calls do; nothing is used until you start it. Admin controls: **Voice** and **Live interpreter** (under **Media & Creativity**). A microphone and a secure connection. Works in the web app, phone browsers, and the desktop app, including Firefox, where voice calls don't run.



1. In a chat, ask for it and name the two languages, for example `Interpret for me, English and Spanish`. — A **Live interpreter** card appears with your language on the left and theirs on the right. If you name only the other person's language, Bearly assumes yours is the one you're writing in.
2. Check the pair. Before you start, select either language to pick another from the list, or select **Swap languages** if Bearly has them the wrong way round.
3. Select **Start interpreting** and allow microphone access if asked. — The card reads **Connecting**, then **Interpreting** with a timer: "Speak either language. Bearly says each line in the other."
4. Talk in turns. — Whoever is speaking is highlighted. Bearly says each line aloud in the other language, and the line appears in the card in both languages as it's said.
5. Use **Mute microphone** to pause without ending the session; while muted, the card reads "Your microphone is off. Unmute to keep interpreting."
6. Select **Stop interpreting**, the red button at the end of the card's controls, when you're done. — Lines Bearly was still saying finish, and the card reads **Interpreted** with the session's length and the two languages.



<ThemeScreenshot
  lightSrc="/images/docs/manual/chat/voice/interpreter-live-light.png"
  darkSrc="/images/docs/manual/chat/voice/interpreter-live-dark.png"
  alt="A Live interpreter card under the request Interpret for me, English and Spanish. The header reads Interpreting with a timer, then the English and Spanish pair with the swap arrows, a microphone button, and a red stop button. Below are You, English, and Them, Spanish, with Them highlighted as speaking. The transcript has an English column and a Spanish column: what each person said in their own language, and what Bearly spoke aloud in the other."
/>

On a computer, the card shows the two languages side by side: what each person said, marked **You said** or **They said**, and what Bearly said, marked **Spoken aloud**. In a narrow window or on a phone, it shows one conversation: each line in the listener's language in large text with what was said under it, and **Mute** and **Stop** buttons that stay in view at the bottom of the chat while you talk. The status line shows what's happening on both wide and narrow screens, such as "Listening for English or Spanish" or "Hearing Spanish · speaking English next".

**What you get:** a card in the chat with every finished line in both languages. Bearly doesn't keep the audio. Later typed messages in the chat can read the transcript, so you can ask for a summary, a list of what was agreed, or a reply to send.

**Privacy:** the audio goes to a speech translation model that runs with zero data retention, so the model's provider keeps nothing once the session ends. This doesn't depend on **Zero Data Retention only**; every session works this way. Bearly doesn't record the audio. The transcript is saved in the chat like the rest of the conversation, and when you ask about it later, the chat's model reads it like any other message.

**Limits:**

- Two languages per session, chosen from 78, among them English, Spanish, French, German, Portuguese (Brazil or Portugal), Chinese (Simplified or Traditional), Japanese, Korean, Hindi, Arabic, Vietnamese, Filipino, Ukrainian, and Russian. If you ask for a language it doesn't speak, Bearly says so and opens nothing. The two can't be versions of one language, such as Brazilian and European Portuguese. Once people have spoken, the pair can't change; ask for a new session.
- **Swap languages** works at any point, even mid-session: it only relabels who is "You" and who is "Them".
- Sometimes the original line under a translation is shorter than what was said. The translation spoken aloud isn't affected.
- Bearly plays both directions through the same speaker, so use the device's speaker rather than headphones when you're sharing one device.
- A session ends after 60 minutes, after 10 minutes muted, or when it reaches its usage limit, which is the same as a voice call's. In ordinary conversation that's about 20 minutes on Pro and about 5 on Free; higher plans reach the 60-minute limit first. At a limit the card reads "This session reached its limit. Start a fresh one anytime."; ask for a new session to keep going.
- If the connection drops, the card reads "The connection dropped. Try again to keep going; the transcript stays." **Try again** continues in the same card.
- One session or voice call runs at a time. Starting a voice call, or a session in another chat, ends the one that's running.
- If your organization has turned off **Live interpreter** or **Voice**, Bearly doesn't offer the interpreter, and **Start interpreting** on an earlier card shows "Your organization turned off the live interpreter."
- The interpreter doesn't run in [Routines](https://bearly.ai/docs/manual/capabilities/routines.md), and Council experts can't open it.

For a worked example that ends with a written summary, see [Talk with someone in another language, then get it in writing](https://bearly.ai/docs/manual/combine/everyday-recipes.md#talk-with-someone-in-another-language-then-get-it-in-writing).

## Read aloud

Under any answer that's all text, select **Read aloud** to hear it; it skips the source markers shown in the answer and, when the answer has more than one part, reads only the first part that still has text. It uses a standard voice unless you turn on **Use for Read Aloud** in Voice Studio to use your preferred engine and voice; if that engine isn't available, Read aloud uses another one and switches voices if needed. Delivery settings apply only when the engine supports them.

Long answers can take longer to start. Select **Read aloud** again to stop while Bearly prepares the audio or while it plays.

**You need:** any plan. Admin control: **Text to speech**. Your organization's **Model access** policy and **Zero Data Retention only** also decide which voice engines it can use; when none is left, a notice reads **Read Aloud isn't available** with the reason.

For downloadable recordings, voice presets, and comparing voices, see [Text to speech](https://bearly.ai/docs/manual/capabilities/images-video-audio.md#text-to-speech).

## Try this

### Dictate a complex task and send it hands-free

You speak a full request and Bearly starts working without you touching the keyboard again.

**Why it works:** with **After dictation** set to **Send immediately**, a finished dictation is sent as a normal message, so it can use every tool the chat offers, including Pages and Run Python.

**You need:** any plan. Admin controls **Dictation** and **Cloud dictation**.



1. In **Settings** → **Dictation**, set **After dictation** to **Send immediately**, and turn on **Transcript cleanup** for cleaner text.
2. In a chat, hold <kbd>Right Shift</kbd> and speak the request, then let go.

   ```text
   Build a Page that tracks my weekly running miles, with a line chart, a weekly goal I can change, and a streak counter.
   ```

3. Watch the answer arrive — the Page opens in the chat like any other.



**Swap in:** **Fill the composer** when you want to review before sending; Vocabulary entries for product names you use often.

**If it stalls:** if a name comes out wrong every time, add a line under **Replacements**, such as `bearly → Bearly`.

### Ask a voice call to look something up and build a tool

You get a working Page from a spoken conversation.

**Why it works:** a call has the chat's tools, so web search and Page building can both run during the conversation, one action at a time.

**You need:** any plan. Admin controls **Voice** and **Web**.



1. Select **Start voice call**.
2. Say what you need.

   ```text
   Look up today's euro to dollar exchange rate and make me a currency converter Page that uses it.
   ```

3. Approve any action you're asked about — by voice where the model accepts it, or on screen.
4. End the call and open the Page in the chat.



**Swap in:** "Make a packing list for a three-day trip and email it to me"; "Find three recent articles on this and summarize them."

**If it stalls:** if you hear "Voice hit its action limit for this turn.", ask for the next step in a new sentence, or finish by typing in the chat, which can see the call's transcript.

### Proofread your writing by ear

You hear your own draft read back, which makes clumsy sentences easier to catch.

**Why it works:** Voice Studio's **Proofread by ear** preset picks a neutral, even delivery that reads exactly as written and pauses at punctuation, and **Use my message** fills the script with what you wrote.

**You need:** any plan. Admin control **Text to speech**.



1. Paste your draft and send it with `/say`.

   ```text
   /say Paste your draft here.
   ```

2. In Voice Studio, pick **Proofread by ear** under "What are you making?", then **Generate**.
3. Listen with the text highlighted, then fix what sounded off.



**Swap in:** [Fix Grammar](https://bearly.ai/docs/manual/capabilities/documents.md#fix-grammar) for line-by-line suggestions; **Read aloud** on Bearly's revised version.

**If it stalls:** for a long document, record one section at a time.

## Related

- [Write, attach, and send](https://bearly.ai/docs/manual/chat/compose.md)
- [Make images, video, and audio](https://bearly.ai/docs/manual/capabilities/images-video-audio.md)
- [Record and use meetings](https://bearly.ai/docs/manual/capabilities/meetings.md)
- [Settings reference](https://bearly.ai/docs/manual/settings-reference.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Tune a chat: settings, style, reasoning, and memory](https://bearly.ai/docs/manual/chat/settings.md)
- [Next: Keyboard shortcuts](https://bearly.ai/docs/manual/chat/shortcuts.md)
- [Related: Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md)
- [Related: Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md)
- [Related: Automate with Routines](https://bearly.ai/docs/manual/capabilities/routines.md)
- [Related: Recipes for everyday life](https://bearly.ai/docs/manual/combine/everyday-recipes.md)
