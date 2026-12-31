---
title: "Privacy and security controls"
description: "Every privacy and security control in Bearly and what it changes, including Zero Data Retention only, EU-hosted models only, end-to-end encryption with recovery phrase, device approval, and passkeys, incognito chats that delete themselves, personalization, memories and web search, project passwords, tool permissions, signed-in devices, logging out, account deletion, text messages, sending a chat to Bearly support, what organization admins can and can't see, and admin-only controls."
canonical: "https://bearly.ai/docs/manual/privacy-and-security/"
markdown: "https://bearly.ai/docs/manual/privacy-and-security.md"
---

# Privacy and security controls

HTML: [https://bearly.ai/docs/manual/privacy-and-security/](https://bearly.ai/docs/manual/privacy-and-security/)

> Every privacy and security control in Bearly and what it changes, including Zero Data Retention only, EU-hosted models only, end-to-end encryption with recovery phrase, device approval, and passkeys, incognito chats that delete themselves, personalization, memories and web search, project passwords, tool permissions, signed-in devices, logging out, account deletion, text messages, sending a chat to Bearly support, what organization admins can and can't see, and admin-only controls.

This page lists every control that changes what Bearly stores, what reaches an AI model, and who can open your work, with the exact path to each one.

## What applies to every account

- Bearly doesn't train AI models on your chats.
- No ads. We don't sell your data.
- Chats and files are encrypted at rest, each with its own key.
- AI labs never learn who is asking: no name, account, or IP address reaches them. Anything you type about yourself is still part of your message.
- In Bearly for Android 6.1.21 and later, OpenAI checks image requests, attached photos, and finished pictures for sexual content, whichever model you pick. It never receives your name, account, or IP address.
- Web search sends the search provider your query, never your name, account, or IP address. Image search runs on a provider that keeps nothing after it answers.
- Computer use runs on your device. It's in the desktop app only, and the screenshots you approve go to the model you picked.
- We keep your email and plan, a usage record for each request (which model, how much, and your IP address), and server logs that include your IP. The full list, with who can read what, is in [How Bearly handles your chats](https://bearly.ai/docs/privacy-security.md).

What you type, attach, or let a tool read still goes to the model handling your request. The controls below decide how much context goes with it and where your chats are kept.

## Quick reference

| Control | Where | What it does | How to undo |
| --- | --- | --- | --- |
| **Zero Data Retention only** | **Settings** → **Privacy and security** | Chats use only zero-retention models, and fallbacks stay on them | Turn it off, unless your organization requires it |
| **EU-hosted models only** | **Settings** → **Privacy and security** | Chat models, OCR, and transcription use EU-hosted models | Turn it off unless your organization requires it |
| End-to-end encryption | [Set it up on the web or desktop](#set-it-up-on-your-first-device), then [approve the phone app](#approve-a-new-device) | New chats are encrypted on your devices | Choose standard encryption for a new chat. Existing encrypted chats stay encrypted. |
| **Encrypt all new chats with this key** | **Settings** → **Privacy and security** on the web or desktop, after setup | Makes end-to-end encryption the default for new chats | Turn it off |
| **Incognito chat** | The incognito icon next to **New chat**, or the chat's title menu | Starts a chat that opens only on this device and deletes itself 1 hour after your last message | Change the timer, or select **Delete now** |
| **Use in chats** | **Settings** → **Personalization** (open Settings from a chat) | Controls whether your name, occupation, and About you go to the model | Turn it on or off |
| **Memories** | **This chat**, **New chats**, or the composer | Off stops recall of earlier chats | Set it back to **Auto** |
| **Web Search** | **This chat**, **New chats**, or the composer | Off stops the chat from searching the web on its own | Set it back to **Auto** |
| Project password | The project's **Sharing** tab → **Encryption** → **Password protection** → **Protect** | Adds a password lock to a project, and its chats are read-only while locked | **Remove** |
| **Lock all data** | **Settings** → **Profile** | Relocks every password-protected project on this device | Enter the passwords again |
| **Permissions** | Composer | **Ask first** asks before tools act. **Full access** doesn't. | Switch back |
| This chat's answers | Composer → **Permissions** | Set a kind of action to **Ask**, **Revoke** one item, or **Ask about everything again** | Allow again |
| **Always** answers | **Settings** → **Permissions** | Set a kind of action back to **Ask**, on every device | Allow again |
| **Devices** | **Settings** → **Devices** | Signs out other devices and removes extension or API keys | Sign in again |
| **Log out** | **Settings** → **Profile**, or the account menu | Syncs, then clears Bearly's data from this device | Sign in |
| **Change email** | **Settings** → **Profile** | Asks Bearly support to move your account to a new email after you confirm both addresses | **Cancel request** until support starts the change |
| **Delete account** | **Settings** → **Account** → **Profile** | Schedules permanent deletion after email verification | **Cancel deletion** before the final reminder |
| Text messages | **Settings** → **Phone and SMS** | Stops texts or deletes your number | Set it up again |
| [**Send to support**](#send-a-chat-to-support) | The chat's title menu, or the **⋯** menu on phones | Sends support a copy of one chat, deleted after 30 days | Can't be unsent |
| Browser data | **Settings** → **Browser** (desktop app) | Resets tabs and approvals, deletes cookies and site data, blocks trackers | — |

## Zero Data Retention only

Turn on **Zero Data Retention only** and Bearly shows only zero-retention models, and automatic fallbacks stay on them too. Reach for it when a chat may include confidential material and you want no model provider keeping prompts or replies after it answers.

**You need:** any plan, on any platform. It's off by default.



1. Open **Settings** → **Privacy and security** — the pane reads "Only use AI routes where providers do not retain your prompts or responses after processing. Automatic fallbacks follow the same rule."
2. Turn on **Zero Data Retention only** — the model picker now hides models without a zero-retention route.



**What you get:** in the model picker, every model has a **ZDR** or **Standard** badge ("Zero data retention" or "Standard retention"). While the setting hides models, the picker shows **ZDR on · Some models hidden** with a **Change** link back to this pane. The setting belongs to your account, so it applies on every device once they sync.

**Limits:**

- **Claude Opus 5.6** has a **Standard** badge. Anthropic retains its prompts and replies for 30 days when you use it through Bearly. The picker hides it when **Zero Data Retention only** is on. See [Anthropic's model-specific retention rules](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements).
- It covers the language models that write and work in your chats, including the models Bearly uses inside chat tools such as Council's experts, as well as scripts running inside Bearly with the **Bearly AI Models** token. Council can offer fewer experts when it's on.
- It also covers text to speech: Read aloud and Voice Studio use only the **Studio**, **OpenAI** and **AssemblyAI** voice engines, which have zero data retention, and **Fast** is refused. If your organization's policy doesn't allow any of those engines, speech isn't made: "No speech model that meets your Zero Data Retention only setting is available, so audio can't be created."
- It also covers image and video models. Image tools and the image editor use only zero-retention models: if you or Bearly name one that isn't, such as Seedream 4.5 or Muse Image, the image is made with a zero-retention model and the reply says which one and why, and the image editor names the model: "Seedream 4.5 doesn't meet your Zero Data Retention only setting. Choose another model for this action." **Seedream 4.5**, **Flux 2 Pro**, **Flux 3.1 Fast** and **Qwen Image 3 Pro** switch to **Nano Banana 2 Lite**, or to **MAI Image 2.6 Flash** when your organization's model policy blocks it or it fails. If the policy blocks both, no image is made. **GPT Image** switches to its zero-retention version when the setting is on, so transparent backgrounds still work. If that version is busy or fails, the chat's image tools can make the image with another zero-retention model, and the reply says which one. If it refuses the request, or you picked the model in the image editor, Bearly shows the error. Neither goes to a service that keeps data. Changing just part of an image works with **GPT Image** and **Nano Banana 3**: the chat uses Nano Banana 3 unless you name a model, and **Change area** and **Extend edges** offer both. If your organization's model policy blocks the models an action needs, Bearly says no model that meets the setting can do it. Remove background still works. New videos use Gemini Omni, and editing an existing video isn't available.
- It also covers transcription: dictation, meeting transcripts, and transcribing audio and video files use only zero-retention transcription models. Every transcription model Bearly offers has zero data retention, so all of them keep working with the setting on.
- It doesn't cover text extraction from files, voice calls, or other tool services. Deep Research, People Search, Scholar's academic web search, YouTube search, and reading web pages also reach their usual services.
- The [live interpreter](https://bearly.ai/docs/manual/chat/voice.md#live-interpreter) doesn't need it: every session runs on a zero-retention model, with the setting on or off.
- If settings can't sync, Bearly keeps the rule on and the switch is unavailable: "Settings sync is unavailable. Zero Data Retention routes remain required until Bearly reconnects." The banner reads **ZDR on until settings sync**.
- If your organization also limits models, you see only models allowed by both, and the banner notes **managed account**.
- If your organization turns on **Zero Data Retention only** for its managed domain, the switch here is on and locked, with "Your organization requires this." Your own choice is kept and applies again if the organization turns its switch off. The organization's switch goes further than this setting: voice calls use Grok Voice, and Deep Research runs as Bearly's own research on zero-retention models. See [Zero Data Retention for an organization](https://bearly.ai/docs/manual/organizations.md#zero-data-retention).

**Combines with:** [Models](https://bearly.ai/docs/manual/chat/models.md) to pick among zero-retention models, and the [organization model allow-list](https://bearly.ai/docs/manual/organizations.md) for a team-wide rule. An organization admin can also turn on **Zero Data Retention only** for everyone on the company's managed domain in [Platform settings](https://bearly.ai/docs/platform/settings.md#zero-data-retention-only).

## EU-hosted models only

Turn on **EU-hosted models only** to run chat models, OCR (reading text from PDFs and images), and transcription on EU-hosted models.

**You need:** a signed-in account. Your plan and organization still determine which models you can use.



1. Open **Settings** → **Privacy and security**.
2. Turn on **EU-hosted models only**, below **Zero Data Retention only**. The switch reads "Only use models served from data centers in the EU. Models without an EU host are hidden, and automatic fallbacks stay in the EU. Memory and outside tools like web search still run outside the EU."



**What you get:** The setting is saved to your account and syncs across devices. The model picker keeps the usual names and hides models without EU hosting. These models have EU hosting:

| Model | EU hosting |
| --- | --- |
| Bearly Pro, Bearly Ultra, Bearly Fast | EU-hosted versions of the same picker choices |
| GPT 6 Luna, GPT 6 Sol, GPT 6.2 Sol, GPT 6.1 Terra, GPT 6.2 Astra, GPT 6.3 Astra | Azure EU Data Zone, set up in Sweden. Processing can take place in other EU member states. |
| Opus 5.5, Sonnet 5.5, Haiku 5.5 | Claude models on AWS Bedrock, via Frankfurt |
| Gemini 4 Carbon, Gemini 4 Neon, Gemini 4 Hydrogen, Gemini 3.8 Flash | Google Cloud's EU region covers EU member states and excludes the UK and Switzerland. |
| Mistral OCR | EU-hosted text extraction |
| AssemblyAI transcription | EU-hosted transcription, including live transcription |

**Limits:**

- Bearly's main servers and database are in the US. We store files and backups with Cloudflare, which doesn't guarantee us a storage country, so we don't promise one. We also keep copies of chats, chat files and weekly database backups at AWS in Virginia. Requests pass through the US, so this switch changes where models process requests and provides no EU data residency.
- Claude Opus 5.6, Fable, Gemini Helium, GLM, Kimi, DeepSeek, Muse, Grok, Ergo, video models, real-time voice calls, and System One have no EU option. Translating a document into a Word file, sound effects, and background removal are off for the same reason, under both your personal setting and an organization rule. Google's hosted Deep Research is off. Bearly's own research can still run, subject to your tool settings. Google Search and Maps built into Gemini are unavailable on its EU models.
- Image generation and edits need an eligible EU-hosted image model. If none can run your request, Bearly explains whether your personal setting, your organization's rule, or unreadable privacy settings stopped it. See [Make images, video, and audio](https://bearly.ai/docs/manual/capabilities/images-video-audio.md#imagine).
- Scripts running inside Bearly with the **Bearly AI Models** token follow your personal **EU-hosted models only** setting as well as any organization rule.
- GPT 6.3 Astra can't listen to attached audio files on its EU host. It uses transcription to read them instead.
- Only the organization switch moves Memory processing to the EU. Outside tools such as web search can still run in the US unless an organization admin turns on **Also turn off outside tools**.
- With **Also turn off outside tools** on, outside tools without an EU or EEA source are refused. Maps and Weather keep working: Maps comes from TomTom's EU service and covers finding places and addresses, place details, and driving, walking, and cycling routes and travel times. Weather comes from MET Norway, the Norwegian Meteorological Institute in Oslo, and covers current conditions and forecasts. Place reviews and ratings, transit directions, fuel prices and EV charger availability, search along a route, weather alerts, air quality, pollen, and past weather are unavailable. The iOS app refuses Maps and Weather under this option.
- While settings load, the switch stays on and you can't change it. If sync fails, you see "Settings sync is unavailable. EU-hosted models remain required until Bearly reconnects." If your organization turns it on for you, the switch is locked on and reads "Your organization requires this."
- When the setting applies to you, models draw from your credits at their EU rates. Azure's EU rates are about 20% higher than its global rates, and Google Cloud, AWS Bedrock, and Mistral are 10% higher. AssemblyAI costs the same. Bearly Fast uses Gemini 3.8 Flash in the EU and uses more credits per message than standard Bearly Fast. See [Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md).

**Combines with:** [Zero Data Retention only](#zero-data-retention-only). You can turn on both. The Gemini EU models and Bearly Fast are hidden because their EU versions aren't marked zero-retention. Mistral OCR's EU version is zero-retention, so PDFs and images are still read. [Maps](https://bearly.ai/docs/manual/capabilities/research.md#maps) and [Weather](https://bearly.ai/docs/manual/capabilities/research.md#weather) keep working when an organization also turns off outside tools, with the limits above. Organization admins can set the EU rule for their managed domains in [Platform settings](https://bearly.ai/docs/platform/settings.md#eu-hosting).

## End-to-end encryption

End-to-end encryption is opt-in, applies to new chats only, and is labeled **Beta**. Turn on end-to-end encryption and your new chats are encrypted on your devices. Bearly stores and syncs only the locked copies. In those chats, your messages and titles are locked on your device, and we can't read what's saved. When our servers do a job for you, such as making an image, downloading a video or running Python, they can read those files while they work. They encrypt the files they make or fetch, with a key your device sends, before saving them to your chat.

Signing in isn't enough to open your encrypted chats. A new device needs approval from one you already use, your recovery phrase, or a passkey.

**Use it when:** a chat holds material only you should be able to open later, such as legal, medical, or personal records. Each message still goes to the model you picked, so this protects what's stored, not what the model sees.

**You need:** nothing extra on a personal account. On a managed organization, an admin must turn on **End-to-end encryption** in your policy, and **Require local encryption** must be off. On the desktop app, a version newer than 5.2.8.

### Set it up on your first device

**Using the iPhone or Android app?** The app hides **Privacy & Security** until you set up end-to-end encryption for your account. Open [Bearly in your browser](/dashboard) on your phone or use the desktop app. Sign in with the same account and follow the steps below. Then [approve the phone app](#approve-a-new-device).



1. On the web or desktop, open **Settings** → **Privacy and security**. Under **End-to-end encryption**, select **Set up end-to-end encryption** — the pane reads "Your chats are already encrypted. Keep the keys to end-to-end encrypted chats on devices you approve." You can also start from **Set up end-to-end encryption** under the new-chat composer.
2. Under **Name this device**, keep or edit the suggested name, such as "Bearly on iPhone" — you'll see this name when approving devices later. Select **Continue**.
3. **Save your recovery phrase**: Bearly shows 24 words. Use **Copy** or **Download** (some phones show **Save**), or take a screenshot on a phone or a photo of the screen on a computer, and keep one copy somewhere other than this device.
4. Check "I saved my recovery phrase. If I lose it and every approved device, Bearly can't recover my encrypted chats." and select **Continue**.
5. Leave **Encrypt all new chats with this key** on — "Existing chats stay as they are." Optional: select **Store a passkey in my keychain** where offered. Then select **Done**.



> **Danger — Save your recovery phrase**
> Lose every device and your recovery phrase, and nobody can recover your encrypted chats, including Bearly. Keep the phrase somewhere safe and separate from your devices, or also store a passkey.


### Choose encryption for each new chat

In a browser or the desktop app, open a new chat after setup. Look for the lock beside the project picker. Orange and closed means "End-to-end encrypted". Gray and open means "Standard encryption". Select the lock to see how the chat is set up: the dialog says "This chat is end-to-end encrypted" or "This chat uses standard encryption".

- **Keep end-to-end** or **Keep standard** closes the dialog without changing anything.
- **Switch to standard encryption** or **Encrypt this chat end-to-end** changes only this draft.
- **Encrypt new chats end-to-end** turns your default for new chats on or off, on all your devices, without changing the draft you're writing. It appears only on a device you've approved.
- While the draft has attachments, you can't change its encryption: "Remove the attachments to change how this chat is encrypted."
- On a device that can't encrypt yet, the dialog reads "This chat will be end-to-end encrypted" with **Approve this device** (or **Finish setup**) and **Use standard instead**.

Encryption never holds up a new chat. On a device you haven't approved yet, new chats use standard encryption. If your encryption settings don't load within a few seconds, the new chat uses standard encryption and a line under the composer reads "This chat uses standard encryption." with **Turn on end-to-end encryption**. A draft waits only when you chose end-to-end encryption on a device that can't encrypt yet: the line reads "Approve this device to send this chat end-to-end encrypted." (or "Finish setup to send this chat end-to-end encrypted." if setup isn't done), and **Use standard encryption** switches the draft back without asking.

If your organization requires device-only encryption, the lock is yellow, reads "Local key encryption", and can't be changed.

Encryption never stops you starting a chat. One quiet line under the new-chat composer says how the chat will be encrypted:

- On a device that isn't approved yet, new chats use standard encryption, and the line reads "Encrypted chats are locked on this device" with **Approve**.
- If you switch a draft to end-to-end encryption on a device that can't encrypt yet, the line reads "Approve this device to send this chat end-to-end encrypted." with **Use standard encryption**, and the send button reads **Approve this device to send** until you approve the device or switch the draft back.
- If Bearly can't check your encryption settings in time, the chat starts with standard encryption: "This chat uses standard encryption." with **Turn on end-to-end encryption**.

### Approve a new device

Each browser and app needs its own approval, even on the same device.

**iPhone and Android apps**



1. Open the app and sign in to the same account you used for setup.
2. Go to **Settings** → **Privacy & Security**. Tap **Approve From Another Device**. If the app asks how you want to open your encrypted chats, choose **Approve From Another Device** again.
3. In the browser or desktop app you used for setup, open **Settings** → **Privacy and security** → **Approve a device**. Choose your phone and enter the **Verification code** shown in the phone app.



You can also choose **Use Recovery Phrase** in the phone app. Never send your recovery phrase to anyone, including support.

If you left **Encrypt all new chats with this key** on during setup, wait for the app to confirm it can open your encrypted chats before starting a new chat. Existing chats keep their original encryption.

**Web and desktop.** To approve a new browser or desktop app, follow these steps.



1. Sign in on the new device, open **Settings** → **Privacy and security**, and select **Approve this device**. Name the device and select **Ask another device to approve** — it shows a **Verification code** and waits.
2. On a device you already approved, open **Settings** → **Privacy and security** and, beside **Approved devices**, select **Approve a device**, then choose the new device by name.
3. Enter the verification code shown on the new device, then approve — the new device can now open your encrypted chats.



From an approved phone, you can instead open "Using an approved phone? Scan instead" on the new device and scan the code with Bearly's scanner (**Approve a device** → **Scan QR code**), not the phone's Camera app. Requests expire after 10 minutes, and **Request another approval code** starts a new one. Without an approved device, choose **Use my recovery phrase instead** and select **Unlock this device**, or use **Unlock with my keychain** if you saved a passkey.

### Manage devices and recovery

Once this device is unlocked, the pane shows:

- **Approved devices**: "These devices can open your encrypted chats and approve another device." **Remove** asks first and explains the result. Removing your only device means "You'll need your recovery phrase to get back in." Removing this device locks your encrypted chats here until another device approves it or you use your recovery phrase. Anything a removed device already downloaded stays on it.
- **Recovery**: until you save a passkey, a **Passkey** row offers **Store a passkey in my keychain** ("Use your device keychain to unlock Bearly on a replacement device.") where your device supports it. Once saved, the passkey is listed with **Remove**. **Recovery phrase** has **Replace recovery phrase** ("Creates a new recovery phrase. The previous phrase or key stops working.").

### What changes in an encrypted chat

- Memories are off. The setup screen says so.
- The chat can't search documents, and **Always search documents** has no effect. Reading a specific file still works.
- The chat doesn't appear in **Search chats and files**.
- Each file you attach can be up to 100 MB; standard chats take up to 1 GB. A larger file isn't attached, and its chip shows "Encrypted chats take files up to 100 MB. Use a standard chat for files up to 1 GB."
- The AI in a regular chat can't list, read, rename, move, or delete your encrypted chats.
- When you send a prompt, "Bearly's execution service, the selected AI provider and tools still receive what they need."
- A routine made from an encrypted chat keeps its instructions and results in standard storage. Its runs don't wait for encryption: a device that isn't approved still runs its routines, because a routine's chat uses standard encryption and can't reach your encrypted chats. If a routine texts you each result, the routine editor notes that the text summary leaves end-to-end encryption.
- Publishing a Page asks you to confirm that Bearly will store a readable copy of only the published Page, its preview, and any file you include. The chat stays encrypted.
- On a device that isn't approved, encrypted chats appear as "Encrypted chat" placeholders with a lock, and the top of the sidebar shows **Encrypted chats locked** with **Approve**.

**Limits:**

- Bearly can still see when each encrypted chat was last saved and when you last read it.
- Clearing a browser's site data removes that browser's key, so it needs approval again.
- Desktop app versions 5.2.8 and earlier can't hold a key. They stay locked and can start standard chats.
- Passkeys depend on your device's keychain, and **Store a passkey in my keychain** appears only where it works. The Mac desktop app can't save a new passkey yet—save one in Bearly on the web or on an approved phone instead, and **Unlock with my keychain** still works in the Mac desktop app on macOS 15 or later.
- If your organization later stops allowing it, setup and new encrypted chats stop, but existing ones stay available: "Your organization doesn't allow new end-to-end encrypted chats. Your existing ones stay available."

**Combines with:** [Projects](https://bearly.ai/docs/manual/projects.md), since an encrypted chat's title and project link are encrypted too, and [Routines](https://bearly.ai/docs/manual/capabilities/routines.md), with the storage note above.

## Incognito chats

An incognito chat opens only in the browser or desktop app you start it in, is answered only by models that run with zero data retention, and deletes itself 1 hour after your last message unless you change its timer. Memories, connectors, and sharing are off in it.

**Use it when:** you want to ask something without it staying in your chat history, your memories, or on your other devices.

**You need:** Pro or a higher plan, on the web (including in a browser on your phone) or in the Mac or Windows app. On Free, the incognito icon opens a preview of an incognito chat with **Upgrade to Pro**. On a team that uses policies, your admin turns on **Incognito chats** in **Policies**.



1. Select the incognito icon (**Incognito chat**) next to **New chat** at the top of the sidebar. You can also select the chat's title → **Incognito chat**, or, in the Mac desktop app, **File** → **New Incognito Chat**. There's no keyboard shortcut.
2. The chat opens as **Incognito**, with the timer at the top right showing **1 hour**. Above the composer, it lists how the chat is locked, which models answer, when it deletes itself, and which tools start off.
3. Write your message. Turn on any tools you need under the composer.



**What's stored:** like Bearly's other [end-to-end encrypted](#end-to-end-encryption) chats, an incognito chat is encrypted on your device. The difference is its key, which never leaves the device you started the chat on. In the latest Mac and Windows apps, the key is kept in the system's secure storage; on the web, in that browser's storage. Your other devices, other browsers, and other accounts don't list the chat and can't open it.

**What's only processed:** to answer you, each message goes through Bearly to the model unencrypted while the reply is written. End-to-end encryption covers the stored chat, not this step. Incognito only uses models that run with zero data retention, for images and video too, and nothing you write in it trains a model. Some providers keep a temporary cache to answer faster, never for training. Some clear it within 24 hours; others don't publish a limit. An incognito chat never falls back to a model outside zero data retention.

### The timer

Select the timer at the top right to change it. Under **Delete after last message**, choose **15 minutes**, **1 hour** (the default), **1 day**, **1 week**, or **Never**. The timer shows the time left, such as **42m** or **5h**, and the sidebar shows it beside the chat.

- The timer starts again each time you send a message and each time a reply arrives. Leaving the chat open on screen doesn't extend it.
- When the time runs out, the chat is deleted from this device and from Bearly's servers.
- **Never** keeps the chat until you delete it, with one exception: if this device goes unused for 90 days, the chat is deleted, because its key has most likely gone with the device. The menu says "Deleted if this device goes unused for 90 days".
- **Delete now**, in the same menu, deletes the chat at once.

### Tools start off

Memories, connectors, and sharing are off in incognito because they save or share what you write. Research, maps, weather, and transcribing audio or video files are off too, because they use services that keep data. Live dictation still works.

**Web**, **Images**, **Code**, **Video**, and **Read aloud** sit under the composer, and each one starts off in every incognito chat. Turning one on sends the part of your chat it needs to that service:

| Tool | What it uses |
| --- | --- |
| **Web** | A search service that keeps no record of your searches. Opening whole pages stays off. |
| **Images** | Only models that run with zero data retention. If you or Bearly name one that Incognito can't use, the image is made with one it can and the reply says why. |
| **Video** | Google's Gemini Omni only, which runs with zero data retention. Editing an existing video isn't available in incognito. |
| **Code** | Bearly's own service, not an outside company. Code it runs can reach the internet. |
| **Read aloud** | Reads replies aloud and makes sound effects, only with models that run with zero data retention |

### What changes in an incognito chat

- It's listed in the sidebar with the incognito icon and its time left, and is called **Incognito** until it has a title.
- It can't be pinned, archived, or moved into a project, and a meeting recording can't be sent to it.
- Audio and video files can't be transcribed in it. The chat says: "Audio and video can't be transcribed in incognito, because the transcription service keeps the audio for a while. Transcribe it in a regular chat." Nothing is sent.
- Signing out of Bearly on a device deletes that device's incognito chats, here and on Bearly's servers. So does clearing your browser's data, and so does changing your account email.
- If your plan drops below Pro, or your organization turns off **Incognito chats**, you can't start new ones. The ones you have stay, with their timers, until they're deleted.

**Limits:**

- Anyone using this device while it's unlocked and signed in to your account can open its incognito chats until they're deleted.
- Neither your organization's admins nor Bearly can read or recover an incognito chat. Once it's deleted, it's gone.

**Combines with:** [Zero Data Retention only](#zero-data-retention-only), which keeps your standard chats on zero-retention models, and [End-to-end encryption](#end-to-end-encryption) for chats you want to keep on all your approved devices.

## Personalization

**Settings** → **Personalization** decides what Bearly tells the model about you. Its **Use in chats** switch is off by default.

- Turn on **Use in chats** ("Include your profile context in your chats.") and fill in **Name**, **Occupation**, and **About you**. "This is shared with AI models in your conversations."
- With the switch off, nothing from your profile is added to your chats.
- A project can turn on **Disable personalization**, and then nothing from your profile is included in that project's chats.

## Memories and Web Search

**Memories** lets a chat recall earlier conversations. In **Settings** → **This chat** or **New chats**, choose **Off** or **Auto**. In the composer's sliders menu, choose **Off** or **All Chats**, or **Project Only** inside a project. Deleting a chat deletes its memory. Your organization's **Memory Recall** policy can turn Memories off for everyone.

**Web Search** set to **Off** stops a chat from searching the web on its own. Tools you start on purpose, such as Deep Research, still reach the web. Set **New chats** → **Web Search** to **Off** to make that the default. See [Chat settings](https://bearly.ai/docs/manual/chat/settings.md).

## Project passwords and Lock all data

A project password locks a project. While it's locked, each of the project's tabs asks for the password and its chats are read-only. Bearly can't recover a forgotten password, and you enter it again on each new device and after you log out. A project password is a separate lock on stored project data, not end-to-end encryption. See [Password protection](https://bearly.ai/docs/manual/projects.md).

**Settings** → **Profile** → **Lock all data** relocks every password-protected project on this device. The pane still calls them "notebooks". Select **Lock**, then confirm with **Lock All** — Bearly clears saved passwords on this device and reloads.

## Permissions: Ask first and Full access

The **Permissions** button at the foot of the composer decides whether Bearly asks before it uses tools that act outside the chat, such as local files, Computer Use, Bearly Browser, Chrome, Skill scripts, and connectors. Approval cards are answered **Once**, **This chat**, or **Always** for a kind of action, such as **Read files** or **Use connected apps**.

- **Ask first**: "Bearly asks before it acts, unless you've said yes below."
- **Full access**: "Use enabled tools without asking. This chat on this device." Turning it on asks **Enable full access?**. Organization rules, operating-system permissions, and required safety checks still apply. Full access never turns on a tool, connects an account, sends messages past a reply's limit, or spends from your plan.
- **What Bearly may do without asking** lists each kind of action as **Ask**, **This chat**, or **Always**, with single things you allowed and **Revoke**. **Ask about everything again** "Clears this chat's answers and turns Full access off. Always answers stay; change them in Settings."
- **This chat** answers stay on this device. **Always** answers apply in every chat, on every device you're signed in on; review them in **Settings** → **Permissions**.
- **Settings** → **Permissions** → **Start new chats in Full access** makes new chats on this device start in Full access. It asks **Start every new chat in Full access?** first. Existing chats and routines aren't changed. If Full access isn't available for your account or app, the switch says why.

Routines have their own Full access setting in the routine editor. On a managed organization, admins decide who may use Full access under [Agent access](https://bearly.ai/docs/manual/organizations.md). See [Permissions](https://bearly.ai/docs/manual/capabilities/permissions.md).

## Devices

**Settings** → **Devices** lists where your account is signed in: "Where your Bearly account is signed in. Sign out of any device you don't recognize." Each row shows the device, **This device** for the one you're on, an approximate location, and when it was last active, with **Sign out**.

- **Sign out all other devices** keeps this device signed in and keeps your API keys.
- **Browser extension and API keys**: "These have separate access. Remove a key to disconnect anything using it." Each key shows when it was created and last used, with **Remove**.

## Log out

**Settings** → **Profile** → **Log out**, or **Log out** in the account menu: "Bearly syncs your recent changes, then clears its data from this device. You'll need to sign in again." If some changes haven't synced, Bearly asks before discarding them. In most chats, a message you just sent counts too, until the chat has saved it. Logging out also ends the session on Bearly's side. Other Bearly tabs and windows open in the same browser go to the sign-in page too. Logging out also deletes this device's [incognito chats](#incognito-chats).

## Change your account email

Use this only when you're losing access to your current email, for example when you leave a job. Bearly support finishes the change, usually within one business day.

**You need:** to make someone else a team admin, or close the team, if you administer one; to cancel an App Store subscription in your iPhone's Settings; and to cancel any pending account deletion. The dialog says which applies before you start. The new email can't already have a Bearly account or belong to an organization that manages its Bearly accounts.



1. Open **Settings** → **Profile** and, beside **Change email**, select **Change**.
2. Enter the **New email** and read what happens when the change is done, then check **I understand this can't be undone.** and select **Send codes**.
3. Enter the six-digit code sent to each address, then select **Submit request**.
4. Don't sign in with the new email until Bearly emails both addresses that the change is done.



When the change is done:

- Every device signs out, and your [incognito chats](#incognito-chats) are deleted.
- A paid plan is canceled right away, with no refund for the rest of the billing period. Subscribe again from the new email to keep paid features.
- Usage history, credits, and receipts stay with the old email.
- You leave every team you're in and lose access to projects other people share with you. Projects you shared with other people stay with the old email; the dialog lists them. To keep one, ask a collaborator to share it with your new email afterward.

To stop a request, open **Change email** again and select **Cancel request**. Once support has started the change, contact support instead.

## Delete your account

**You need:** to transfer or close any organizations you administer, and to transfer ownership or remove collaborators from shared work. Bearly blocks the request until you do.



1. Open **Settings** and select **Profile** under **Account**. Select **Delete** beside **Delete account** to see what's deleted and what's kept.
2. Review the subscription note. A web subscription is canceled when the deletion runs, so cancel first if it could renew in the next 24 hours. An App Store subscription isn't canceled, and unused time and credits aren't refunded. **Manage subscription** helps you cancel.
3. Select **Email verification code** — while the code is on its way, **Before you go** asks why you're deleting your account. Answering is optional: pick a reason or write a note and select **Continue**, or select **Skip**. Bearly stores only your answer, without your email or account, and it has no effect on the deletion. Anything you write in the note is kept as written.
4. Enter the six-digit **Verification code** and your full **Account email**, then select **Schedule account deletion**. If the email doesn't match, the field says "Type the complete account email to confirm deletion." Editing either field clears an earlier error.
5. Save the **Deletion receipt** and scheduled time — Bearly also emails the schedule to your account address.



| Deleted | Kept as restricted records |
| --- | --- |
| Chats, projects, documents, and generated files | Invoices, payment and subscription records |
| Settings, saved prompts, phone profile, and team membership | Usage and transaction totals needed for reconciliation |
| API keys, extension credentials, and Bearly sessions | Required fraud, dispute, consent, tax, and legal records |

Deletion runs 24 hours after you verify. You can keep using Bearly until then.

To check the scheduled date and time, open **Settings** and select **Profile** under **Account**. In the **Account deletion scheduled** notice, select **Cancel deletion** while it's available. The notice changes to **Account deletion canceled** when you succeed. You can also select **Delete** again and use **Cancel scheduled deletion** in the dialog.

Cancellation closes when Bearly sends the final reminder, about one hour before deletion. The notice still shows the scheduled date and time.

## Phone and SMS

**Settings** → **Phone and SMS** manages text messages. Set it up with a US or Canadian mobile number for verification codes and notifications. Once verified, the pane offers **Send test text**, **Change number**, **Turn off text messages** ("Stops codes and notifications. Same as replying STOP."), and **Remove phone number** ("Deletes the number from your Bearly account."). The pane appears when your organization's **Text messages** policy allows it. See [Email and text](https://bearly.ai/docs/manual/capabilities/email-and-text.md).

## Send a chat to support

**Send to support** gives Bearly's support team a copy of one chat, with technical details about what went wrong, so they can see exactly what happened. Nothing is sent until you confirm twice.

**Use it when:** an answer failed or Bearly did something wrong, and you want support to look at that chat.

**You need:** a standard chat that only you are in, on the web, in the desktop app, or in the iPhone or Android app. The option doesn't appear when you [can't send a chat](#who-cant-send-a-chat).

- **Web and desktop app:** select the chat's title → **Send to support**. When Bearly fails to finish an answer, **Send to support** appears under the error in place of **Get help**, next to **Retry** when it's offered.
- **iPhone and Android:** open the chat's **⋯** menu → **Send to support**, just above **Delete**. When Bearly fails to finish the latest answer, **Send to support** also appears under the error.

It isn't offered under errors that aren't Bearly failing, such as a lost connection, a plan limit, or a model declining to answer.



1. Open **Send to support**. It says "Bearly’s support team will be able to read this chat." and lists what's sent and what isn't.
2. Optionally, describe the problem in **What went wrong? (optional)**, up to 4,000 characters.
3. If the chat has files support can open, you can turn on **Include _N_ files from this chat**. It starts off each time. Only images, PDFs, and plain text go, up to 10 files and 25 MB together. Bearly leaves out any other file and sends the chat without it.
4. Select **Continue**. "Send this chat to Bearly?" asks you to confirm: "Support will be able to read all of it. You can’t unsend it."
5. Select **Send Chat**.



**What you get:** **Sent to Bearly support**, with a **Reference** such as `BR-7K4Q2M` and a button to copy it, and "We’ll reply to _your email_." Support answers by email at your account address. Quote the reference if you write to support@bearly.ai about the same problem.

### What's sent

| What we send | What we don't send |
| --- | --- |
| Your messages and Bearly’s replies | Your other chats |
| The steps Bearly took, with errors and timings | Saved memories |
| Your account email, app version, and operating system (phone model in the phone apps) | Your Bearly sign-in |
| Your note and any files you chose | |

The chat goes as written. If you typed a password or other secret into it, it goes too, so don't send that chat. Support may use AI tools to look into the problem.

Bearly deletes the copy after 30 days, or sooner if you delete your account. Deleting the chat doesn't delete the copy. Your note stays with Bearly's support email.

### Who can't send a chat

**Send to support** doesn't appear, or the send is refused, for:

- End-to-end encrypted chats, including incognito chats, and chats locked to one device.
- Chats shared with other people, and chats in a project other people can open.
- Accounts whose organization requires **EU-hosted models only** or **Zero Data Retention only**, and accounts with their own **EU-hosted models only** switch on. Your own **Zero Data Retention only** switch doesn't stop you.
- Members of an organization whose policy turns off **Send chats to support**. In a managed organization it [follows the policy's new-feature default](https://bearly.ai/docs/manual/organizations.md#privacy--security). Accounts on a team or a company domain that doesn't manage them with a policy can't send.

**Limits:** 5 chats an hour and 20 a day. Offline, the sheet says "You’re offline. Connect to send this chat." and **Continue** is off; nothing waits to send later. If Bearly can't tell whether the chat arrived, it shows **Couldn’t confirm this was sent** ("Trying again won’t send it twice.") with **Try Again**. On the web, **Couldn’t send this chat** ("Sending to support isn’t available right now.") means this chat can't be sent.

## What organization admins can see

Organization admins manage members, groups, policies, and billing. Being an admin doesn't let them open anyone's chats.

| What | Can an organization admin see it? |
| --- | --- |
| Your chats, with their messages, titles, files, and memories | No, whether the chat uses standard or end-to-end encryption. The exception is a project you share with them (below). |
| A project you share with the organization or one of its groups, including its chats and files | Yes, like everyone else you shared it with. Sharing with a group reaches only that group's members. |
| The title, owners, groups, and creation date of each project shared with the organization or its groups | Yes, on **Projects**, without the project's content |
| Each member's name, email, role, policy, and spending limit | Yes, on **Members** |
| Each managed-domain member's spend and number of calls, by model and month | Yes, on **Usage**, on a managed organization. |
| Changes to members, groups, policies, settings, billing, and project access | Yes, in the **Audit log**, which they can filter and export as a CSV. It doesn't record what anyone does in chats. |
| Whether you accepted the organization's access banner, when, and on which kind of device (web, desktop, or iPhone) | Yes, under **Access banner** on **Overview**, and in the **Audit log**. |

- **Access comes from sharing, not from the admin role.** An admin sees a project only when it's shared with the organization or with a group they belong to. Admins can add themselves to a group, which gives them that group's shared projects like any other group member, and the change appears in the **Audit log**.
- **Admins can change access without reading anything.** They can remove the organization's access to a shared project, and delete a project only when it has no owners left anywhere; its chats go back to the people who started them. Policies decide which models and features you can use, and **Lock existing chats** makes members' chats open only on the device that holds their key. See [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md).
- **No admin export.** Admins have no way to export or download members' chats.
- **Group admins** manage their own group's members and policy, and on a managed organization see the group's **Usage**.

**End-to-end encrypted chats.** End-to-end encryption is optional: you choose it for each new chat, and on a managed organization an admin must allow it in your policy first. Neither your organization's admins nor Bearly can read your saved end-to-end encrypted chats. When our servers do a job for you, such as making an image, they can read those files while they work. If your organization later stops allowing it, your existing encrypted chats stay available to you. Each message you send still reaches the model that answers it. We encrypt the messages and files in standard chats at rest, and Bearly holds the keys. Their titles aren't encrypted this way. See [End-to-end encryption](#end-to-end-encryption).

**Incognito chats.** Your organization's admins and Bearly can't read or recover your [incognito chats](#incognito-chats). An admin decides with the **Incognito chats** switch in your policy whether you can start them.

## Controls only an organization admin can set

On a managed organization, admins can set these for members in a policy. The full list is in the [policy control catalog](https://bearly.ai/docs/manual/organizations.md).

- **PII Blocker** replaces email addresses, phone numbers, credit card numbers, and US Social Security numbers with "[REDACTED: _type_]" before a message is sent, and shows **Personal Information Redacted**.
- **End-to-end encryption** must be turned on before members can set up encrypted chats.
- **Incognito chats** must be turned on before members can start incognito chats. Turning it off stops new ones; members keep the ones they have until they're deleted.
- **Require local encryption** makes new chats open only on the device that created them, and blocks end-to-end encryption.
- **Lock existing chats** converts existing chats to device-only. It can't be undone.
- **File uploads** and **Memory Recall** turn off attachments and Memories.
- **Send chats to support** decides whether members can [send a chat to Bearly support](#send-a-chat-to-support).
- **Model access** limits which models members can pick, and **Agent access** decides who may use Full access.
- **Zero Data Retention only**, in the organization's settings rather than a policy, holds everyone on the managed domain to zero-retention models and locks their own switch on. See [Zero Data Retention](https://bearly.ai/docs/manual/organizations.md#zero-data-retention).

## Related

- [Settings reference](https://bearly.ai/docs/manual/settings-reference.md) — every pane and control
- [Projects](https://bearly.ai/docs/manual/projects.md) — project passwords and sharing
- [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md) — admin controls
- [How Bearly handles your chats](https://bearly.ai/docs/privacy-security.md) and [Delete your Bearly account](https://bearly.ai/docs/account/delete-account.md)
- [Privacy Policy](https://bearly.ai/privacy-policy.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Run your organization in Bearly Platform](https://bearly.ai/docs/manual/platform.md)
- [Next: Settings reference](https://bearly.ai/docs/manual/settings-reference.md)
- [Related: How Bearly handles your chats](https://bearly.ai/docs/privacy-security.md)
- [Related: Talk to Bearly: dictation, voice calls, and the live interpreter](https://bearly.ai/docs/manual/chat/voice.md)
- [Related: Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md)
- [Related: Choose and compare models](https://bearly.ai/docs/manual/chat/models.md)
