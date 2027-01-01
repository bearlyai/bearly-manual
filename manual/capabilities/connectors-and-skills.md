---
title: "Connect apps and add skills"
description: "Connect Google and Microsoft apps or your own MCP servers, check which tools work in Routines, and create, install, or run skills in Bearly."
canonical: "https://bearly.ai/docs/manual/capabilities/connectors-and-skills/"
markdown: "https://bearly.ai/docs/manual/capabilities/connectors-and-skills.md"
---

# Connect apps and add skills

HTML: [https://bearly.ai/docs/manual/capabilities/connectors-and-skills/](https://bearly.ai/docs/manual/capabilities/connectors-and-skills/)

> Connect Google and Microsoft apps or your own MCP servers, check which tools work in Routines, and create, install, or run skills in Bearly.

Connectors give a chat another app's own tools: find a page in your workspace, read an issue, check a deployment. Skills give Bearly a reusable method for a kind of work, with instructions and, sometimes, scripts it can run on your computer. Both are set up once in **Settings** and then used by name in chats and routines.

## Connectors

Connect a built-in service or add an MCP server you trust to give Bearly access to its tools.

**Use it when:** you want answers from your own work apps, such as open issues, recent deployments, or a workspace page, or you want Bearly to make a change there that you've asked for.
**You need:** your organization allows **MCP Connectors**; to add your own servers, it also allows **Personal MCP servers**. Connectors that need a service sign-in can't be connected in the iOS app (see [Where connectors work](#where-connectors-work)).

A connector goes through three states:

- **Installed** — it's in your list under **Your connectors**, but not signed in or checked yet.
- **Connected** — Bearly reached it; a green dot appears by its name.
- **Active** — you turned it on in a chat. A connected connector does nothing in a chat until you do.

### Add a built-in connector

The **Built-in connectors** list includes [Google connectors](#google-connectors), Outlook Mail & Calendar, SharePoint & OneDrive, Microsoft Teams, Notion, Linear, Calendly, Vercel, Cloudflare, GitHub, Stripe, Webflow, Atlassian, Sentry, and Intercom.



1. Open the account menu at the bottom of the sidebar, select **Settings**, then **Connectors**.
2. Under **Built-in connectors**, select **Add** beside the service — it moves to **Your connectors**, not yet signed in.
3. Select **Connect** and finish the service's own sign-in in the window that opens — read the permissions it asks for before approving. Finishing sign-in shows "Signed in" ("Return to Bearly to finish connecting."); cancelling shows "Sign-in cancelled" in the tab and returns the row to **Connect**.
4. Back in Bearly, the green dot shows it's connected.



### Add your own MCP server



1. Open **Settings** → **Connectors** and select **Add custom MCP server**.
2. Choose a **Transport**: **HTTPS** for a server on the web, or **npm package** to run a package on your computer (desktop app only). Give it a **Name**.
3. For HTTPS, enter the **Server URL** (a Streamable HTTP server over HTTPS) and pick **Authentication**: **OAuth (automatic)** for servers with MCP sign-in (optionally with **OAuth scopes**), **Bearer token**, **Custom headers**, or **No authentication**. For npm, enter the **npm package**, any **Arguments**, and **Environment variables**.
4. Select **Add and check** — Bearly saves the server, contacts it, and lists the tools it found. If it can't connect, the reason appears under the row.



Tokens and header values you enter are stored in this Bearly profile on this device. An npm server runs on your computer as you, so it can reach your files.

> **Caution — Only add servers you trust**
> A remote server sees what each tool call sends it and can return instructions along with its results. An npm package runs on your computer with your access. Add a server because you know who publishes it.


### Turn a connector on in a chat



1. In the chat, select **Connectors** next to the message box — rows show **Active**, **Off**, **Connect**, **Retry**, or **Web browser required**.
2. Select a connected service to make it **Active** — the chip then shows its name, or the number of active connectors.
3. Ask for a specific result and say what must not change:

   ```text
   Using Linear, list the issues assigned to me that changed this week, grouped by project. Don't edit anything.
   ```

4. At **Allow Linear?** (the card names your connector), read the warning, "This connected server controls what its tools do." On the device running the chat, select **Show details** and check **Arguments** to see what the tool will receive. Then answer. **Once** allows that one tool call. **This chat** covers **Use connected apps** in this chat, including tools that change data; set **This chat and Always cover** to **Only** first to allow just this connector.



**What you get:** answers built from the service's own data, and changes made there when you ask for them. Bearly can do only what the server's tools and your account in that service allow.
**Limits:** a tool image over 20 MB is rejected. A connector's answers reset when you disconnect, sign in again, or change the server's settings. A server's own "read-only" labels don't limit an approval.
**Combines with:** [Routines](https://bearly.ai/docs/manual/capabilities/routines.md#tools-and-skills) for scheduled digests; [Pages](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md) and `/visualize` to turn results into a page; [email](https://bearly.ai/docs/manual/capabilities/email-and-text.md) to send them.

You can also ask Bearly to find and connect a service for you, in a typed chat or a voice call: "connect Linear and show my open issues". Bearly asks with a card such as **Connect Linear?**, and that card always asks, even in Full access. If the service needs a sign-in, Bearly then shows **Continue sign-in**.

### Google connectors

In **Settings** → **Connectors**, select **Add** beside each service you want, then **Connect**. Each connector asks only for its own Google permissions. In your chat, open **Connectors** and select the service to make it **Active**.

All built-in Google connectors, including [Gmail & Google Calendar](https://bearly.ai/docs/features/connectors.md#connect-gmail--google-calendar) and [Google Docs & Drive](#google-docs--drive), work only in interactive chats. Routines can't use them.

**Read and make changes**

- **Google Contacts** lets you find and manage contacts and look up people you've emailed. With Google Workspace, you can also search your company directory.
- **Google Tasks** lets you create and update task lists, add or edit tasks, and mark tasks complete.

**Read-only connectors**

These four connectors can't change or delete anything.

- **Google Meet** lets you find past meetings and see who attended. You can also find recordings and transcripts if your Google Workspace plan supports them.
- **Google Search Console** shows how your sites perform in Google Search and whether Google has indexed a page.
- **Google Analytics** runs reports on your Google Analytics 4 (GA4) properties.
- **YouTube** looks up your channel, videos, playlists, and their analytics.

**Approvals**

For these six connectors, **Ask first** shows a card under **Use connected apps** before each read unless you've already allowed it. Choose **Once** on a card like **Read from Google Meet?** to approve just that lookup.

Every change in Contacts or Tasks needs its own approval, even with **Full access**. On a card like **Change something in Google Tasks?**, select **Show details** to review the change.

### Google Docs & Drive

Connect **Google Docs & Drive** under **Settings** → **Connectors**, then make it **Active** in your chat. Bearly sees only the files you pick in Google's file picker and the files it creates. Select **Choose files** on the card Bearly shows in the chat, or beside the connector in **Settings** → **Connectors**, then pick up to 50 files in the window that opens.

**What you get:** read Docs, spreadsheet tabs and ranges, slide text and speaker notes, and the text of text files and PDFs; edit Docs, update cells, add spreadsheet rows, and add slides; and create new Docs, spreadsheets, and presentations.

**Limits:** Google Docs & Drive works in interactive chats only, and choosing files needs Bearly on the web or the desktop app. Every edit asks first in **Ask first**, with a card such as **Edit Google Doc?** that shows the file and the change. Files you picked in the current chat are read without another card. See the [Google Docs & Drive guide](https://bearly.ai/docs/features/connectors.md#connect-google-docs--drive) for approval choices and how to remove Bearly's access.

### Outlook Mail & Calendar

Connect **Outlook Mail & Calendar** under **Settings** → **Connectors**, then make it **Active** in your chat. Use a personal Microsoft account or a work or school account with an Outlook mailbox. If your organization requires approval, ask your IT admin to approve Bearly for Outlook, then try connecting again.

**What you get:** search and read mail, list folders and drafts, save unsent drafts, move messages to **Archive** or **Deleted Items**, and read calendar events. Bearly can also create timed, one-time events without attendees, and update or delete them when you're the organizer.

**Limits:** Outlook works in interactive chats only. Send drafts from Outlook. If Bearly detects an event changed since it was read, ask it to read the event before trying the update or deletion again. See the [Outlook connection guide](https://bearly.ai/docs/features/connectors.md#connect-outlook-mail--calendar) for action limits, approval choices, and how to revoke access.

### Read Microsoft 365 files and Teams channels

**Use it when** you want to find a document in **SharePoint & OneDrive** or check what people decided in a **Microsoft Teams** channel. Both connectors are read-only and work in interactive chats only.

**You need** a Microsoft 365 work or school account. For Teams, your Microsoft 365 admin must approve access to channel membership and messages. If Microsoft blocks sign-in pending approval, try connecting again once your admin approves Bearly.



1. Open **Settings** → **Connectors**. Select **Add** beside the connector you want, then **Connect**. Sign in separately for each connector, even if you already use Outlook in Bearly.
2. When the green dot appears, open **Connectors** in your chat and select the service to make it **Active**.
3. Ask about a file or channel. If Bearly asks to read from the service, review the action before approving it. Relevant content may go to your selected AI model.



### SharePoint & OneDrive

Ask Bearly to find a SharePoint site by name, list its document libraries, or search a library or your OneDrive by keyword. For example, “Find the travel policy in the Finance SharePoint site and summarize the rules for booking flights.”

**What you get**

Bearly can browse folders and answer questions about files you can open, including text files, PDFs, Word documents, Excel workbooks, and PowerPoint presentations.

**File limits for both connectors**

Microsoft converts Office files up to 2 MB to PDF. Bearly can read PDFs up to 4 MiB, including converted files. It reads the first 24,000 bytes of a text file and up to 24,000 characters of extracted PDF text. For a larger Office file, save the relevant pages as a smaller PDF.

### Microsoft Teams

Name the team and channel. For example, “In the Product team’s Launch channel, find posts about the release date and check the replies for changes.”

**What you get**

Bearly can read channel posts, replies, and files in the channel’s **Files** folder and its subfolders.

Search by keyword, sender, or file name. Bearly checks one page at a time and returns the first matching reply per thread. If a page has no matches, ask Bearly to keep checking older posts. For more matches in a thread, ask it to read the rest of the replies.

**Limits**

- You can read standard channels in teams you belong to. Private and shared channels require direct channel membership, even if the channel is shared with your whole team.
- Bearly reads up to 24,000 bytes per post or reply. The Teams connector can't read private chats, send messages, or open files outside the channel folder.

**Combines with** [SharePoint & OneDrive](#sharepoint--onedrive) to compare a channel decision with a document stored elsewhere. Make both connectors **Active** in the same chat.

### Sign in on each device

A connection belongs to the Bearly profile where you set it up: this browser, the desktop app, or the iOS app. It isn't copied to your other devices. Connect the service again on each one you use. Routines use the connections on the device that runs them; if a selected connector isn't connected there, the run says so.

**Disconnect** drops the sign-in but keeps the connector in your list. The pencil (**Edit**) changes a server you added. The **Remove** X takes it out of your list. None of these delete anything in the service itself; to revoke Bearly's access there, use the service's own connected-apps settings.

### Servers from your organization

An organization administrator can add servers to a policy under **Team MCP servers**. They appear in your list with **Managed by your team policy**. You still sign in with your own account: select **Connect**, or the pencil (**Set up authentication**) to enter your own token or header value.

### Where connectors work

| Where | Servers with a token, headers, or no sign-in | Servers with a service sign-in | npm servers |
|---|---|---|---|
| Desktop app | Yes | Yes | Yes |
| Web app and phone browsers | Yes | Yes | No |
| iOS app | Yes | No, shows **Web browser required** | No |
| A browser opened inside another app on Android | Yes | No | No |

npm servers off the desktop app show **Desktop required** and "npm MCP servers require the Bearly desktop app."

## Skills

A skill is a reusable set of instructions—and optional supporting text files—that gives Bearly a consistent method for a job. When you reference a skill with `@` (or `/` at the start of a message), or when your request clearly matches what it's for, Bearly loads the skill and follows its method.

You can save skills directly in your Bearly account so they work across the web (desktop and mobile browsers) and the desktop app, or install local skills with scripts in the desktop app.

**Use it when:** you want the same method every time, such as a weekly update format, a review checklist, a house style guide, or a workflow your organization shares.
**You need:** any Bearly plan, Free included. If Free doesn't cover your email address, go Pro or use an address it covers. See [Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md#what-you-see-at-a-limit). Skills saved in Bearly work on the web, mobile web, and desktop app; installing local skills from repositories or folders and running scripts needs the desktop app. Your organization allows **Skills** (and **Add Skills** to create, edit, or import your own). Organization skills require Bearly Platform and **Policies** → **Access** → **Organization skills** to be on. Built-in skills work on every platform.

### Built-in skills

- **Visualize** — type `/visualize` and describe what you want to see. It turns an idea, layout, process, or dataset into a focused visual: an interactive planner or simulation when controls help, and a generated picture only when you ask for one.
- **Bearly AI Models** — lets scripts Bearly writes call Bearly's models with a short-lived token: chat models, image generation, document text recognition, web search, HTML-to-PDF, and audio transcription. In Work locally and skill scripts, the token is supplied to each run automatically and lasts about five minutes. It carries your personal **Zero Data Retention only** and **EU-hosted models only** settings as well as your organization's rules. See the recipe [Classify a folder of files with Bearly's models](#classify-a-folder-of-files-with-bearlys-models).

### Create or import a skill in Bearly



1. Open a chat on the web, mobile web, or desktop app, select the sliders icon beside the message box, and choose **Chat Settings** → **Skills**.
2. Select **New skill** to write one directly, or **Import SKILL.md** to upload a Markdown skill file.
3. Enter **Name** (lowercase letters, numbers, and single hyphens, such as `weekly-report`; fixed after the first save), **When to use it** (one line), and **Instructions**, then select **Save skill**.
4. The skill appears under **Yours** and is ready in chats on the web, mobile web, and desktop app. To use it in a [routine](https://bearly.ai/docs/manual/capabilities/routines.md#tools-and-skills), select it under that routine's **Tools**. Routines need Pro or higher and run in the desktop app while it's open.



If you save a skill on another device or browser tab, return to the open **Skills** list to see the change.

Skills published by your organization in **Bearly Platform** → **Shared resources** appear in the same list with your organization's name and open read-only. If an organization manages your account, you get only its skills. Otherwise, you decide whether an organization's skills reach you: they're on if you created the organization or accepted its invitation, and wait if an admin added you directly. When an organization you didn't join by invitation shares skills, a notice above your skills ("_Organization_ shares _N_ skills with you" / "Organization created by _admin email_") offers **Turn on** so you can allow them only if you know the organization. You can turn any outside-domain organization's skills off or back on anytime under **Organization skills**. See [Share skills with your organization](https://bearly.ai/docs/manual/platform.md#share-skills-with-your-organization).

### Install local skills and copy them to Bearly (desktop app)

In the desktop app, expand **Add from this computer** under **Chat Settings** → **Skills** to browse **Skill repositories** or use **Install from source** (**Git** with **Add**, HTTPS **URL ZIP** with its **SHA-256**, or **Folder** with **Import Folder** or **Link Folder**). Read **Install third-party skill?** and select **I understand the risks** only for a source you trust. When you add a skill from **Git**, the result appears directly under **Add** and names the skill by its name.

Under your skills list, desktop-installed skills show **This computer** and offer **Pause** / **Enable**, **Uninstall** or **Unlink**, and **Use on all your devices** (which copies up to 50 readable text files, 1 MB total, 100 KB per file to your Bearly account as **Yours · This computer**; edit locally and choose **Update copy** to sync changes).

If your organization limits who adds skills, **New skill**, **Import SKILL.md**, and local install controls are hidden or show that admins manage skills; you keep and can still use the skills you have, and can still delete your existing personal skills or pause local ones.

### Use a skill in a chat



1. Type `@` anywhere in the message box (or `/` at the start of a message) and pick the skill by name under **Skills**.
2. Describe the job or paste your source notes, then send — Bearly loads the skill before answering.
3. If a desktop-installed skill needs to run a local script, a card titled with the skill and the script's path appears under **Run commands**. Select **Show details** to inspect the command, runtime, and timeout, then answer **Once**, **This chat**, **Always**, or **Deny**.



**What you get:** work done the skill's way on web, mobile web, or desktop. For desktop scripts, **This chat** with **Only** chosen in the card's menu is listed in **Permissions** as "Run" plus the skill's name plus "scripts".
**Limits:** skills saved in Bearly hold up to 50 text files (1 MB total, 100 KB per file) and do not run scripts. Personal skills are off inside organization chat apps, and native iPhone and Android apps do not support skills saved in Bearly yet. Desktop skill scripts run as you on your computer (not a sandbox), and binary files or local-only skills stay on that computer.
**Combines with:** [Routines](https://bearly.ai/docs/manual/capabilities/routines.md#tools-and-skills), where you can attach hosted or desktop skills (and turn on **Allow scripts** for desktop scripts); [Work locally](https://bearly.ai/docs/manual/capabilities/browser-and-computer.md#work-locally); [Projects](https://bearly.ai/docs/manual/projects.md), where owners and writers can attach skills to project chats.

Your organization can also turn off **Skill scripts** separately from **Work locally**, and toggle **Organization skills** under **Bearly Platform** → **Policies** → **Access**.

## Try this

### Turn rough weekly notes into a leadership update from any browser

A scannable Friday update under 300 words, formatted the same way every week from web, desktop, or mobile web.

**Why it works:** a skill saved in Bearly travels with your account, so you import `SKILL.md` once and invoke it with `@` on any browser without installing the desktop app.
**You need:** any Bearly plan, Free included; the web, mobile web, or desktop app; your organization allows **Skills** and **Add Skills**.



1. Open a chat → sliders icon → **Chat Settings** → **Skills**, select **New skill** (or **Import SKILL.md**), name it `weekly-report`, set **When to use it** to `Turn rough weekly notes into a crisp Friday leadership update with outcomes, metrics, risks, and next week's priorities.`, paste your update structure into **Instructions**, and select **Save skill**.
2. Start a new chat on the web or your phone's browser.
3. Type `@weekly-report`, pick the skill from the list, and paste your raw notes after it:

   ```text
   Turn these notes into this week's leadership update:
   - Checkout retry logic shipped Tuesday; failed card recoveries rose from 18% to 31%.
   - Fixed mobile Safari cart reset after sign-in redirect.
   - 3 of 4 mid-market prospects asked for ACH invoicing; finance needs to decide by Monday.
   - Next week: finish onboarding checklist, add partial index to bring search p95 under 250 ms, launch 20% pricing test.
   ```



**Swap in:** a `brand-voice` skill published by an admin in **Bearly Platform** → **Shared resources** so the whole team applies the same editorial rules; `/share` afterward to turn the update into a Page; on Pro or higher, a [routine](https://bearly.ai/docs/manual/capabilities/routines.md#tools-and-skills) to run the skill on a schedule in the desktop app, if the routine can get each week's notes itself, such as from a connector.
**If it stalls:** if `@weekly-report` does not appear, confirm the skill is saved under **Chat Settings** → **Skills** and that you are not inside an organization chat app (where personal skills are off).

### Get a weekly issue digest by email

Every Friday afternoon, an email listing what closed and what's still open in your tracker.

**Why it works:** a routine pins the connectors you pick, with **Read-only** keeping the run to tools that only look things up. The run's answer becomes the email, because **Email each result** sends each finished result to you.
**You need:** Pro or higher; the desktop app open on the device that runs the routine; Linear (or another tracker) connected on that device; your organization allows **MCP Connectors**, **Routines**, and **Email notifications**.



1. Connect Linear in **Settings** → **Connectors** in the desktop app — routines use that device's connections.
2. Open **Routines**, select **New routine**, type into **Describe the routine**, then select **Draft routine**:

   ```text
   Every Friday at 4 PM, list the Linear issues closed this week and the ones still open in the current cycle, grouped by project, with owners.
   ```

3. In the editor, open **Tools and skills** → **Plugin** → **Connectors**, pick Linear, and set its **Tools** to **Read-only**.
4. Turn on **Email each result** and select **Create routine**. To see the first digest now, select **Run now** on the routine's page.



**Swap in:** GitHub instead of Linear for pull requests; **Text each result** for a two-line summary instead of an email; a **Notification filter** such as "only if something is overdue".
**If it stalls:** if the run says the connector isn't connected, connect it on the device shown in **Run location**. If **Read-only** leaves no tools for the job, set **Tools** to **All** and keep "don't change anything" in the instructions.

### Turn open pull requests into a status page

A one-page view of open pull requests, grouped by reviewer and age, that you can share.

**Why it works:** the connector returns the pull requests as data in the chat, and `/visualize` turns data already in the chat into a Page.
**You need:** GitHub connected and turned on in the chat; your organization allows **MCP Connectors**.



1. Select **Connectors** by the message box and make GitHub **Active**.
2. Ask:

   ```text
   Using GitHub, list the open pull requests in our main repository with author, reviewers, and days open. Don't comment or change anything.
   ```

   Answer **Allow GitHub?** with **This chat**.
3. Type `/visualize` and ask:

   ```text
   Make a status page from these pull requests: group them by reviewer, flag anything open more than 7 days, and add a filter by author.
   ```

4. Open the Page in the chat, and publish it if you want a link (see [Pages and canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md)).



**Swap in:** Sentry issues or Vercel deployments instead of pull requests; email the page to yourself afterward.
**If it stalls:** the connector's tools decide what Bearly can list. If it can't filter the way you asked, ask for everything first and filter in the next turn.

### Classify a folder of files with Bearly's models

A `labels.csv` that tags hundreds of text files, made by a script that calls Bearly's models for each one.

**Why it works:** Work locally runs a script Bearly writes in your folder, and the built-in Bearly AI Models skill gives that script a short-lived token for Bearly's models, so each file gets its own model call. You don't create or paste an API key, and usage counts on your Bearly account.
**You need:** the desktop app; your organization allows **Work locally** and **Skills**.



1. Select **Work locally** → **Choose folder…** and pick the folder of files.
2. Ask:

   ```text
   Use the Bearly AI Models skill. Write a script that reads every .txt file in this folder, asks a fast model to label each as bug, billing, or how-to, and writes filename and label to labels.csv. Try it on 5 files first, show me the results, then run it on the rest.
   ```

3. Review the script and the command with **Show details**, then select **Once** — the trial run on 5 files shows the labels before the full run.
4. Open `labels.csv`, or ask Bearly to add it to the chat.



**Swap in:** summaries instead of labels; image generation or transcription for a folder of prompts or recordings; a [routine with unattended local access](https://bearly.ai/docs/manual/capabilities/routines.md#unattended-local-access) to label new files every morning.
**If it stalls:** a script that runs longer than its time limit stops; ask Bearly to process the files in batches. If calls start failing after a few minutes, the token expired; ask Bearly to get a fresh one and continue.

## Related

- [Approvals, permissions, and Full access](https://bearly.ai/docs/manual/capabilities/permissions.md) — what each connector and script approval covers.
- [Use Bearly from scripts and agents](https://bearly.ai/docs/manual/api-and-agents.md) — API keys for code that runs outside Bearly.
- [Connectors](https://bearly.ai/docs/features/connectors.md) and [Skills](https://bearly.ai/docs/features/skills.md) in the feature guides.

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Let Bearly use a browser, your files, and your computer](https://bearly.ai/docs/manual/capabilities/browser-and-computer.md)
- [Next: Automate with Routines](https://bearly.ai/docs/manual/capabilities/routines.md)
- [Related: Make Pages and edit in Canvas](https://bearly.ai/docs/manual/capabilities/pages-and-canvas.md)
- [Related: Send email and texts](https://bearly.ai/docs/manual/capabilities/email-and-text.md)
- [Related: Connect services and MCP servers](https://bearly.ai/docs/features/connectors.md)
- [Related: Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md)
