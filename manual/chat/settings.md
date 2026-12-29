---
title: "Tune a chat: settings, style, reasoning, and memory"
description: "Every Bearly chat setting explained, including This chat versus New chats, which setting wins when projects and organizations set their own, Response Style, Reasoning Effort, Execution Mode (Classic or Code Mode), Temperature, Instructions, Language, Web Search, how long conversations are kept, Memories, Personalization, and how Bearly tells the AI today's date."
canonical: "https://bearly.ai/docs/manual/chat/settings/"
markdown: "https://bearly.ai/docs/manual/chat/settings.md"
---

# Tune a chat: settings, style, reasoning, and memory

HTML: [https://bearly.ai/docs/manual/chat/settings/](https://bearly.ai/docs/manual/chat/settings/)

> Every Bearly chat setting explained, including This chat versus New chats, which setting wins when projects and organizations set their own, Response Style, Reasoning Effort, Execution Mode (Classic or Code Mode), Temperature, Instructions, Language, Web Search, how long conversations are kept, Memories, Personalization, and how Bearly tells the AI today's date.

Each chat has its own model, reply language, style, reasoning level, instructions, and memory settings. You can change them for the chat in front of you, set defaults for new and existing chats that use them, and tell Bearly about yourself once so every chat can use it. This page covers every chat setting and how they combine with project and organization settings.

## Open chat settings

You can reach chat settings three ways:

- Press <kbd>⌘</kbd> <kbd>,</kbd> (<kbd>Ctrl</kbd> <kbd>,</kbd> on Windows and Linux).
- Open the account menu at the bottom of the sidebar and choose **Settings**.
- Open the sliders button in the composer and choose **Chat Settings**.

The **Settings** window opens over the page you're on and lists chat settings under **Chats**: **This chat**, **New chats**, **Permissions**, **Personalization**, **Voice**, **Dictation**, and **Skills**. **Chat Settings** opens it on **This chat**. Voice and dictation are on [Voice](https://bearly.ai/docs/manual/chat/voice.md), and **Permissions** on [Permissions](https://bearly.ai/docs/manual/capabilities/permissions.md). The window's header shows **Saving...**, **Saved**, or **Not saved** as changes save. On a phone, the window fills the screen and shows the list of panes or one pane at a time; select **Settings** at the top to go back to the list.

The sliders button in the composer holds quick per-chat switches: **Web**, **Style**, **Scholar**, **Reasoning**, **Execution Mode**, and **Memories**. Some older chats also show **History** there (see [Long conversations and History](https://bearly.ai/docs/manual/chat/settings.md#long-conversations-and-history)). **History**, **Scholar**, and **Execution Mode** live only in the sliders menu, not in the **Settings** window.

## This chat and New chats

**This chat** ("Applies to this chat only") changes only the open chat: "Settings for this conversation only. Changes here don't affect other chats." **New chats** ("Applies to new and existing chats that use the defaults") sets the starting point for new chats and also affects existing chats that still use those defaults: "Changing a setting here also affects existing chats that use that default. Project chats use Project Settings instead." Both have the same controls, grouped under **Model**, **Responses**, and **Context**:

| Group | Control | Options | New chats starts at |
|---|---|---|---|
| **Model** | **Model** | The models in the model picker. **New chats** adds **Recommended**, which follows Bearly's default for your plan. | Recommended |
| **Model** | **Reasoning Effort** | **Default**, **None**, **Low**, **Medium**, **High**, **Extra High** | Default |
| **Responses** | **Language** | **Default**, Arabic, Bengali, English, English (UK & AU), French, German, Hindi, Indonesian, Italian, Japanese, Korean, Mandarin Chinese, Persian, Portuguese, Russian, Spanish, Swahili, Thai, Turkish, Urdu, Vietnamese | Default |
| **Responses** | **Response Style** | **Normal**, **Classic**, **No Style**, **Learning**, **Concise**, **Explanatory**, **Formal** | Normal |
| **Responses** | **Temperature** | Presets **Factual**, **Default**, **Creative**, and a slider from **Focused** to **Creative** | 1.00 (Default) |
| **Context** | **Memories** | **Off**, **Auto** | Auto |
| **Context** | **Web Search** | **Off**, **Auto** | Auto |
| **Context** | **Instructions** | Free text | Empty |

**This chat** also has **Reset all to defaults**. It appears once this chat has its own value for any control, and puts the chat's model, language, instructions, temperature, and reasoning back to those defaults; in most chats it also resets **Response Style**, **Memories**, and **Web Search**. Organization and project settings still apply afterward. In most chats, if you can only read the chat, the pane reads "You can see this chat's settings but can't change them."

**New chats** defaults are saved to your account, so they apply on every device.

**Use it when:** one chat needs something different (**This chat**), or you keep making the same change in every new chat (**New chats**).
**Limits:** **New chats** doesn't apply inside projects. In a project chat the pane says "Default settings are not available in project chats. Use Project Settings to configure." A control your organization or project locks is hidden or can't be changed.
**Combines with:** [Projects](https://bearly.ai/docs/manual/projects.md) for settings shared by every chat in a project; [Choose and compare models](https://bearly.ai/docs/manual/chat/models.md) for picking models.

## Which setting wins

A chat's settings are built up in layers. Each later layer overrides the ones before it:

1. Bearly's own defaults.
2. Your **New chats** defaults. Skipped in project chats.
3. Your organization's chat defaults. Skipped in project chats.
4. Chat settings your organization applies to every chat, including project chats.
5. The project's shared settings.
6. Your personal settings for that project.
7. **This chat**.

An organization or project can also lock a setting. A locked setting can't be changed in **This chat**, and its control disappears from the chat or stays fixed. In most chats, a locked item in the sliders menu (**Web**, **Style**, **Scholar**, **Reasoning**, **Execution Mode**, **Memories**) shows a lock and can't be changed; hover the lock to see "Set by your team's policy" or "Set by this project". Settings that can be locked: model, instructions, language, temperature, reasoning effort, response style, memories, web search, always searching project documents, and personalization.

One exception: if your organization or project sets a reasoning level, it applies even when it isn't locked.

Projects add two settings of their own: **Always search documents**, which makes every message in the project search the project's files first, and **Disable personalization**. See [Projects](https://bearly.ai/docs/manual/projects.md) and [Organizations](https://bearly.ai/docs/manual/organizations.md).

## Response Style

**Response Style** shapes how answers read: length, structure, and tone. Change it per chat from the sliders button (**Style**) or in **This chat**, and set your usual style in **New chats**.

| Style | What answers are like |
|---|---|
| **Normal** | Conversational and focused, like a knowledgeable colleague. Prose over bullet lists unless the content is a list, such as steps or options, and few headings. |
| **Classic** | Thorough on complex or open-ended questions and when you ask for length; concise on simple ones. |
| **No Style** | Bearly adds no style guidance at all; you get the model's own habits. |
| **Learning** | A patient teacher. A short direct answer first, then a step-by-step build-up from the basics, with analogies and examples, jargon defined, common misconceptions flagged, and a takeaway at the end of complex topics. |
| **Concise** | The answer first, in short bullets, without introductions or sign-offs. Code questions get the code with at most a one-line explanation. Yes-or-no questions start with yes or no. |
| **Explanatory** | In depth, from several angles: what, why, how, and when. Context, trade-offs, structured sections, examples, edge cases, and why one approach beats the alternatives. |
| **Formal** | Professional, precise, and neutral, in prose paragraphs, with no slang. Conclusions first, then the reasoning, with trade-offs and limitations stated rather than opinions. |

Every style except **Classic** and **No Style** also follows a few house rules: no filler openers, no repeating your question back, no needless sign-off or recap, matching how formally you write, using bold sparingly, and not hedging when the answer is clear.

On a phone-sized screen, 480 pixels wide or less, Bearly also asks the AI to keep answers brief and to prefer lists over tables. This applies with every style except **No Style**.

**Limits:** A chat's style is shared by everyone in it and follows the chat to your other devices. An organization or project can set or lock it.

## Reasoning Effort

**Reasoning Effort** sets how much the model thinks before it answers. Higher levels ask for more reasoning; how much that changes the answer depends on the model.

| Option | What it does |
|---|---|
| **Default** | Low on Bearly Pro, GPT 6 Luna and Gemini 4 Carbon; otherwise the model's own default |
| **None**, **Low**, **Medium**, **High**, **Extra High** | Asks the model for that level of reasoning |

While the model reasons, the line under the answer reads "Thinking", and the reasoning itself is in the answer's **Steps**; see [Work with answers](https://bearly.ai/docs/manual/chat/answers.md#thinking-steps).

**Use it when:** a multi-step problem, math, or code needs more care (raise it), or you want faster replies to simple questions (lower it).
**Limits:** A chat's reasoning choice is shared by everyone in it (the latest change wins), along with the model, language, temperature, and response style. A reasoning level set by your organization or project overrides the chat's.

## Execution Mode

**Execution Mode**, in the sliders menu, sets how Bearly works through tools in this chat:

| Option | What it does |
|---|---|
| **Classic** | "Bearly calls tools one at a time." The model asks for each call, sometimes several together, and reads every result before it decides the next step. |
| **Code Mode** (default) | "Bearly writes code that runs many tool calls at once." The code makes the calls, then counts, matches, or adds up their results, and only what it works out goes back to the model. |

Code Mode makes a difference when a task needs many tool calls, such as reading 20 chats, pages, or files and then totaling, comparing, or listing what they say. Bearly finishes those tasks in far fewer model steps, so they take less time and use less of your plan. For a question that needs one or two tool calls, the two modes work about the same. How often Bearly writes code for a task also depends on the chat's model.

New web chats start in **Code Mode** by default. Existing chats keep their current mode.



1. Open the sliders button in the composer and choose **Execution Mode**.
2. Select **Classic** or **Code Mode**. — The choice is saved for this chat and applies from your next message. Other chats keep their own setting.



**Use it when:** a request has Bearly reading or checking many things before it answers, such as every chat in a project, a list of web pages, or a folder of files, and then working with all of the results together.
**You need:** Any plan. The web app (including phone browsers), the desktop app, or the iOS app. In an organization, the policy must allow **Code Mode**.

**What you get:** Your answer and any files it makes, usually sooner. In the answer's [**Steps**](https://bearly.ai/docs/manual/chat/answers.md#thinking-steps), a step that made many calls shows as one row with its description and a count, such as "12 tool calls". Open it to see each call in order, each with what it was asked and what came back. A call that read a chat is listed by that chat's name. **Show details** at the end shows the code Bearly wrote. When Bearly looks up a set of tools it doesn't use often, the row reads like "Checked the maps tools".

Approvals work the same way in both modes. When a step needs actions that ask first, one card lists every kind of action the step will take, under "Bearly will:", and you answer for the whole step: **Deny**, **Once** (this step), **This chat**, or **Always**. **Show details** on the card shows the code. With **Deny**, the step goes on without those actions. Actions that always ask, such as deleting or reading your other chats, still get their own card. See [Approvals, permissions, and Full access](https://bearly.ai/docs/manual/capabilities/permissions.md).

**Limits:**
- The code can use only Bearly's tools: it reaches the web, your files, and your apps only through the same tools, approvals, and per-reply limits as Classic.
- Each Code Mode script has a 5-minute wall-time limit. The timer pauses while Bearly waits for your approval or runs a nested job such as Council of Experts or Computer Use.
- Results Bearly keeps between steps last until the answer ends. The next message starts fresh, apart from what's in the chat.
- On a device that can't run this kind of code, such as an iPhone or iPad in Lockdown Mode, Code Mode still works, but Bearly looks up and calls tools one at a time.
- If your organization turns **Code Mode** off, **Execution Mode** shows **Classic** with a lock and can't be changed. You can't change it in a chat you can only read.
- **Execution Mode** appears in most chats. A chat that doesn't show it uses Classic.
- Where new chats start in Code Mode, chats you created before that keep **Classic** until you change them, and a device that can't run this kind of code starts new chats in **Classic**.
- In a shared chat, each person's **Execution Mode**—along with Memories, Web Search, Scholar, Work locally, and connectors (and their read-only limits)—applies only to that person.

**Combines with:** [Ask Bearly to manage your chats](https://bearly.ai/docs/manual/chat/organize.md#ask-bearly-to-manage-your-chats) to read many chats in one step; [Projects](https://bearly.ai/docs/manual/projects.md) to work across a project's chats and files.

## Temperature

**Temperature** sets how varied the wording and ideas in an answer are. The presets are **Factual** (0.5), **Default** (1), and **Creative** (1.5). The slider runs from 0 to 2 in steps of 0.05, labeled **Focused** at the low end and **Creative** at the high end. Above 1.5, Bearly warns: "High temperatures may produce incoherent output."

**Use it when:** you want steadier, more literal answers for facts and data (lower), or more varied ideas for brainstorming and creative writing (higher).

## Instructions

**Instructions** is free text Bearly includes with every message in the chat: who the answers are for, what format you want, terms to use or avoid. In **This chat** the box reads "Custom instructions for this chat..."; in **New chats**, "Default instructions for new chats...". It saves when you click away.

```text
I'm preparing a board update. Use plain language, round numbers to one decimal place, and end every answer with the one decision I need to make.
```

**Limits:** In a shared chat, instructions set by someone else (or saved before Bearly recorded who wrote them) still reach everyone as outside instructions that shape answers and never authorize sending data or acting on your behalf. Project instructions are added to every chat in that project too. An organization or project can lock instructions.

## Language

**Language** asks the AI to answer only in the language you pick, whatever language you write in. **Default** adds no language instruction. The setting covers the AI's replies; Bearly has no setting for the language of its own menus and buttons.

## Web Search

**Web Search** (**Web** in the sliders menu) decides whether the AI can search the web in this chat. **Auto** lets it search when a question needs current information, and answers cite their sources. **Off** keeps web search out of the chat; reading a page you link needs **Auto** too. `/deep-research` works either way, on plans that include it.

**Scholar**, in the sliders menu only, works the same way for research papers: **Auto** or **Off**. Typing `/scholar` uses it for one message even when it's off. See [Research](https://bearly.ai/docs/manual/capabilities/research.md).

## Long conversations and History

Every new chat handles a long conversation the same way, and so does an older chat once you open it. The AI reads the whole conversation until it passes the history limit. Then Bearly shortens older tool results first, then the longest earlier messages, only as much as needed; the oldest messages drop out only when that isn't enough. Your newest message is read whole unless it's over the limit on its own. There's no setting for this, so these chats have no **History** item in the sliders menu.

Some older chats that Bearly hasn't upgraded yet, mostly end-to-end encrypted ones, still show **History** in the sliders menu. There it decides how the AI reads a long conversation. It's set per chat and follows the chat to your other devices.

| Mode | What the AI reads | Best for |
|---|---|---|
| **Chat (Dynamic)** (default) | The same as every other chat: the whole conversation until it passes the history limit, then older tool results and the longest earlier messages are shortened, and the oldest messages drop out only when that isn't enough. | Ordinary conversations |
| **Agentic (Compaction)** | When the conversation gets long, Bearly writes a summary of the older part in the background and keeps the most recent part word for word. The chat shows **Conversation compacted so you can keep going**. If a summary fails, the full history is kept. | Long working sessions with many tool steps, such as research, data work, or coding |

In every chat, a single very long message or tool result is shortened when the AI rereads it.

**Use it when:** a long, tool-heavy chat starts losing track of what happened early on. Ask Bearly to [search earlier messages](https://bearly.ai/docs/manual/chat/answers.md#search-earlier-messages), restate the facts that matter, or start a new chat with a short summary of this one. In a chat that shows **History**, you can also switch it to **Agentic (Compaction)** so the early work survives as a summary rather than being trimmed away.

## Memories

**Memories** lets the AI search your past chats while it answers. After each turn, Bearly indexes that part of the chat. When Memories is on, the AI can look things up when you refer to earlier work or when it's missing context, and it gets short excerpts from each matching chat.

**Use it when:** "like we discussed last week", picking up a project after a break, or asking what you decided before.
**You need:** Your organization must allow **Memory Recall**. It's on unless an admin turned it off.

| Where | Options |
|---|---|
| Sliders button → **Memories**, outside a project | **Off**, **All Chats** (default) |
| Sliders button → **Memories**, in a project chat | **Off**, **Project Only** (default), **All Chats** |
| **This chat** and **New chats** → **Memories** | **Off**, **Auto** |

**All Chats** searches every chat you have. **Project Only** searches only that project's chats. To make the AI search past chats for one message, type `/recall`:

```text
/recall What did I decide about the venue for the offsite, and why?
```

**Limits:** Memories isn't available in end-to-end encrypted chats, and those chats never show up in results. Deleting a chat deletes its memory. An organization or project can set or lock the Memories setting.
**Combines with:** [Ask Bearly to manage your chats](https://bearly.ai/docs/manual/chat/organize.md#ask-bearly-to-manage-your-chats) to read the full chat a memory came from; [Search chats and files](https://bearly.ai/docs/manual/chat/organize.md#search-chats-and-files) when you'd rather search yourself.

## Personalization

**Personalization** tells the AI about you once, for every chat: "Tell the AI about yourself so it can tailor responses to your needs."



1. Open **Settings** → **Personalization**.
2. Turn on **Use in chats** ("Include your profile context in your chats.") — the fields below unlock. It's off until you turn it on.
3. Fill in **Name** ("How should the AI address you?"), **Occupation** ("What do you do?"), and **About you** ("What should the AI know about you?") — only what you enter here is added to your chats.



**What you get:** With the switch on, Bearly adds what you wrote in these fields to every chat and asks the AI to address you the way you asked. The pane notes: "This is shared with AI models in your conversations." Your Personalization settings are saved to your account and apply on every device.

With the switch off, nothing from your profile is added to your chats.

**Limits:** A project with **Disable personalization** on, or an organization setting, sends nothing from your profile, including your name.

## Date awareness

Bearly tells the AI today's date, so "tomorrow", "next Friday", and "last week" work out correctly. There's no setting for it. On the first message of a chat, and again whenever the date has changed or at least 12 hours have passed since the last message, Bearly gives the AI your local date, your time zone, and how long it's been since the previous message (for example, "about 3 days"). None of this is saved in the chat.

When a question needs the exact time, such as "how long until 5 pm?", the AI checks your device's current time and time zone instead of guessing.

## Combinations to try

**Your profile everywhere, with one-off exceptions.** In **Personalization**, turn on **Use in chats**, then set **New chats** → **Response Style** to **Concise** and **Language** to the language you work in. Every new chat starts that way. For a single chat that needs a different voice, add **Instructions** in **This chat**; they apply to that chat only.

**Long agentic session.** Before starting a long chain of tool work, raise **Reasoning** to **High**, and set **Execution Mode** to **Code Mode** if the work reads or checks many things. Then queue the follow-up steps in **Up next** so they run in order. See [Send while Bearly is working](https://bearly.ai/docs/manual/chat/compose.md#send-while-bearly-is-working).

**Project memory only.** In a project, leave **Memories** on **Project Only** so recall stays inside the project's chats, and turn on **Always search documents** on the project's **Settings** tab so every answer checks the project's files first. See [Projects](https://bearly.ai/docs/manual/projects.md).

## Related

- [Settings reference](https://bearly.ai/docs/manual/settings-reference.md)
- [Choose and compare models](https://bearly.ai/docs/manual/chat/models.md)
- [Privacy and security](https://bearly.ai/docs/manual/privacy-and-security.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Organize, find, share, and export chats](https://bearly.ai/docs/manual/chat/organize.md)
- [Next: Talk to Bearly: dictation, voice calls, and the live interpreter](https://bearly.ai/docs/manual/chat/voice.md)
- [Related: Approvals, permissions, and Full access](https://bearly.ai/docs/manual/capabilities/permissions.md)
- [Related: Projects: shared context, files, and settings](https://bearly.ai/docs/manual/projects.md)
- [Related: Choose and compare models](https://bearly.ai/docs/manual/chat/models.md)
- [Related: Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md)
