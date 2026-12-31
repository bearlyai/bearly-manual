---
title: "Use Bearly from scripts and agents"
description: "How developers and AI agents use Bearly programmatically, including personal API keys, organization keys and service accounts from Bearly Platform, the Bearly API's endpoints, authentication, models, limits, and errors, the Bearly AI Models skill for scripts inside Bearly, links that open Bearly with a prompt, the Markdown versions of this manual, remote modules, and guidance for agents that operate Bearly's interface for a person."
canonical: "https://bearly.ai/docs/manual/api-and-agents/"
markdown: "https://bearly.ai/docs/manual/api-and-agents.md"
---

# Use Bearly from scripts and agents

HTML: [https://bearly.ai/docs/manual/api-and-agents/](https://bearly.ai/docs/manual/api-and-agents/)

> How developers and AI agents use Bearly programmatically, including personal API keys, organization keys and service accounts from Bearly Platform, the Bearly API's endpoints, authentication, models, limits, and errors, the Bearly AI Models skill for scripts inside Bearly, links that open Bearly with a prompt, the Markdown versions of this manual, remote modules, and guidance for agents that operate Bearly's interface for a person.

Bearly has a few doors for code and agents. Your own programs can call Bearly's models with an API key. Scripts that Bearly writes and runs for you can call the same models without a key. And this manual is available as plain Markdown, so an agent can read it directly.

| You want to | Use |
|---|---|
| Call Bearly's models from your own code or a coding tool | [The Bearly API](#the-bearly-api) with an [API key](#api-keys) |
| Give an organization's script or service its own key, cap, and rate limit | [Organization keys](#organization-keys) from Bearly Platform |
| Have a script Bearly writes in a chat call Bearly's models | The built-in [Bearly AI Models](#scripts-inside-bearly) skill |
| Read this manual from an agent or a script | The [Markdown versions](#read-this-manual-as-markdown) |
| Add your own tools to chats from your server | [Remote modules](#remote-modules), an advanced feature that's off by default |
| Operate Bearly's interface for a person | [Guidance for agents](#guidance-for-agents-operating-bearly) |

## API keys

An API key lets your code call the Bearly API as your account.

**You need:** a Bearly account. On a managed organization, the policy must allow the **Bearly API**; if it doesn't, **Developers** is missing from the account menu and **API keys** from Settings.



1. Open the account menu at the bottom of the sidebar and select **Developers** — Settings opens at **API keys**.
2. Select **Create API key**.
3. Enter a **Note** that says where the key is used, such as "Production app" (required, up to 50 characters), and select **Create**.
4. Use the copy icon on the key's row, and store it in a secret manager or a server environment variable.



**What you get:** a key that works until you delete it. You can reveal and copy it again later from the same row.
**Limits:** keys have no scopes or expiry. A key can call models only: it can't read or create chats, projects, files, or settings. Keep keys out of browser code, public repositories, and email.

To revoke a key, select **Delete** on its row, or open **Settings** → **Devices** → **Browser extension and API keys** and select **Remove**. Deleting takes effect on the next request. The browser extension's own key is listed there too, as **Browser extension**.

### Organization keys

Organization admins create keys in [Bearly Platform](https://bearly.ai/docs/manual/platform.md#give-a-script-or-service-its-own-key) under **Keys & access**. They call the same API with the same base URLs.

- A **Service account** key belongs to a script or service, not a person. Its spend comes from the organization's prepaid API credit and counts against the service account's monthly cap.
- A **Personal** key acts as the admin who made it, with their policy and limits.
- An **Admin** key manages the organization through the API and can't call models.

Admins can limit each key to chosen models, a monthly cap, a number of requests per minute, and an expiry date, rotate it with up to 24 hours of overlap, and revoke it. Its usage shows on Platform's **Usage** page by key.

## The Bearly API

The Bearly API accepts requests in the Chat Completions, Responses, and Messages formats, so client libraries and coding tools that let you set a base URL and an API key can point at Bearly without code changes. Requests, responses, and streams keep the format your client already uses.

| Format | Base URL |
|---|---|
| Chat Completions, Responses, and Embeddings | `https://api.bearly.ai/v1` |
| Messages | `https://api.bearly.ai` |

| Operation | Path |
|---|---|
| Create a chat completion | `POST /v1/chat/completions` |
| Create a response | `POST /v1/responses` |
| Create a message | `POST /v1/messages` |
| Create a text embedding | `POST /v1/embeddings` |
| Ask Jev a question | `POST /typesafe/v1/systemone` |
| Read a document with Mistral OCR | `POST /mistral/v1/ocr` |
| List models | `GET /v1/models` |

Send the key as `Authorization: Bearer YOUR_KEY` or `X-Api-Key: YOUR_KEY`. Jev and Mistral OCR use their makers' own formats; see [Ask Jev about text](https://bearly.ai/docs/api-access/jev.md) and [Read documents with OCR](https://bearly.ai/docs/api-access/ocr.md) for examples. Listing models needs no key. Every API request goes to a zero-retention route. For a first call with each SDK, follow [Call Bearly's zero-retention API](https://bearly.ai/docs/api-quickstart.md).

```bash
curl https://api.bearly.ai/v1/chat/completions \
  -H "Authorization: Bearer $BEARLY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "bearly-fast", "messages": [{"role": "user", "content": "Hello"}]}'
```

### Create text embeddings

Send text to `POST /v1/embeddings` with a Bearly API key to get vectors for search or similarity. Send several strings as an array to get one vector per string. Use the same model and vector dimensions when indexing documents and embedding search queries. See [Create text embeddings](https://bearly.ai/docs/api-access/embeddings.md) for the models, limits, and a search example.

For teams that require EU-hosted models, use `text-embedding-3-small`. Requests for `text-embedding-3-large` return `403` under this policy.

### Images, PDFs, tools, and structured output

Most chat models read images, and GPT, Claude, Bearly Pro, and Bearly Ultra also read PDFs. Send the file inside the request; see [Send images and PDFs](https://bearly.ai/docs/api-access/images-and-pdfs.md). Models can [call functions your code runs](https://bearly.ai/docs/api-access/tool-calling.md) and [reply in JSON that matches a schema](https://bearly.ai/docs/api-access/structured-output.md). Some models take tools only in the Responses format; the tool page lists them.

### Models

Call `GET https://api.bearly.ai/v1/models` for the current list; each model lists the formats it supports. Use a model only with a format it supports. `bearly-fast`, `bearly-pro`, and `bearly-ultra` are the app's **Bearly Fast**, **Bearly Pro**, and **Bearly Ultra**. Those names stay stable while the model behind them may improve, so they're the safest choice for code you don't want to update. When the host that runs `bearly-pro` fails before it answers, or is slow to start a streamed Responses request, Bearly can send the request to a backup host that runs the same model with zero data retention. A reply a backup serves costs 10% more and may leave out reasoning items. Service accounts stay on the first host. So do keys under a spending cap, their own or their organization's, unless the request can cost at most 1¢. A model that's removed returns `model_not_found`. Before a model retires, Bearly emails the accounts that call it; see [When a model retires](https://bearly.ai/docs/manual/chat/models.md#when-a-model-retires).

### Billing and limits

- Usage on a personal key is billed to your account like chat: your plan's allowance, your credits, and your organization's limits and model policy all apply. A service-account key spends the organization's API credit instead.
- If your code stops reading a stream early, the model still finishes and the full response is billed.
- Up to 10 requests can run at once per account, and the next one gets `429`. If you need more at once, email support@bearly.ai; Bearly can raise the limit for your account.
- Only tools your own code defines and runs work. Tools hosted by a model provider, background mode, and priority processing return `400`.
- Continuing from an earlier response with `previous_response_id`, or retrieving a past response, isn't available. Send the conversation history with each request.
- A team's list of allowed models doesn't cover Jev or Mistral OCR. Turning off **Bearly API** does.
- Organization API credit covers text requests and embeddings, including [Claude Code](https://bearly.ai/docs/api-access/claude-code.md) and [Codex](https://bearly.ai/docs/api-access/codex.md) on a service-account key. It doesn't cover images, PDFs, Jev, or Mistral OCR yet. Each running request sets aside credit until it finishes.
- The API covers model calls only. It doesn't offer image generation, audio, or file endpoints. Bearly doesn't offer a hosted MCP server or webhooks.

### Errors

| Status | Meaning |
|---|---|
| `400` | The request uses an option the Bearly API doesn't support; the message names it |
| `401` | The key is missing, wrong, or deleted |
| `402` | Your plan doesn't include the model, your allowance or credits can't cover the request, or a Free-plan check refused it. For a service-account key: your organization's API credit has run out, or the request is a kind API credit doesn't cover yet |
| `403` | Your organization turned off the **Bearly API** for you, or its model policy or the key's model list blocks the model |
| `404` | `model_not_found`: the model name is wrong, doesn't support that format, or isn't offered any more |
| `429` | Your account already has its limit of requests running: 10, unless Bearly raised it. For an organization key: it reached its requests per minute, or it, its service account, its group, or the organization reached a monthly spending limit, which resets on the 1st. When the model itself is rate limited upstream, Bearly returns `429` ("The model is rate limited. Retry after the delay in the Retry-After header.") with a `Retry-After` header |

Other errors come from the model provider, passed through unchanged. [Handle errors and limits](https://bearly.ai/docs/api-access/errors-and-limits.md) has fixes for each one and a retry example.

## Scripts inside Bearly

When Bearly writes and runs a script for you, in [Work locally](https://bearly.ai/docs/manual/capabilities/browser-and-computer.md#work-locally) or a skill script, the built-in **Bearly AI Models** skill lets that script call Bearly's models: chat models, image generation, document text recognition, web search, HTML-to-PDF, and audio transcription. The script gets a short-lived token, supplied to each run automatically and good for about five minutes; it works only for model calls. You don't create or paste an API key, and usage counts on your account. The token carries your personal **Zero Data Retention only** and **EU-hosted models only** settings as well as your organization's policy: if a feature such as **Images** is off, or **Transcription**, **Meetings**, and **Cloud dictation** are all off, the script's request is refused before it runs or is charged, with a sentence such as "Your team's policy turns off image generation."

```text
Use the Bearly AI Models skill. Write a script that reads every .txt file in this folder, asks a fast model for a one-line summary of each, and writes summaries.csv. Try 5 files first.
```

See the recipe [Classify a folder of files with Bearly's models](https://bearly.ai/docs/manual/capabilities/connectors-and-skills.md#classify-a-folder-of-files-with-bearlys-models).

## Read this manual as Markdown

Every page of this manual has a Markdown version for agents and scripts.

- **One page:** drop the trailing slash and add `.md`. For example, `https://bearly.ai/docs/manual/capabilities/routines/` is also `https://bearly.ai/docs/manual/capabilities/routines.md`. A request to the normal address with `Accept: text/markdown` gets the Markdown too.
- **The index:** `https://bearly.ai/docs/manual.md` lists every page with a one-line description.
- **The whole manual:** `https://bearly.ai/docs/manual-full.txt` is every page in one document.
- **Everything:** `https://bearly.ai/llms.txt` links the manual, the feature guides, and their full-text bundles, including `https://bearly.ai/llms-full.txt` for all the guides.

Each page's description says what it answers, so an agent can pick a page from the index and fetch only that one.

## Remote modules

Remote modules let a developer add custom tools to Bearly chats from their own server. They're an advanced feature and are off by default for everyone.

- On a managed organization, an administrator can add modules to a policy under **Remote modules** in the policy's **Developer** section, so they load for everyone on that policy.
- An administrator can also turn on **Personal remote modules** ("Allow members to configure their own remote modules."). Members then add their own under **Developers** → **Modules** with **Endpoint**, **Module Name**, and **Secret Key**, then **Add Module**. The pane notes "Only add modules from trusted sources."
- Modules load in your chats, never in routines. In the web app, a module must be a public HTTPS server that accepts requests from Bearly's site; the desktop app can also reach servers on your computer or local network.

> **Danger — A remote module sees your messages**
> A remote module receives your email address, the content of each message, and links to the chat's files in every chat where it's loaded. Add only modules you run yourself or fully trust.


## Guidance for agents operating Bearly

If you're an AI agent using Bearly's interface for a person, these labels are stable places to start:

- **Sidebar:** **Hide sidebar**, **Search chats**, and **New chat** in the top row; **Chat**, **Prompt templates**, **Routines**, **Meetings**, the **Projects** list (each project opens a page with **Chats**, **Files**, **Sharing**, and **Settings** tabs), and the account menu at the bottom with **Settings**, **Turn on meeting mode**, **Billing**, **Developers**, and **Organizations**.
- **Meetings:** **Start recording** (in the desktop app, with a menu for **Call + microphone** or **Microphone only**), **Stop recording**, **Your notes**, **Summary** with **Create summary**, **Ask about this meeting** with its suggestions, **Copy**, and **More actions** with **Add to chat…** and **Add to project**.
- **Composer:** the message box, the model picker, the **Send**, **Queue**, and **Stop** buttons, and the chips at the foot of the box: **Permissions** (or **Full access**), **Connectors**, and **Work locally** in the desktop app. Typing `/` opens commands such as `/email`, `/sms`, `/skill`, and `/visualize`.
- **Command menu:** <kbd>⌘</kbd> <kbd>K</kbd> (<kbd>Ctrl</kbd> <kbd>K</kbd> on Windows and Linux), with **New**, **New Routine**, and **Switch Chats**.
- **Settings:** a window titled **Settings** over the current page, with groups **Account**, **Organizations**, **Chats** (when opened from a chat), **Preferences**, **Privacy**, **Connections**, **Desktop app**, and **Developer**. See [Settings reference](https://bearly.ai/docs/manual/settings-reference.md).
- **Routines:** **New routine**, **Describe the routine**, **Draft routine**, **start from scratch**, **Create routine**, **Edit**, **Save**, and, on a routine's page, **Run now** and **Pause**.

Leave these to the person, and say so instead of acting:

- **Approval cards** for actions they haven't clearly asked for, and anything that always asks: connecting a new service, listing, reading, or deleting chats, Computer Use safety checks, and routine consent cards for unattended local access and browser access. Leave **Send more messages?**, People Search confirmations, and cards that spend from the plan to the person too.
- **Always** on any approval card, and **Always** in **Settings** → **Permissions** — it applies in every chat on every device.
- **Enable full access?** and **Start every new chat in Full access?** — turn these on only when the person asks for exactly that.
- **Certificate warnings** in Bearly Browser, passwords, payment details, CAPTCHAs, and the computer's own permission prompts.
- **Sign-in codes** from email, phone verification codes, and **Agree & send code** for texting terms.
- **Purchases and plan changes**, **Delete account**, deleting chats or routines, and removing devices.
- End-to-end encryption setup and the recovery phrase.

Before sending an email or text for someone, confirm the recipient and the contents: there's no approval card, and a sent message can't be recalled. When a feature needs the desktop app, Bearly shows **Use the desktop app** or **Get Bearly**; tell the person rather than working around it.

## Try this

### Point a coding tool at Bearly

Your editor's AI assistant, or any tool that accepts a custom base URL, running on Bearly's models and billed to your Bearly plan.

**Why it works:** the Bearly API speaks the Chat Completions, Responses, and Messages formats, so a tool built for one of them only needs a new base URL and key.
**You need:** an API key; on a managed organization, the **Bearly API** allowed.



1. Create a key under **Developers** → **API keys**.
2. In the tool's model settings, set the base URL to `https://api.bearly.ai/v1` for Chat Completions or Responses, or `https://api.bearly.ai` for Messages, and paste the key. For Claude Code, Codex, or OpenCode, follow its own page instead: [Claude Code](https://bearly.ai/docs/api-access/claude-code.md) runs only Claude models, [Codex](https://bearly.ai/docs/api-access/codex.md) only models that support Responses, and [OpenCode](https://bearly.ai/docs/api-access/opencode.md) needs one provider for each format. For Claude Opus 5.5 in OpenCode, add `claude-opus-5-5` to `bearly-claude` and leave thinking on its default setting.
3. Set the model to `bearly-pro`, or pick one from `GET https://api.bearly.ai/v1/models` that supports the tool's format.
4. Send a test prompt and check **Settings** → **Usage** for the request (paid plans).



**Swap in:** `bearly-fast` for quick, inexpensive completions; `bearly-ultra` for the hardest work.
**If it stalls:** `404 model_not_found` usually means the model doesn't support the format the tool uses; pick another from the list. `429` means your account already has its limit of requests running (10 unless raised); lower the tool's parallelism.

### Give an agent the right manual page

An outside agent that answers "how do I…" questions about Bearly from the manual itself, fetching one short page instead of the whole site.

**Why it works:** the Markdown index lists every page with a one-line description of what it answers, and each page has a Markdown version at a predictable address.
**You need:** an agent that can fetch web pages.



1. Have the agent fetch `https://bearly.ai/docs/manual.md` and pick the page whose description matches the question.
2. Have it fetch that page's Markdown version, for example `https://bearly.ai/docs/manual/capabilities/permissions.md`.
3. Have it answer with the page's exact labels and steps, and link the person to the normal page.



**Swap in:** `https://bearly.ai/docs/manual-full.txt` when the agent can hold the whole manual at once; the feature guides through `https://bearly.ai/llms.txt` for more detail on one feature.
**If it stalls:** if a label in the manual doesn't match what the person sees, their organization may have turned that feature off, or the feature needs the desktop app or a paid plan; check [What works where](https://bearly.ai/docs/manual/get-bearly.md#what-works-where).

## Related

- [Call Bearly's zero-retention API](https://bearly.ai/docs/api-quickstart.md) — a first call with the OpenAI or Anthropic SDK, model discovery, and errors.
- [Use the Bearly API](https://bearly.ai/docs/api-access.md) — the endpoints, and a guide for each: text, tools, structured output, images and PDFs, embeddings, OCR, and errors.
- [Bearly Platform](https://bearly.ai/docs/manual/platform.md) — organization keys, service accounts, API credit, and usage.
- [Connect apps and add skills](https://bearly.ai/docs/manual/capabilities/connectors-and-skills.md) — connectors and skills inside Bearly.
- [Guide for AI assistants](https://bearly.ai/docs/manual/for-ai-assistants.md) — how an assistant should use this manual to help people.

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Guide for AI assistants](https://bearly.ai/docs/manual/for-ai-assistants.md)
- [Next: Fix common problems](https://bearly.ai/docs/manual/troubleshooting.md)
- [Related: Run your organization in Bearly Platform](https://bearly.ai/docs/manual/platform.md)
- [Related: Ask Jev about text with the Bearly API](https://bearly.ai/docs/api-access/jev.md)
- [Related: Read documents with OCR in the Bearly API](https://bearly.ai/docs/api-access/ocr.md)
- [Related: Call Bearly's zero-retention API](https://bearly.ai/docs/api-quickstart.md)
