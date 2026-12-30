---
title: "Work with answers"
description: "How to copy, edit, delete, rerun, and compare versions of messages in Bearly, read answers aloud or open them in Canvas, follow what Bearly is doing and read an answer's steps and citations, what answers can display, what to do when an answer fails, and how to move around long chats with the timeline and chapters."
canonical: "https://bearly.ai/docs/manual/chat/answers/"
markdown: "https://bearly.ai/docs/manual/chat/answers.md"
---

# Work with answers

HTML: [https://bearly.ai/docs/manual/chat/answers/](https://bearly.ai/docs/manual/chat/answers/)

> How to copy, edit, delete, rerun, and compare versions of messages in Bearly, read answers aloud or open them in Canvas, follow what Bearly is doing and read an answer's steps and citations, what answers can display, what to do when an answer fails, and how to move around long chats with the timeline and chapters.

## Make the answer better

1. **Send a request** — Ask for a draft, such as `Write a two-line welcome for new customers.`, and select **Send**.
2. **Copy the answer** — When the answer finishes, select **Copy** under it. On a computer, a message's controls appear when you move the pointer over it.
3. **Edit your request** — Select **Edit Query**, the pencil under your message. Your request moves back into the message box.
4. **Send the new version** — Change the wording, for example add `Keep it formal.`, and select **Send**.
5. **Compare versions** — Select **‹** (**Previous version of query**) under your message to see the first answer again.





These instructions cover Bearly on the web and desktop, including the web app in a phone browser.

Every message in a chat has its own controls: copy it, edit what you asked, rerun it on another model, step through versions, or hear it read aloud. This page covers those controls, how answers are displayed, and how to find your way around a long conversation.

## Message controls

Controls sit under each message. On a computer they appear when you hover over the message. On phones, tablets, and windows 768 pixels wide or narrower, they're always visible. Chats you can only read, such as project chats shared with you as a reader, show no message controls. While an answer is still running, its message controls stay hidden.

| Control | Under your message | Under Bearly's answer | What it does |
|---|---|---|---|
| **Copy** | Yes | Yes | Copies the message with its formatting, so bold text, lists, and links survive a paste into a document or email. |
| **Not helpful** (thumbs-down) | No | On completed answers | Tells Bearly the answer didn't help. |
| **Edit Query** (pencil) | Yes | No | Loads your message and its attachments back into the composer to change and resend. |
| **Delete Query** | Yes | Yes | Removes that turn after you confirm. |
| **Rerun with same model** (circular arrow) | Yes | No | Asks the same model again, as a new version. |
| **Rerun** menu | Yes | Yes | Answers the same message with a model you pick, as a new version. |
| Version arrows | When versions exist | When versions exist | Step between versions of a turn: "‹ 2 / 3 ›". |
| **Query info** | Yes | Yes | Shows when the turn **Started**, when it **Completed**, and its **Duration**. |
| **Read aloud** | No | On answers made only of text | Plays the answer as speech. |
| **Edit in Canvas** | No | When Canvas is available | Opens the answer in the Canvas editor. |

### Mark an answer as not helpful

Under a completed answer, select **Not helpful** (the thumbs-down next to **Copy**). The thumb fills in as soon as you rate the answer. To withdraw your rating, select the filled thumb again (**Remove rating**). Reloading the page resets the icon and leaves the rating in place.

Bearly records ratings and withdrawals with your account, the model and thinking level, the number of steps, and the number of earlier turns. Neither action sends your chat text, chat ID, or file names with the rating.

You can rate answers in the desktop app and on the web, including in a phone browser. The button doesn't appear in the iOS or Android app, in read-only or Incognito chats, or when private usage is on. Only finished answers qualify. You won't see the button on failed, stopped, or imported answers, or in voice calls, Routines, or practice chats.

For general feedback about Bearly, use **Give feedback** in the account menu at the bottom of the sidebar.

## Edit a message

Change what you asked and get a new answer, without losing the old one.

**Use it when:** you left out a detail, want to try a different angle, or attached the wrong file.
**You need:** A chat you can edit.



1. Select **Edit Query** (the pencil) under your message — the message and its attachments load into the composer, and the strip at its foot shows **Editing message**.
2. Change the text or attachments.
3. Send — Bearly answers the edited message as a new version of that turn. If an answer is still running, it stops first. Edits never wait in the queue.
4. To back out, select **Cancel** in the **Editing message** strip, or press <kbd>Esc</kbd>.



**What you get:** A new version of the turn. The earlier version is still there behind the version arrows.

## Delete a message

**Delete Query** removes one turn. Bearly asks "Delete this query?" with "This action cannot be undone." Select **Delete Message** to confirm. Later messages stay in the chat and attach to the message before the deleted one. The deleted turn no longer turns up in **Search chats** or in memories other chats recall.

In most chats, **Delete Query** isn't offered while that answer, or one after it, is still running, or on an answer that took a message you added while it ran.

**Limits:** Deleting can't be undone. To remove a whole chat, see [Organize, find, share, and export chats](https://bearly.ai/docs/manual/chat/organize.md#delete-chats).

## Rerun and switch versions

Each rerun and each edit adds a version to the same turn instead of a new message, so the conversation stays readable while you try alternatives.

**Use it when:** an answer missed the mark, you want to compare models on the same question, or you want a fresh attempt.
**You need:** A chat where the model isn't locked by your organization or project. A locked model hides the **Rerun** menu.



1. Select **Rerun with same model** under your message for another attempt from the same model, or open the **Rerun** menu, which shows the model's short name, and pick a different model — featured models are listed first.
2. Read the new version — it replaces the old one on screen, and the version arrows appear.
3. Select **Previous version of query** or **Next version of query** (the arrows around "2 / 3") to compare — the version you leave selected is saved with the chat.



**What you get:** Several answers to one turn, kept in place. Rerunning with another model doesn't change the chat's model.
**Limits:** If a rerun can't start, Bearly shows **Rerun didn't start** ("Try it again."). Models that need a higher plan open the upgrade message instead of rerunning; see [Choose and compare models](https://bearly.ai/docs/manual/chat/models.md#models-that-need-a-higher-plan).
**Combines with:** [Council of Experts](https://bearly.ai/docs/manual/chat/models.md#ask-several-models-at-once-with-council-of-experts) when you want one combined answer from several models.

## Read aloud and Edit in Canvas

**Read aloud** plays an answer as speech. It appears only on answers made entirely of text; an answer that used tools or reasoning, or that includes images or files, doesn't get it. Your organization must allow text-to-speech. Voice options and spoken conversations are on [Voice](https://bearly.ai/docs/manual/chat/voice.md).

**Edit in Canvas** opens an answer in the Canvas editor, where you can reshape it into a document. See [Pages and Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md).

## Thinking steps

While an answer runs, one line under it says what Bearly is doing right now: "Thinking" while the model reasons, what a tool is doing (each tool describes itself, such as "Checking current prices…"), or "Waiting for your approval" when a tool needs your OK. Once a step has run for 10 seconds, a timer shows how long it's taken. The line hides while the answer's text streams in, and comes back if Bearly starts another step.

When the answer ends, the line becomes a summary of the work, such as "Worked 28s · 4 steps". It reads "Done" instead of a time when Bearly can't tell how long it worked. In most chats, the summary also counts the sources Bearly read, such as "Worked 14s · 3 steps · 3 sources", with icons for up to five of the sites (then "+N"). An answer with no steps shows no line.

In most chats, an answer you started also shows live on your other devices where the chat is open, with its line and **Stop**, so you can follow it or stop it from any of them. See [Stop an answer or a single step](https://bearly.ai/docs/manual/chat/compose.md#stop-an-answer-or-a-single-step).

On personal accounts (outside teams, incognito chats, and private usage), once a multi-step answer has completed at least two steps and settled at least $0.01, a quiet inline chip above the composer shows `Working · step N · $X.XX so far`, updated from Bearly's settled usage ledger between steps. It clears as soon as the answer finishes or stops.

Select the line ("See steps"), while it runs or after, to open the answer's **Steps** tab in the side panel. It lists every step in order, live while the answer runs:

- **Thinking**: the model's reasoning. Select it and open **Summary** to read it. If a model writes its reasoning into the answer between thinking tags, Bearly moves that here too.
- Each tool call, with its **Input**, its **Result** (or "Runs once you approve it." while it waits), and how long it took. A call that didn't work shows what it returned under **Result**, and a call you denied reads "You declined this." The time leaves out any wait for your approval. A running call has a square **Stop** button, so you can stop one tool without stopping the answer; see [Stop an answer or a single step](https://bearly.ai/docs/manual/chat/compose.md#stop-an-answer-or-a-single-step).
- With [**Execution Mode**](https://bearly.ai/docs/manual/chat/settings.md#execution-mode) set to **Code Mode**, a step that made many calls at once: one row with the step's description and how many calls it made, such as "12 tool calls" ("3 tool calls so far" while it runs). Open it to see each call, each with its **Input** and **Result**; a call that read a chat is listed by that chat's name. **Show details** shows the code Bearly wrote. A row such as "Checked the maps tools" means Bearly looked up tools it doesn't use often.
- Your messages, where Bearly read them: the one that started the answer and any you sent into it while it ran. Select one to jump to it in the chat.

How much a model thinks depends on the model and on **Reasoning Effort**; see [Tune a chat](https://bearly.ai/docs/manual/chat/settings.md#reasoning-effort).

## How answers are displayed

Answers render as formatted text:

- Headings, bulleted and numbered lists, tables, block quotes, and links. Line breaks are kept as written.
- Code blocks with syntax highlighting and the language name. Hover a block and select **Copy** to copy just the code.
- Math as typeset formulas. Dollar amounts such as $30 stay plain text.
- Web and email links, which are clickable. Web links open in your browser.

For a chart or diagram, ask for one: `/chart` makes charts, and `/visualize` turns an idea, process, or dataset into a focused visual, such as an interactive Page, a chart, or a diagram. See [Data and code](https://bearly.ai/docs/manual/capabilities/data-and-code.md) and [Pages and Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md).

### Images from websites

Bearly loads a remote image inside a reply automatically only when its exact address appeared in your messages, a search result, or a page Bearly read. Any other remote image is held and shows "Image from _hostname_ not shown: this address isn't in your messages or anything Bearly read." (or "Image not shown: …" when the address has no valid hostname). Select **Show** to load it.

## Citations

When an answer draws on sources, it cites them so you can check the claim:

- Web search answers carry numbered links to the pages they used.
- Scholar answers mark claims with small superscript citations. Hover one for the paper; select it to open the paper.
- **Read Doc** and **Search Docs** citations open the source file at the cited page. For a page range, the file opens at the start of that range.
- Deep Research reports include numbered citations and a **Sources** list.

In most chats, an answer can also cite a source Bearly found earlier in the chat. Citations are numbered per answer, in the order the answer uses them.

Details for each are on [Research](https://bearly.ai/docs/manual/capabilities/research.md) and [Documents](https://bearly.ai/docs/manual/capabilities/documents.md).

## When an answer fails

If the connection to the AI breaks partway through an answer while you're online, Bearly tries again on its own. Text you've already seen can change, because the new attempt replaces it. If the retries don't work, the answer shows an error. If part of the latest answer is still visible, select **Retry** below it to ask the question again. If you added a follow-up with **Send now**, select **Continue** to pick up without repeating it.

If Bearly closes or reloads mid-answer, reopen the chat in the same browser or desktop app. Any text Bearly saved appears above the notice "This answer stopped when Bearly closed or reloaded." On the latest answer, select **Continue** to pick up where it stopped or **Retry** to ask the question again. You also get these choices when an answer reaches its step limit.

If nothing new arrives for 2 minutes, "Still waiting for a reply" appears above the message box. Keep waiting, or select **Stop**, then **Retry** on the stopped answer (or **Continue**, if the stopped reply included a **Send now** follow-up you added while it ran — **Continue** keeps that follow-up and completed tool results).

A failed answer explains what happened when it can, such as "The connection dropped before the reply finished. Try again.", "The model service couldn’t finish this reply. Wait a moment, then try again.", "Bearly couldn’t finish this reply. Try again.", "The model’s response couldn’t be used. Try again.", or, if your organization's policy blocks the chat's model, "Your team’s policy blocks this model. Choose _models_." (naming up to four allowed models on your plan, or "Choose an available model from the model picker."). When a model declines a request on its own, the card reads "_Model_ declined this request." with **Run again** and **Edit message**, and that refusal isn't sent back to the model on later turns. When a provider's content filter stops a reply, the card reads "A content filter stopped this reply." with **Edit message** first and **Run again** second. When Bearly couldn't save your message, **Message not sent** says "Bearly couldn’t save your message. Copy it from the message box, reopen the chat, and try sending it again." When there's no specific message, the answer shows "An error occurred. Please wait and try again." **Get help** next to it opens a support dialog. When Bearly itself failed and you can send the chat, the latest answer shows **Send to support** instead, which sends support a copy of the chat; see [Send a chat to support](https://bearly.ai/docs/manual/privacy-and-security.md#send-a-chat-to-support). A message that can't be displayed shows "Unable to load message."

In most chats, if the chat itself can't open, the bar at the bottom of the message box says "Couldn't open this chat." or "Waiting for this chat to sync.", with **Retry**; a chat that's waiting to sync opens on its own once it catches up. "This chat has changes from a newer version of Bearly. Update Bearly to keep using it." means this copy of the app is out of date.



1. Read the message — plan and usage-limit messages come with a button to upgrade or to open billing.
2. Select **Rerun with same model** under your message, or pick another model from the **Rerun** menu — either one tries the turn again as a new version.
3. If it keeps failing, select **Send to support** or **Get help**.



**Limits:** If messages are waiting in **Up next**, a failed answer pauses the queue until a later answer succeeds or you select **Send now**. See [Send while Bearly is working](https://bearly.ai/docs/manual/chat/compose.md#send-while-bearly-is-working).

## Move around a long chat

Long conversations get a map and shortcuts so you can get back to any point quickly.

**Use it when:** returning to an earlier prompt in a long working session, or reviewing what a chat covered.
**You need:** For the timeline, a window at least 1,280 pixels wide and a chat with five or more prompts. Not shown on phones.

- **Timeline:** A slim rail of tick marks along the right edge marks every prompt. Hover a tick for "Prompt 3 of 12" (for example), a preview of the prompt, and the shortcut hint. Select a tick to jump there.
- **Chapters:** About every five turns, Bearly labels the recent stretch of the conversation in the background. Labeled ticks are highlighted; hover one to see **Chapter** and its title. Chats you can only read don't get chapters.
- **Jump between prompts:** <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>↑</kbd> and <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>↓</kbd> move to the previous and next prompt (<kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>↑</kbd> and <kbd>↓</kbd> on Windows and Linux).
- **Scroll to bottom:** When you've scrolled up, a button appears to take you back to the latest message.

### Search earlier messages

In most chats, Bearly can search the messages before your latest one. In a very long chat, the AI no longer reads every early message in full, so ask for the search directly and name a word to look for:

```text
Search earlier messages in this chat for "delivery". What day did I give you?
```

The answer's [**Steps**](#thinking-steps) show the search and what it found. If Bearly says you never mentioned something you remember writing, ask it to search. Deleted messages aren't included.

**Combines with:** [Download as Markdown](https://bearly.ai/docs/manual/chat/organize.md#download-a-chat-as-markdown) to keep a full record of a long chat.

## Combinations to try

**Best of three, then publish.** Rerun a draft announcement on two other models, pick the version you like with the version arrows, then select **Edit in Canvas** to polish it, and type `/share` to turn the chat into a Page you review before publishing. See [Pages and Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md).

**Check a citation at the source.** After a web search answer, have Bearly read one of the cited pages in full and test the claim against it. `/read-site` reads a single page you name; it needs the chat's **Web** setting on **Auto**.

```text
@read-site https://www.example.com/annual-report and tell me whether it supports the revenue figure in your second paragraph. Quote the sentence.
```

**Fix the question, keep the history.** Instead of adding "I meant…" in a new message, select **Edit Query** on the original, correct it, and send. The chat stays short, and the earlier answer is still one arrow away.

## Related

- [Write, attach, and send](https://bearly.ai/docs/manual/chat/compose.md)
- [Choose and compare models](https://bearly.ai/docs/manual/chat/models.md)
- [Keyboard shortcuts](https://bearly.ai/docs/manual/chat/shortcuts.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Choose and compare models](https://bearly.ai/docs/manual/chat/models.md)
- [Next: Organize, find, share, and export chats](https://bearly.ai/docs/manual/chat/organize.md)
- [Related: Talk to Bearly: dictation, voice calls, and the live interpreter](https://bearly.ai/docs/manual/chat/voice.md)
- [Related: Make Pages and edit in Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md)
- [Related: Write, attach, and send](https://bearly.ai/docs/manual/chat/compose.md)
- [Related: Tune a chat: settings, style, reasoning, and memory](https://bearly.ai/docs/manual/chat/settings.md)
