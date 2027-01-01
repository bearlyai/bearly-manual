---
title: "Record and use meetings"
description: "How to record calls, in-person meetings, and voice notes in Bearly's Meetings page, take notes while you record, get an automatic summary and speaker names, ask about a meeting, copy or download it, hand it to a chat or project, and hide chat names on a call with meeting mode."
canonical: "https://bearly.ai/docs/manual/capabilities/meetings/"
markdown: "https://bearly.ai/docs/manual/capabilities/meetings.md"
---

# Record and use meetings

HTML: [https://bearly.ai/docs/manual/capabilities/meetings/](https://bearly.ai/docs/manual/capabilities/meetings/)

> How to record calls, in-person meetings, and voice notes in Bearly's Meetings page, take notes while you record, get an automatic summary and speaker names, ask about a meeting, copy or download it, hand it to a chat or project, and hide chat names on a call with meeting mode.

**Meetings** records a call, a meeting in the room, or a voice note and transcribes it while people speak. You can type your own notes as it runs. When you stop, the audio and transcript are saved to your account, Bearly writes a summary that follows your notes, and you can rename speakers, ask about the meeting, or hand it to a chat or project.

**You need:** any plan; live transcription uses your plan allowance. Admin control: **Meetings** (under **Collaboration**). Asking about a meeting and adding it to a chat or project also need **File uploads**.

## Start a recording

Select **Meetings** in the sidebar. The page is titled **Meetings and recordings**, with the recorder under **New recording** and your past recordings under **Recordings**.

- **On the web, phone browsers, and the iOS app**, there's one button, **Start recording**, and it records your microphone. The line under it reads "Records your microphone. To record Zoom, Meet or Teams calls, get the desktop app." The **get the desktop app** link opens **Settings** → **Get desktop app**.
- **In the desktop app**, a menu next to **Start recording** picks what to record. Your choice shows on the menu button:

| Choice | What it records | Where it works |
| --- | --- | --- |
| **Call + microphone** (the default) | The call's audio from your computer and your microphone together, for calls in any app ("Zoom, Meet, Teams and other calls, with your voice") | Windows, and macOS 13 or later. On Linux and older macOS versions, Bearly says "Computer audio is not supported on this device. Bearly will record your microphone only." and records the microphone |
| **Microphone only** | What this computer's microphone hears ("In person, or a voice note") | Every desktop |

On a Mac, recording computer audio uses the system's Screen Recording permission. If that access is off, Bearly records your microphone only and shows **Open Screen Recording settings**.

## Record

**Use it when:** taking notes in a client call, capturing a lecture, recording an interview, or dictating a long voice note you want turned into text later.



1. Select **Start recording**. The first time, your browser or phone asks to use the microphone; choose **Allow**. Before it has asked, the recorder says "Your browser will ask to use your microphone. Choose Allow." ("Your phone will ask…" in the iOS app).
2. Type in **Your notes** if you like. The notepad opens with the cursor in it ("Jot down anything. Bearly adds the rest when you stop."), and the **Live transcript** below it fills in as people talk, with speaker labels.
3. Pause if you need to. **Pause** stops both the audio and the live transcript ("Nothing is recorded while paused."), and **Resume** picks up again. Pausing appears where your device supports it.
4. Select **Stop recording**. The recording uploads, and Bearly starts the final transcript and then the summary.



While you record, the recorder shows the elapsed time and an editable title, and you can keep working anywhere in Bearly. With the sidebar open, a compact recording card shows **Pause**, **Resume**, and **Stop**; with it closed, a floating bar shows the same controls on every page. Bearly suggests a title at 30 seconds and again at 3 minutes, unless you've typed your own.

**Limits:**

- A recording can run up to 3 hours. At the limit Bearly stops and keeps everything ("Recording stopped at 3 hours, the longest a recording can run.").
- Bearly needs at least 250 MB of free storage on the device before it starts.
- If your allowance runs out mid-meeting, the audio keeps recording and the transcript pauses: "Live transcript paused at the account limit. Audio recording continues."
- In the desktop app, recording continues while you move around Bearly or the window reloads. In a browser, keep the tab open: a refresh stops the capture, but audio already saved survives.
- Nothing records while the computer sleeps. On a phone, nothing records while the phone is locked or you're in another app. In a browser, Bearly keeps the screen on while it records, where the browser allows it, but the power button still locks the phone.

### If part of the meeting wasn't recorded

A recording's length is the audio it holds, not the time since you started it. When 5 seconds or more are missing, Bearly says how much and where. Older recordings can still show a longer time than they hold.

| You see | What it means |
| --- | --- |
| "14 min wasn’t recorded, because this device was locked or asleep, or Bearly was in the background. Recording is on again. Keep Bearly open with the screen on." | You're still recording. The compact card and the floating bar say "14 min not recorded" |
| "Recording stopped because this device was asleep, or Bearly was in the background, for 5 hr 9 min. The 2:43:38 before that is saved." | The sleep ended the recording. This can happen after any sleep in a browser on Windows. Elsewhere, it happens when you come back after at least 10 minutes away to a recording you started 3 hours ago or more |
| "Recording stopped because the microphone was disconnected or turned off. The 12:48 before that is saved." | Bearly tried to open a microphone again and couldn't. When the desktop app is also recording the call's audio, it keeps going with that and picks up the microphone again once it's back |
| "14 min of this meeting wasn’t recorded, from 12:48." on a paused or finished recording, or after the message that a recording stopped | The gap starts 12:48 into the audio. With several gaps, it gives the total, how many, and where the first one starts |
| "Recording stopped at 8:41, when Bearly was closed or reloaded. Anything said after that wasn’t recorded." on a finished recording | The audio up to 8:41 is saved |

> **Caution — Consent**
> Only record people with their permission. Recording laws vary by place, and getting consent is your responsibility.


### If the microphone is blocked

When a recording can't start because of the microphone, the recorder says why and offers **Try again** once you've fixed it:

| You see | What to do |
| --- | --- |
| "You closed the microphone prompt. Try again and choose Allow." | Select **Try again** and choose **Allow** |
| "Microphone is blocked for this site. Click the icon left of the address bar, allow Microphone, then try again." (Chrome, Edge, and other Chromium browsers) | Allow the microphone for bearly.ai in the browser, then **Try again** |
| "Microphone is blocked for this site. In the Safari menu, open Settings for this website, set Microphone to Allow, then try again." | Same, in Safari |
| "Microphone is blocked for this site. Click the microphone icon in the address bar, remove the block, then try again." | Same, in Firefox |
| "Microphone is blocked for this site. Allow it in your browser’s site settings, then try again." | Same, in other browsers, including every browser on an iPhone or iPad |
| "Microphone is off for Bearly. Turn it on in your phone’s Settings, under Bearly, then try again." | In the iOS app: turn on **Microphone** in iOS **Settings** → **Bearly** |
| "Microphone access is required to start recording." with **Open microphone settings** | In the desktop app: select the button, allow Bearly in your computer's microphone settings, then start again |
| "Your microphone couldn’t start. Check it isn’t in use by another app, or pick another input in your system settings." | Close the other app using it, or choose another input |
| "Bearly couldn’t find a microphone. Connect one, then try again." | Connect a microphone |

## Your notes

**Your notes** is a notepad on every recording: during the recording, and on the finished recording afterward ("Add what the transcript missed: context, decisions, what to do next."). Notes save on their own as you type and show on your other devices. They hold up to 20,000 characters; a counter appears near the limit. If a save fails, the page says "Couldn’t save your notes. They’re still here; try again." and the next change saves them.

Your notes steer the summary. Bearly treats them as your priorities: it covers every point you wrote, uses your wording where it fits, and fills in the rest from the transcript. When a note and the transcript disagree, the summary says so under **Open questions** instead of picking one.

## The summary

When the final transcript is ready, Bearly writes the summary on its own and shows it under **Summary**: "Writing notes from the transcript and your notes…" while it works. The automatic summary is written by the device that made the recording.

- The summary has Overview, Key points, Decisions, Action items, and Open questions. Owners and due dates appear only if someone said them. Decisions, Action items, or Open questions with nothing to report say "None captured."
- A recording without a summary, such as one made before automatic summaries, shows **Create summary**. If writing a summary fails, you'll see "The summary couldn’t be written. Your transcript is unchanged." with **Try again**.
- To write the summary again, for example after you add notes or name speakers, open **More actions** (**…**) → **Rewrite summary**. It replaces the current summary and uses your saved notes and speaker names.

## The final transcript and speakers

After the upload is checked, Bearly transcribes the whole recording again with speaker separation and replaces the live transcript. Until then the recording shows **Transcribing** and the live transcript ("Transcribing. You can leave this page; the transcript appears here when it’s ready."). Then you'll see "Improving speaker labels…" and "Speaker labels improved". Older recordings that never had this pass offer **Improve speaker labels** under **More actions**.

The **Transcript** header shows how many speakers were identified, or "Voice memo" for a single voice. The audio player above it plays the original at 0.75× to 2× speed.

**Rename a speaker** by clicking or tapping their name in the transcript, during the recording or after it. Type the name in **Name this speaker** and select **Save** or press <kbd>Enter</kbd>; every turn by that speaker updates. Names you give during the recording carry over to the final transcript. Save an empty name to go back to the original label. Names carry through to copies, downloads, and what you hand to a chat, and **Rewrite summary** uses them.

If the final transcript fails, the recording shows **Needs attention** and "The final transcript could not be completed. Your recording is still saved." with **Retry**. The audio stays saved.

On the Free plan, if your free AI runs out before the final transcript is done, the recording says "You’ve used today’s free AI." or "You’ve used this month’s free AI.", usually with the time free AI is back. Your recording is saved. Select **Go Pro** to finish the transcript now, or wait: once free AI is back or you've upgraded, select **Finish transcript**.

## Copy, download, and the … menu

Select a recording under **Recordings** to open it. Its header has an editable title, **Copy**, and **More actions** (**…**).

**Copy** copies the title, the summary, and your notes as Markdown once there's a summary; before that, it copies the transcript with speaker names and times. The button reads **Copied** for a moment.

**More actions** holds:

- **Copy transcript**: the transcript as text, with speaker names and times.
- **Download transcript**: a Markdown file with the title, date, length, your notes, the summary, and the transcript, as far as each exists.
- **Download audio**: the original audio file (`.m4a` or `.webm`), with its size.
- **Add to chat…** and **Add to project**: see [Hand the meeting to a chat or project](#hand-the-meeting-to-a-chat-or-project).
- **Improve speaker labels**, on older recordings, and **Rewrite summary**, once there's a summary.
- **Delete recording**: asks "Delete this recording?" and then permanently deletes the audio, transcript, speaker names, notes, and summary.

Completed recordings, notes, and transcripts are saved to your account, so they're on your other devices when you sign in.

## Ask about this meeting

Under your notes, **Ask about this meeting** takes a question or a request ("Ask about this meeting or draft something from it"). Press <kbd>Enter</kbd> or select **Ask in a new chat**, or pick a suggestion:

- **Draft follow-up email**: a short follow-up to the people in the meeting, with decisions, action items (owners only where stated), and next steps.
- **List action items**: each action item, with an owner and due date only where the meeting states them.
- **What did I miss?**: the short version of what was decided, what changed, and what you need to act on.

Asking opens a new chat with the meeting attached and sends your question as its first message, so the answer starts right away. Nothing goes to anyone else. Keep going in that chat: send the draft by [email](https://bearly.ai/docs/manual/capabilities/email-and-text.md), turn it into a [Page](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md), or ask follow-ups.

Ask and **Add to chat…** become available once the final transcript is ready; until then they show "Available once the transcript is ready."

## Hand the meeting to a chat or project

The meeting goes over as one Markdown file with the title, when it was recorded, its length, your notes, the summary, and every turn with its timestamp, plus the speaker's name when more than one person spoke. Bearly reads it with its [document tools](https://bearly.ai/docs/manual/capabilities/documents.md#research-your-documents-search-docs-read-doc-scan-doc), so it can cite and quote specific turns.

**Add to chat…** puts the file in a chat's draft without sending anything:



1. Open the recording, then **More actions** → **Add to chat…**.
2. Choose **New chat** ("Attach the transcript to a new draft"), or pick an existing chat. With many chats, the picker shows **Recent** and **More chats**, and a "Find a chat..." search box.
3. Bearly attaches the file and focuses the message box. Type what you want done with it and send.



**Add to project** uploads the same file to a project's **Files** tab ("Transcript added"), so every chat in that project can search it. Pick the project from its submenu. It works as soon as there's a transcript, live or final. It needs write access to the project. If you have no projects yet, it reads "Create a Project first".

If your organization turns off **File uploads**, Ask, **Add to chat…**, and **Add to project** are unavailable and read "File uploads are turned off by your organization". With **Project documents and data** off, only **Add to project** is unavailable ("Project file uploads are turned off by your organization").

### What you can ask

Type these in **Ask about this meeting**, or after **Add to chat…**:

```text
Quote the three moments where the client pushed back on pricing, with timestamps.
```

```text
Turn this interview into a 600-word profile in the third person. Keep every direct quote word for word.
```

```text
What did we decide, what's still open, and who needs to hear about each decision?
```

## Recovery

- If an upload can't finish, the recording stays on the device that made it, marked **Saved on device** ("The recording is safe on this device and ready to retry."), with **Retry upload**, and **Discard recording** in its **…** menu. Discarding asks "Discard this saved recording?" and then permanently removes the audio and transcript stored on that device. Your notes show on it, read-only, until it uploads.
- Bearly deletes the local copy only after it confirms the uploaded file is complete.

For an audio or video file you already have, use [Transcribe](https://bearly.ai/docs/manual/capabilities/images-video-audio.md#transcribe) in a chat instead.

## Hide chat names on a call: meeting mode

Meeting mode hides your chat and project names while you're on a call or sharing your screen. It works anywhere in Bearly, not only on the Meetings page.

**Turn it on or off** with <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>M</kbd> (<kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>M</kbd> on Windows and Linux), **Turn on meeting mode** in the command menu, or the account menu → **Turn on meeting mode**. Toggling it with the shortcut shows a brief "Meeting mode on" or "Meeting mode off" notice. While it's on, a **Meeting mode** pill sits at the top of the sidebar; select it to turn the mode off. The menus then read **Turn off meeting mode**. In some browsers the browser's own <kbd>⌘</kbd> <kbd>⇧</kbd> <kbd>M</kbd> command runs instead; use the command menu or the account menu there. On a phone, use the account menu.

**What it does:**

- Chat and project names become blank bars in the sidebar, on project pages, and in an organization's project lists. Your email and initials in the account row are hidden too. Icons, unread dots, and other signs stay.
- The browser tab or window title reads just **Bearly**.
- Reply notifications inside Bearly read "New reply in Bearly" without the chat's name or message.
- The command menu shows no chats until you type a search; a typed search shows matching names.
- End-to-end encrypted chats lock. Nothing is deleted; unlock them as usual.
- Bearly opens a blank New Chat launcher. Text you hadn't sent is set aside, and turning the mode off brings it back along with the page you were on. A draft with files attached stays in place, with names hidden.

**Limits:** meeting mode hides names, not content. A chat you open still shows its messages and files, and renaming, sharing, or deleting something shows its name. Recording titles on the Meetings page, routines, and file names aren't hidden. The setting is saved on this device only and stays on until you turn it off.

## Try this

Each recipe starts from a finished recording.

### Turn a meeting into action items and a follow-up email

You get a follow-up draft with decisions and stated owners, and the email sent.

**Why it works:** **Draft follow-up email** opens a new chat with the whole meeting attached and asks for the draft, so Bearly works from your notes, the summary, and the transcript. Send Email can then send the draft to you, or to teammates Bearly can find on your team, from the same chat.

**You need:** any plan. Admin controls **Meetings**, **File uploads**, and **Email notifications**.



1. Open the recording and select **Draft follow-up email** under **Ask about this meeting**. A new chat opens and Bearly drafts the follow-up. Check names and dates against the transcript.
2. Send it.

   ```text
   Email that follow-up to me with the action list.
   ```



**Swap in:** **List action items** first for a checklist; a text message to yourself instead of email; a [Page](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md) instead of an email for a longer recap; [Fix Grammar](https://bearly.ai/docs/manual/capabilities/documents.md#fix-grammar) on the draft before sending. See [Email and text](https://bearly.ai/docs/manual/capabilities/email-and-text.md) for recipients and limits.

**If it stalls:** if the suggestions are greyed out, the final transcript isn't ready yet. If the draft shows generic speaker labels instead of names, rename the speakers on the recording first, then ask again.

### Publish the decisions to your team as a restricted Page

You get a one-page summary of decisions at a link only named colleagues can open.

**Why it works:** asking about the meeting puts it in a new chat, the chat builds a Page from it, and a **People and teams** audience limits the published link to the people and teams you choose.

**You need:** any plan. Admin controls **Meetings**, **File uploads**, **Sharing**, and **Share with people and teams**.



1. Open the recording and type this in **Ask about this meeting**, then press <kbd>Enter</kbd>.

   ```text
   Turn the decisions from this meeting into a one-page Page: decision, reason, owner, and date, with open questions at the end.
   ```

2. Open the Page and select **Share file**. When the prepared Page opens, select **Publish**, set **Audience** to **People and teams**, and select **Publish and copy link**. Then use **Manage viewers** to add the people and teams who can open it.



**Swap in:** **Anyone with the link** for a client recap (needs the **Public links** control); `/share` to publish the substance of the whole chat.

**If it stalls:** if **People and teams** isn't offered, your organization hasn't allowed restricted links; ask an admin.

### Build a searchable library of your meetings

You get a project where you can ask questions across every meeting you've added, with citations.

**Why it works:** **Add to project** saves each meeting, with your notes and its summary, to the project's files, and with **Always search documents** on, every chat in the project searches those files before answering.

**You need:** any plan. Admin controls **Meetings**, **File uploads**, and **Project documents and data**. Write access to the project.



1. After each meeting, open the recording and select **More actions** → **Add to project**, then pick the project.
2. On the project's **Settings** tab, turn on **Use project defaults** and **Always search documents**. See [Work with files and documents](https://bearly.ai/docs/manual/capabilities/documents.md#always-search-documents-projects).
3. Ask across meetings in any chat in the project.

   ```text
   Across our weekly syncs this quarter, how did the launch date change and who raised each concern? Cite the meeting for each point.
   ```



**Swap in:** one project per client or per course; lecture recordings instead of meetings.

**If it stalls:** search doesn't run in end-to-end encrypted chats, so use a standard chat in the project.

### Turn a voice note into a draft you can edit

You get a structured draft from a spoken idea, ready to polish.

**Why it works:** microphone recording works on any device, asking about the recording sends it to a new chat, and Canvas lets you revise the draft section by section.

**You need:** any plan. Admin controls **Meetings** and **File uploads**.



1. Select **Start recording** (in the desktop app, pick **Microphone only** first) and talk the idea through, then **Stop recording**.
2. When the transcript is ready, type this in **Ask about this meeting** and press <kbd>Enter</kbd>.

   ```text
   Turn this voice note into a blog post outline and a first draft. Keep my examples and phrasing where they're strong.
   ```

3. Select **Edit in Canvas** under the draft and revise it.



**Swap in:** a project plan, a talk outline, or a list of tasks instead of a post.

**If it stalls:** a recording with one speaker shows as a "Voice memo" without speaker names; that's expected.

## Related

- [Convert audio to text](/tools/audio-to-text)
- [Find themes in interview transcripts](/tools/interview-transcript-analyzer)

- [Make images, video, and audio](https://bearly.ai/docs/manual/capabilities/images-video-audio.md)
- [Talk to Bearly: dictation and voice calls](https://bearly.ai/docs/manual/chat/voice.md)
- [Keyboard shortcuts](https://bearly.ai/docs/manual/chat/shortcuts.md)
- [Projects](https://bearly.ai/docs/manual/projects.md)
- [Email and text](https://bearly.ai/docs/manual/capabilities/email-and-text.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Make images, video, and audio](https://bearly.ai/docs/manual/capabilities/images-video-audio.md)
- [Next: Let Bearly use a browser, your files, and your computer](https://bearly.ai/docs/manual/capabilities/browser-and-computer.md)
- [Related: Send email and texts](https://bearly.ai/docs/manual/capabilities/email-and-text.md)
- [Related: Make Pages and edit in Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md)
- [Related: Work with files and documents](https://bearly.ai/docs/manual/capabilities/documents.md)
- [Related: Talk to Bearly: dictation, voice calls, and the live interpreter](https://bearly.ai/docs/manual/chat/voice.md)
