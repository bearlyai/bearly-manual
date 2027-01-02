---
title: "Run Bearly for an organization"
description: "How to create and run a Bearly organization, including managed and unmanaged organizations, where admins manage it (Bearly Platform) and what members see in Chat, every setting (Agent access, Zero Data Retention only, Microsoft Entra and provisioning, Access banner and who accepted it, Members, Groups, shared projects, Policies, Billing seats, Usage, the Audit log with filters and CSV export), the complete policy control catalog including the Bearly API and Bearly CLI switches, and what admins can and can't see."
canonical: "https://bearly.ai/docs/manual/organizations/"
markdown: "https://bearly.ai/docs/manual/organizations.md"
---

# Run Bearly for an organization

HTML: [https://bearly.ai/docs/manual/organizations/](https://bearly.ai/docs/manual/organizations/)

> How to create and run a Bearly organization, including managed and unmanaged organizations, where admins manage it (Bearly Platform) and what members see in Chat, every setting (Agent access, Zero Data Retention only, Microsoft Entra and provisioning, Access banner and who accepted it, Members, Groups, shared projects, Policies, Billing seats, Usage, the Audit log with filters and CSV export), the complete policy control catalog including the Bearly API and Bearly CLI switches, and what admins can and can't see.

An organization holds your members, groups, and policies in one place. Admins add people, share projects with the whole organization or a group, buy seats, and, on a managed organization, decide which models and features members can use. Admins can't open members' chats; see [What organization admins can see](https://bearly.ai/docs/manual/privacy-and-security.md#what-organization-admins-can-see).

> **Note — Admins manage organizations in Bearly Platform**
> Organization and group admins manage their organization at [platform.bearly.ai](https://platform.bearly.ai): account menu → **Bearly Platform**. In Chat, an organization admin's organization page shows this month's spend, members, seats, API keys, and plan, the top spenders, recent activity, whether the API and CLI are on, and an **Add member** form, with **Go to Platform** for the rest; see [Your organization's page in Bearly](https://bearly.ai/docs/manual/platform.md#your-organizations-page-in-bearly). Members who aren't admins keep the pages described here in Chat. The sections below describe each setting; [Bearly Platform](https://bearly.ai/docs/manual/platform.md) covers the pages only Platform has, such as keys, API credit, and spending limits.


## Managed and unmanaged organizations

| | Unmanaged | Managed |
| --- | --- | --- |
| Who sets it up | Anyone can create one | Bearly sets it up for your email domain after you request it with **Upgrade to Managed** |
| Members | Added by an admin. Someone whose email isn't on your organization's own domain gets an [invitation](#invitations) to accept | Added by an admin, active right away, plus people on your email domain can join automatically |
| Groups, shared projects, audit log | Yes | Yes |
| Seat billing | Yes, when offered | Yes, unless Bearly provides your plan directly |
| Policies, spending limits, usage reports | No (**Policies** shows **Managed only**) | Yes |
| Member directory, managed-domain access, access banner, member suspension | No | Yes |
| Agent access, organization-wide Zero Data Retention only, Microsoft Entra sign-in and provisioning | No | Yes |

Consumer email domains can't be managed. On a managed organization, most policy, agent access, and spending rules apply to members whose email is on the managed domain.

## Create or open an organization



1. Open the account menu at the bottom of the sidebar and select **Organizations** — Bearly opens your first organization's **Overview**, or **No organizations yet**. You can also open **Settings**, where each organization has a row under **Organizations**.
2. With no organizations, enter a name in **Organization name (min 4 chars)** and select **Create**. Otherwise select **New organization** in the settings list, enter an **Organization name** (4 to 18 characters), and select **Create organization**.
3. Bearly opens the new organization's **Overview**, where you're its admin.



While you're on an organization's pages, the settings list stays on the left: pick another organization there to switch, select a setting such as **Devices** to open it as a page beside the list, or use the back arrow (**Back to chats**) to return to your chats. Members of a managed organization who aren't its admins can't create organizations.

### Tabs and who sees them

| Tab | Who sees it |
| --- | --- |
| **Overview**, **Members**, **Groups** | Everyone in the organization |
| **Billing** | Admins, when seat billing is offered and Bearly doesn't already provide the organization's plan |
| **Usage** | Admins of a managed organization |
| **Policies**, **Projects** | Admins |
| **Audit log** | Admins |

In Bearly Platform, the same settings sit on its pages: **Projects** and **Skills** are under **Shared resources**, and the organization settings below are on **Settings**. See [Bearly Platform](https://bearly.ai/docs/manual/platform.md#pages).

## Overview

The header shows the organization's name, then its member count, its plan or **Free plan**, and its managed domain if it has one. Admins rename it from **Organization actions** (**…**) → **Rename organization** (4 to 18 characters). When the organization can buy seats, a **Billing** link ("Buy and assign seats") opens the **Billing** tab.

### Upgrade to Managed

An admin of a free, unmanaged organization can request a managed organization.



1. Select **Upgrade to Managed** at the top of the organization's pages — "Request a managed organization plan. Our team will set up billing and configure your organization."
2. Choose a **Plan**: **Pro**, **Analyst**, **Research**, or **Max**.
3. Optional: enter your email **Domain** — "Users with this email domain will automatically join your organization."
4. Select **Send Request** — the header shows **Request is being reviewed** while Bearly reviews it.



Sending the request doesn't change your plan. Bearly's team follows up to set up billing and the domain.

### Your membership

Members see **Your membership** with their **Role** and **Policy**. **Leave organization**: "You lose access to its shared chats and projects." On a managed domain you can't leave yourself: "Your membership is managed by _domain_." The last admin can't leave.

### Settings

On a managed organization, admins see a **Settings** section. In Bearly Platform, it's the **Settings** page, which also lists the organization's **Domains**:

- **Managed-domain access** (managed): how people with your domain join. **Automatically add anyone with @_domain_** (the default) or **Require an organization administrator to add each person**. Turning off automatic access doesn't remove current members, and the new rule reaches all of Bearly within ten minutes. With the second option, someone on your domain who isn't a member is told to contact an administrator.
- **Member directory** (managed): whether ordinary members can find managed-domain teammates by name or email. **All managed members** or **Disabled for members**. It never shows roles, policies, spending limits, or invite status. It affects teammate search in project sharing and the **Members** tab.
- **EU hosting** (managed): turn on **EU-hosted models only** for people on your managed domains, including admins. **Also turn off outside tools** blocks tools that use services outside the EU; Maps and Weather keep working from EU and EEA sources. See [EU hosting in organization settings](https://bearly.ai/docs/platform/settings.md#eu-hosting).
- **Delete organization**: only for a free, unmanaged organization. Select **Delete organization**, type the name in **Organization name** and **Organization name again**, then confirm. Managed organizations and organizations with a paid plan show a note to contact support instead.

## Access banner

The access banner shows members a message they must accept before they can use Bearly, for example an acceptable-use notice. It's available on managed organizations only.



1. On **Overview**, find **Access banner** and select **Configure**.
2. Turn on **Show access banner** — "Members must accept it before they can continue."
3. Fill in **Heading** (default "Before you continue", up to 120 characters), **Message (Markdown)** (required, up to 20,000 characters), and **Accept button text** (default "Accept & Continue", up to 80 characters).
4. Optional: turn on **Let members sign out** — the banner adds a **Sign out** option.
5. Choose a **Frequency**: **Session** (each time the app or browser opens), **Daily** (the default), or **Weekly**.
6. Check the **Preview**, which updates as you type, then select **Save banner** — **Discard changes** throws away unsaved edits.



**Limits:** acceptance is remembered per device and per version of the banner, so each device asks separately. Every save starts a new version and asks everyone again, even when you only change the frequency or turn the banner off and back on.

### See who accepted the banner

While the banner is on, **Who accepted version _N_** appears below it: "Counts this version only. Editing the banner starts a new version."

- A count such as "41 of 52 members" shows how many active members accepted the current version.
- **Accepted** lists each person with when they first accepted and where: **Web**, **Desktop**, or **iPhone**. Hover over the time for the full date. Android phones count as **Web**.
- **Not yet accepted** lists the active members who haven't.
- Each list shows ten people; **Show all** shows the rest.
- **Export CSV** downloads both lists with **Name**, **Email**, **Status**, **Accepted at (UTC)**, and **Device**.

A new version's list starts empty. Each person's first acceptance of a version also appears in the [Audit log](#audit-log) as "Accepted the access banner (version _N_)". If the list doesn't load, it reads "Couldn't load acceptances." with **Retry**.

**Limits:** the list counts acceptances from when it was added to Bearly. A member who accepted before then is listed the next time the banner asks them. An acceptance made while the device couldn't reach Bearly may not be listed, though the member still gets in.

## Agent access

**You need:** a managed organization and the admin role.

Agent access decides who on your managed domain may use Full access, which lets agents use enabled tools without asking for approval each time. See [Permissions](https://bearly.ai/docs/manual/capabilities/permissions.md).

- **Allow full access by default** is on unless an admin turns it off. "Applies to members on your managed domain. Each member must still enable it for each chat or routine on its device. Change individual exceptions in Members."
- **Turn off full access for everyone** opens a dialog with the number of eligible members: "Active full access stops within 60 seconds. The organization default will be off, and all individual exceptions will be removed. Members return to Ask first, and their This chat and Always answers stop applying." Confirm with **Turn off for everyone**.
- Per member: **Members** → select the member → **Full access**: **Use organization default**, **Allow full access**, or **Do not allow full access**. Changes save immediately, and the member still chooses when to turn Full access on.

A member who can't use Full access also can't answer approval cards with **This chat** or **Always**: their cards offer only **Once**, with "Your team requires asking each time." Answers they saved earlier stop applying.

Only organization admins can change these. Group admins and policies can't grant Full access, and allowing it doesn't turn on tools a policy has turned off. When a policy turns off **Work locally**, **Computer Use**, **Browser**, **Chrome extension browser**, **Skill scripts**, or **MCP Connectors**, Bearly's servers refuse Full access for that tool whichever app asks for it, with "Your organization does not allow this tool." Changes appear in the **Audit log**.

## Zero Data Retention

**You need:** the admin role, on an organization with a managed domain. Without one, Bearly Platform's **Settings** has no **Zero Data Retention** section.

Turn on **Zero Data Retention only** to hold everyone on your managed domain to AI models whose providers keep no prompts or responses. It's the organization-wide version of the [setting each person has](https://bearly.ai/docs/manual/privacy-and-security.md#zero-data-retention-only), and members can't turn it off for themselves.



1. In [Bearly Platform](https://bearly.ai/docs/manual/platform.md), open **Settings** and find **Zero Data Retention**, after **Agent access**.
2. Turn on **Zero Data Retention only** — "Members on your managed domains, admins included, can use only AI models whose providers keep no prompts or responses. Models with a Zero Data Retention version switch to it. Search, maps and other data tools keep working." "Saving…" shows until the change is saved.



Under the switch, "Not available while this is on:" lists what members lose:

- Chat models without a Zero Data Retention version. For example, on November 23, 2026, this read "Chat models: Fable 5.2, Muse Spark 1.3, Muse Ember, Gemini 4 Carbon and Gemini 4 Neon".
- "Images from Seedream 4.5, Flux 2 Pro, Flux 3.1 Fast, Qwen Image 3 Pro and Muse Image"
- "Videos from MiniMax H3, including square and 2K videos. New videos use Gemini Omni instead, in 16:9 or 9:16 at up to 1080p."
- "Gemini Flash-Lite text-to-speech"
- "Voice calls on GPT Realtime and Gemini Live. Calls use GPT-Live 1.1 with zero data retention instead, or Grok Voice 3.0 where a model list leaves out GPT-Live 1.1 or GPT 6 Luna on Azure. Grok Voice needs a paid plan and a list that allows it. Otherwise calls don't start."

**What members get:**

- **Settings** → **Privacy and security** shows **Zero Data Retention only** on and locked, with "Your organization requires this." Their own choice is kept, and applies again if you turn the switch off.
- The model picker says "Your organization allows only ZDR models · Some models hidden", with no **Change**. A chat set to a hidden model answers with an allowed one. See [Choose and compare models](https://bearly.ai/docs/manual/chat/models.md#when-models-are-hidden-or-locked).
- Images are made with zero-retention models, and the reply says why when you named another one. **GPT Image** switches to its zero-retention version, so transparent backgrounds, **Change area**, **Extend edges**, and masked edits keep working. If your policy blocks GPT Image, Bearly refuses a transparent background: "Your organization allows only Zero Data Retention models, and none of them can make a transparent background." If it also blocks **Nano Banana 3**, edits to just part of an image are refused too. See [Images, video, and audio](https://bearly.ai/docs/manual/capabilities/images-video-audio.md).
- Read aloud and Voice Studio use only the **Studio**, **OpenAI** and **AssemblyAI** voice engines.
- Voice calls run with zero data retention: on GPT-Live 1.2 if the member picked it, and on GPT-Live 1.1 otherwise. If your model list leaves out GPT-Live 1.1 or GPT 6 Luna on Azure, they use Grok Voice instead, where the member has a paid plan and the list allows it. Otherwise the call doesn't start and says your team's model settings leave no private voice. See [Voice calls](https://bearly.ai/docs/manual/chat/voice.md#voice-calls).
- Deep Research runs as Bearly's own research on zero-retention models: it starts right away, with no plan to review, no tiers, and no PDF or email. A Deep Research card made before you turned the switch on, and a routine's **Deep Research**, can't run: "Your organization allows only zero-data-retention models, and this model isn't one." A run already going finishes. See [Deep Research under Zero Data Retention only](https://bearly.ai/docs/manual/capabilities/research.md#deep-research-under-zero-data-retention-only).
- Web search, maps, and the other data tools keep working. So do dictation, meeting transcripts, and transcribing files.

**Limits:**

- It applies to members whose email is on your managed domain, admins included.
- Your policies still apply on top of it: a member sees only models that both the switch and their policy allow.
- If a member has Bearly open when you turn it on, a request to a model the switch turns off may be refused while the app refreshes the organization's settings.
- If the change can't be saved, the reason shows under the switch. If Bearly can't tell whether the switch is on, it's unavailable and reads "Zero Data Retention only is unavailable. Reload to check for an update."
- Each change appears in the **Audit log** as "Updated Zero Data Retention only", with the value before and after.

## Microsoft Entra and provisioning

**You need:** a managed organization and the admin role. The section reads "Set up Microsoft sign-in and optional user and group provisioning for this organization."

### Microsoft sign-in



1. Select **Setup Microsoft Entra** (or **Manage Microsoft Entra**).
2. **Configure sign-in**: copy the **Directory tenant ID** from the Microsoft Entra admin center and paste it in. Turn on **Allow Microsoft sign-in**, then select **Save and continue**. Signing in with an emailed code stays available as a recovery option.
3. **Grant admin consent**: select **Connect Microsoft** and sign in as a Microsoft tenant administrator to approve Bearly — the sign-in opens in your system browser, which supports smart cards and Conditional Access.
4. **Test sign-in** with an account whose email ends in your managed domain.



You only provide the tenant ID, never an application secret. Microsoft sign-in works only for a verified email that exactly matches the managed domain. The card shows **Enabled** once it's set up. Members then sign in with **Continue with Microsoft** on the sign-in screen. On iPhone, the native app on iOS 26 or later also offers **Continue with Microsoft** when Microsoft sign-in is enabled. The earlier web-based iOS app uses an emailed code only.

For one-click access from your intranet, SharePoint page, or Microsoft app tile, link to `https://bearly.ai/dashboard/sign-in/microsoft`. A member already signed in to Microsoft lands in Bearly without choosing an account, and someone already signed in to Bearly goes straight to the app. Microsoft doesn't let you change the address of the Bearly app it added to your tenant, so add a **Linked** app pointing at this link and hide the original; the [Microsoft Entra guide](https://bearly.ai/docs/platform/microsoft-entra.md#open-bearly-in-one-click-from-your-portal) has the steps.

### User and group provisioning

The provisioning card ("Sync assigned Microsoft Entra users and groups. Bearly administrators keep control of roles and policies.") shows **Configured** and **SCIM 2.0** once set up.



1. Select **Set up provisioning** — Bearly shows the **Tenant URL** to copy.
2. Select **Generate token** — the secret token is shown once. "Copy it now. Bearly will not show it again."
3. In your provisioning app, map Entra object IDs to externalId and userPrincipalName to userName, and leave roles and policies unmapped.



**Rotate token** replaces the token. **Disable** stops updates: "Existing people and groups stay in Bearly, but Microsoft can no longer update them." Deprovisioning a person suspends their membership. Synced groups show **Synced** and are changed in your identity provider.

## Members

Ordinary members see a **Member directory** search ("Find a teammate by name or email.") when the directory is on, or "Member lookup is turned off by an organization admin."

Admins see **Members** as a list with each person's role, policy, and badges such as **Admin**, **Invited**, or **Suspended**, plus **Search members**, **Load more**, **Add member**, and **Bulk add members**.

### Add a member



1. Select **Add member** and enter a **Name** and **Email**.
2. Turn on **Organization admin** only for someone who needs full management permissions.
3. For an email on your managed domain, pick a **Policy** (the default policy is preselected) and, optionally, a **Limit** that overrides the policy's spending limit.
4. Select **Add Member** to add the person right away. If you see **Send invitation** instead, select it to invite them.



If the email already belongs to a member, Bearly says "A member with this email already exists."

### Invitations

You can add people directly if their email matches your organization's managed or verified domain. If Bearly set up a managed domain for your organization, you can only add people on that domain.

Otherwise, people whose addresses fall outside your organization's verified domains get an invitation. They become members only when they accept. Until then, they can't use a seat or appear in the member list.

**What admins see:** **Invitations** ("They become members when they accept.") below the member list on **Members**, with each address, an **Admin** badge for admin invitations, and "Invited _date_". Select **Cancel** to withdraw a pending invitation; you can invite the address again right away. When someone declines, their row shows **Declined** and "You can invite them again _date_". Bearly waits 30 days after a decline before the organization can invite that address again, and after a second decline it can't invite them again ("You can't invite them again"). Each admin can send up to 50 invitations a day across all their organizations, or 500 from an organization that pays for seats or has a plan from Bearly.

**What the invited person sees:**



1. Look for the invitation on the **Organizations** page in Bearly. You may also get an email titled "You're invited to an organization on Bearly". Select **View invitation** in the email to open that page. If an admin cancels and invites you again within 24 hours, check Bearly for the new invitation. You won't get a second email from that organization during that time.
2. When Bearly opens, a dialog asks **Join _organization_?** with what joining means: "If you join, its members can see your name and email address and share chats and projects with you. Your own chats stay private. You can leave at any time." An admin invitation adds that they could manage its members, billing, and settings. Several invitations show as a list, each with **Decline** and **Join**. On the web, the dialog can still appear when you reconnect if a connection problem interrupted the first check.
3. Select **Join organization** (or **Join**) to become a member, or **Decline**. Closing the dialog answers nothing: the invitations stay at the top of the **Organizations** page under **Invitations** ("You're only added to the ones you join. You can leave at any time.").



If the organization cancelled the invitation, closed, or can no longer add that person, answering says why, for example "This invitation is no longer open." Someone who doesn't recognize an invitation can decline it or ignore the email; nothing changes until they join. After joining, they can leave from [Your membership](#your-membership).

### Bulk add members

Select **Bulk add members**, then **Select CSV File** under **Upload CSV File**. The file needs two columns, name and email, in either order, and a header row is detected automatically. **Ready to Add Members** shows who will be added, who already exists, and the current count. On a managed organization, pick a **Policy** for everyone in the file (the default policy is preselected). It's saved on each new member, so changing the default policy later doesn't change them; **No Policy** leaves them on the organization's default.

**Sync Mode** ("Remove members not in CSV") treats the file as the full roster and lists members who will be removed. The button changes to **Add _N_ Members**, **Add _N_ & Remove _N_**, or **Remove _N_ Members**. Results show Added, Removed, Skipped, and Errors, plus **Invited** when some addresses got an [invitation](#invitations) instead. An address that declined an invitation from your organization is listed under Errors: "They declined an invitation from this organization, so it can't invite them again yet." On a managed organization, every email must use the managed domain.

### Edit or remove a member

Select a member's row to open their settings in a drawer at the side of the page:

| Setting | What it does |
| --- | --- |
| **Name** | Display name. **Email** is read-only. |
| **Organization admin** | "Full management permissions across the organization." |
| **Account access** (managed) | Turn off to suspend: "Suspension blocks Bearly immediately and keeps the membership for recovery." Turn on to [restore them](https://bearly.ai/docs/platform/members.md#restore-a-member) |
| **Individual policy** (managed) | "Overrides group and organization policies for this member." **Use group or organization policy** clears it. |
| **Full access** (managed) | The member's [Agent access](#agent-access) exception |
| **Individual monthly spend limit** (managed) | "Overrides the policy's spend limit for this member. Leave blank to use the policy limit." |

Rows show **Admin** and **Suspended** badges, the member's effective policy and where it comes from, their spending limit, and **Full access allowed** when it applies; on narrow screens some of these are hidden. **Remove**, at the bottom of the panel, asks you to confirm **Remove Member** and can't be undone. Bearly won't remove or demote the last active admin.

> **Caution — Removing someone on an auto-join domain**
> If your organization adds everyone on the domain automatically, a removed member joins again the next time they use Bearly. To block access, turn off **Account access** to suspend them instead.


## Groups

Groups split an organization into departments or teams, each with its own members, policy, and shared projects. **Groups** reads "Manage membership, policies, and shared projects for each group." Admins create one with **Add group**.

- **Members**: "Membership grants access to projects shared with this group." Organization admins search "Find an organization member to add…". Group admins type an existing member's exact email. Each member's ⋯ menu has **Make group admin** or **Remove admin role** (organization admins only) and **Remove from group**. Members marked **Synced** can't be removed by hand.
- **Policy and settings**: **Policy** (organization default or a policy from your list), **Priority**, and **Active** ("Inactive groups do not grant policy or project access."). A group admin can customize an assigned policy, which makes a copy for that group, but can't change its spending limit. Group policies apply only on a managed organization; on an unmanaged one the policy controls are replaced by **Managed only**. Leaving the editor with unsaved changes asks "Discard unsaved policy changes?" with **Keep editing**.
- **Usage** (managed): the organization's usage report, limited to the group. It isn't a bill.
- **Shared projects**: "Projects shared with this group that you can access. Project owners manage sharing in project settings."

Members who don't manage a group see only its **Shared projects**. Deleting a group removes the access it granted right away. Organization-wide and individual access stay.

## Projects

The **Projects** tab lists every project shared with the whole organization or one of its groups, with its audience, owners, and creation date.

- **Remove organization access** (in the project's ⋯ menu) takes away the organization's and its groups' access. People the owner shared with directly keep access, and chats people started in the project stay in their chat lists.
- **Delete project** appears in the same menu only when the project has no owners left anywhere. While any owner remains—even outside the organization—only **Remove organization access** is offered. When deleted, its chats move back to the people who started them.

Both actions appear in the **Audit log**. Admins see project titles, owners, and sharing here, not project content. To share a project, its owner uses the project's **Sharing** tab. See [Projects](https://bearly.ai/docs/manual/projects.md).

## Policies

**You need:** a managed organization. On an unmanaged one, the tab shows **Managed only**; request one with **Upgrade to Managed** at the top of the page.

**Policies** reads "Control what members can reach. The default policy applies to every new member." Each row says "Default for new members" or "Custom policy", "New features: On" or "Off", and its monthly limit or **No limit**. **Add policy** creates one. **Disable new features by default**, confirmed with **Disable by default**, switches every policy so features added later start off. Current access doesn't change.

### The policy editor

| Section | Controls |
| --- | --- |
| **Policy** | **Policy name** (4 to 18 characters). **Monthly spend limit** in USD per month: "Applies per managed-domain member. Leave blank to use the plan allowance." A limit below $0.01 is refused with "A spend limit must be at least $0.01. Leave it blank to use the plan allowance." On organizations whose plan Bearly provides directly (not seat-billed or invoiced), limits can't be raised above the organization's monthly allowance ceiling ("Monthly spend limit can't exceed this organization's $_ceiling_/month ceiling."); existing higher limits show a notice and can still be saved without raising them. On an organization without a paid plan, a spending limit can lower a member's allowance but never raises it above their own plan. |
| **Chat defaults** | **Enable chat defaults** sets **Model**, **Instructions**, **Language**, and **Temperature** for members' chats outside projects. Select the lock beside a field to lock it ("Members can't change this") or unlock it ("Members can change this"). When off: "Chat defaults are off. Members use their own model, instructions, language, and temperature." |
| **Models** | **Model access**: **Off**, **Allow-list**, or **Deny-list**. Search **Filter models** by model, provider, family, or ZDR to narrow both **Available models** and **Allowed models** or **Denied models**, and move entries between the lists. "A provider or model family also covers versions released later." An allow-list can't be empty. **Export CSV** below the lists downloads every model with its ID, maker, ZDR status, and whether it's allowed or denied, including unsaved edits. **Copy to other policies** lists the organization's other policies with their current model access; the ones you pick get this policy's saved model access and its image, video and speech models ("Their current model settings are replaced; nothing else changes."). Save model edits first: until then it says "Save your model changes to copy them." It isn't offered in a group's policy. |
| **Image, video and speech models** | A switch for each company that can receive these requests. "A provider you turn off gets nothing from members on this policy, including models it adds later." **Show models** has a switch for each model. **Replicate** starts off in new policies. A model that **Model access** blocks says "Blocked by Model access above." |
| **Feature access** | **New feature default**: **Enabled by default** ("Features added later are available automatically.") or **Disabled by default** ("Features added later must be enabled here."), then the feature switches in the catalog below |
| **Skills** extras | **Policy Skills**: "Skills available in free chats for users on this policy. Project skills add to these." |
| **Code & Automation** extras | **Team MCP servers**: "Servers added here appear automatically for members on this policy. Members provide their own authentication values." **Add server** takes an HTTPS address or an npm package. |
| **Access** extras | **Remote modules**: **Add module** with an endpoint, module name, and secret key |

**Summarize policy** writes a plain-language **AI policy summary**, and **Email me a copy** sends it to you. The footer has **Make default** ("Everyone who joins the organization from now on gets this policy."), **Delete**, **Unsaved changes** with the sections you changed, **Cancel**, and **Save**.

### Which policy applies

1. A member's **Individual policy**, if set.
2. Otherwise, the highest-priority active group policy among their groups. If two top groups have the same priority, the member's row reports that the effective policy couldn't be resolved, and access fails closed.
3. Otherwise, the organization's default policy.

A member's **Individual monthly spend limit** beats the policy's limit. When a member reaches it, chat continues on **Bearly Fast** only until the limit resets. See [After paid credits run out](https://bearly.ai/docs/manual/plans-and-credits.md).

**Model access** also covers image, video, text-to-speech, and transcription models. A deny-list applies to them, and a provider group in it covers the media models that provider serves. An allow-list limits one of those tools only when it names one of its models, so an allow-list of chat models leaves images, video, speech, and transcription available. When the default voice engine isn't allowed, Read aloud and Voice Studio use the first allowed one; when none is, they say "Your organization's model policy doesn't allow any speech model, so audio can't be created."

**Voice calls follow the model list too.** The list has no voice models to pick, so calls go by which companies' services it allows:

- **The list leaves out OpenAI:** calls never run on OpenAI. An allow-list does this when nothing on it is served by OpenAI, and a deny-list when it includes **All models served by OpenAI**.
- **To keep voice working without OpenAI:** allow **All models served by Azure AI Foundry**, or at least **GPT 6 Luna (Azure)**, which writes the answers on a call. Without it, members' calls use Grok Voice, which needs a paid plan and a list that allows it, or don't start.
- **The list allows any OpenAI model:** calls can run on Azure or OpenAI, unless **Zero Data Retention only** is on.

To turn voice calls off entirely, use the **Voice** switch.

**Image, video and speech models** works alongside **Model access**, in any of its modes: a model has to be allowed by both. It covers images, video, text to speech, transcription, and dictation, but not live voice. A request for a model that's off is refused with "Your organization turned this model off. Choose another one, or ask an admin." In chats, Bearly picks a model that's on instead. New organizations and new policies start with **Replicate**, **Best Pick**, and **People Search** off, and the editor says why beside each one. Policies made before this setting keep everything on until an admin changes them.

Model access, **Image, video and speech models**, spending limits, **Bearly API**, and **Bearly CLI** are enforced by Bearly's servers. So are the switches for **Web**, **Chat web search**, **Hotel search**, **Image search**, **Deep Research**, **Scholar**, **Best Pick**, **X (Twitter)**, **SEO Data**, **Domain research**, **Maps**, **Weather**, **People Search** and its contact routes and public records, **Images**, **Video**, **Voice**, **Dictation**, **Cloud dictation**, **Transcription**, **Text to speech**, and **Meetings**. Those hold for every request from a managed-domain member: in the app, in scripts that use the Bearly AI Models skill, and in calls made with an API key. A request for a feature that's off is refused before it runs or is charged, with one sentence such as "Your team's policy turns off image generation." Bearly's servers also enforce **Live interpreter**, **Sharing**, **Public links**, **Share with people and teams**, **End-to-end encryption**, **Incognito chats**, **Require local encryption**, and **Routines** and **Browser in Routines** for Full access. The remaining switches are enforced in the Bearly app.

Where two switches use the same service, the servers allow it while either one is on. Transcribing audio stays available to scripts while **Transcription**, **Meetings**, or **Dictation** with **Cloud dictation** is on, so to stop it everywhere, turn all of them off. Live voice and transcription sessions stay available while **Voice** or any of those is on. **People Search** keeps web search, page reads, and X reads working for its briefs, **Weather** keeps finding a location working for its forecasts, **Best Pick** keeps image search open when **Web** and **Chat web search** are on, and **Chat web search** keeps Scholar search open when **Web** is on. Until you set **Hotel search**, **People Search** also keeps hotel search open to scripts, even with **Web** off.

## Policy control catalog

**Starts** tells you a control's value in a new policy. "Follows default" means it's on when **New feature default** is **Enabled by default** and off when it's **Disabled by default**. "Off" controls stay off until you turn them on, in either mode. A switch is grayed out while a control it needs is off. Some organizations see a few more controls than are listed here.

### Web & Research

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Web** | Allow members to use web tools in chat. | Web search, image search, reading web pages, Deep Research, Scholar, YouTube, Best Pick, company filings and economic data, property, sanctions, and package lookups, and everyday lookups. Also hotel search, until you set **Hotel search** | — | Follows default |
| **Chat web search** | Allow web search inside chats. | Web search in chat. Reading a web page still works with it off. Image search, Deep Research, Best Pick, Scholar's academic web search, and YouTube's Find and Check claims depend on it | — | Follows default |
| **Hotel search** | Allow chats to find hotels and their nightly prices. | Hotel search in chat. Once you set it, it decides by itself, whatever the other switches say | — | On while **Web** and either **Chat web search** or **People Search** are on, until you set it |
| **Image search** | Allow chats to find and display images from the public web. | Image results in chat | Web, Chat web search | Follows default |
| **Deep Research** | Allow members to run Deep Research. | Long-form research reports (also needs the Analyst plan) | Web, Chat web search | Follows default |
| **Scholar** | Allow chats to search academic papers and cite passages from them. | Academic paper search | Web | Follows default |
| **YouTube** | Allow chats to watch, summarize and cut YouTube videos. Finding what a video names and checking its figures also need Chat web search. | YouTube video tools | Web | Follows default |
| **Best Pick** | Allow chats to research products and recommend one to buy. Needs Chat web search. | Product research (also needs Pro) | Web, Chat web search | Off in new policies; follows default in older ones |
| **X (Twitter)** | Allow chats and Routines to read public posts on X. | Reading public X posts | — | Follows default |
| **SEO Data** | Allow chats to research keywords, sites, backlinks, and page performance. | SEO research tools | — | Follows default |
| **Domain research** | Allow chats to suggest domain names and check whether a domain is available to register. | Domain ideas and availability checks | — | Follows default |
| **Maps** | Allow chats to search places, read place details, and calculate routes. | Place search and routes | — | Follows default |
| **Weather** | Allow chats to read weather, public alerts, air quality, and pollen data. | Weather data | — | Follows default |
| **People Search** | Allow members to identify a person and build a brief from public sources. | Person briefs (also needs Analyst) | — | Off in new policies; follows default in older ones |
| **People Search contact routes** | Allow People Search to look up and show a person's email and other contact details. | Contact details in People Search | People Search | Follows default |
| **People Search public records** | Allow the On the record section to check court filings, registries, and other public records. | The On the record section | People Search | Follows default |

### Media & Creativity

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Charts** | Allow chats to create KPI, bar, and line views from prepared CSV assets. | Charts in chat | — | Follows default |
| **Images** | Allow members to generate and edit images. | Image generation and editing | — | Follows default |
| **Video** | Allow members to generate videos. | Video generation | — | Follows default |
| **Voice** | Allow members to start voice calls. | Voice calls, the **Voice** pane in Settings, and the live interpreter | — | Follows default |
| **Dictation** | Allow members to dictate into Bearly. | Dictation and the **Dictation** pane in Settings | — | Follows default |
| **Cloud dictation** | Allow members to send microphone audio to Bearly's cloud transcription provider. | Cloud transcription of dictated audio | Dictation | Follows default |
| **Transcription** | Allow members to transcribe audio and video. | Transcribing files | — | Follows default |
| **Text to speech** | Allow members to create spoken audio from text. | Spoken audio | — | Follows default |
| **Live interpreter** | Allow members to interpret spoken conversations between two languages. | The [live interpreter](https://bearly.ai/docs/manual/chat/voice.md#live-interpreter) | Voice | Follows default |

### Code & Automation

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Run Python** | Allow members to run Python in Bearly's cloud interpreter. | Running code in the cloud | — | Follows default |
| **Code Mode** | Let members choose Code Mode, where Bearly writes code that runs many tool calls at once. | **Execution Mode** in the sliders menu. Off: it shows **Classic** with a lock, and every chat uses Classic | — | On |
| **Work locally** | Allow members to use local shell, file-reading, writing, and editing tools. | Local files and commands in the desktop app | — | Follows default |
| **Computer Use** | Allow members to let Bearly inspect and control local desktop apps. | Computer Use in the desktop app | — | Follows default |
| **Browser** | Allow members to use the isolated Bearly Browser. | Bearly Browser in the desktop app | — | Follows default |
| **Overnight desktop updates** | Let the desktop app restart overnight to install an update it has already downloaded. Turn off if your IT manages Bearly updates. | Shown only in the organization's default policy, and applies to everyone whose email address is on your organization's domain, whatever policy they're on. On: starting with desktop 5.2.16, a Mac desktop app nobody has used for an hour may restart between 1 and 5 AM to install an update it already downloaded ([Updates](https://bearly.ai/docs/manual/get-bearly.md#updates)). Off: it waits for the person to select **Update** | — | On |
| **Chrome extension browser** | Allow members to let Bearly inspect and control their regular Chrome profile. | Chrome control. The desktop **Chrome extension** pane shows **Disabled by your workspace** when off. | — | Follows default |
| **MCP Connectors** | Allow members to connect external MCP services. | Connectors and the **Connectors** pane | — | Follows default |
| **Personal MCP servers** | Allow members to add and use their own custom HTTPS and npm MCP servers. | Members' own custom servers | MCP Connectors | On |
| **Email notifications** | Allow Bearly to send requested email notifications to the member. | Emails Bearly sends to the member when asked | — | Follows default |
| **Text messages** | Allow members to add a phone number and receive Bearly text messages. | Text messages and the **Phone and SMS** pane | — | Follows default |
| **Routines** | Allow members to run scheduled prompts. | Routines (also needs Pro) | — | Follows default |
| **Browser in Routines** | Allow members to let Routines use Bearly Browser on the sites they approve, without asking first. | Browser use in scheduled runs | Routines | Follows default |
| **Chat management** | Allow chats to list, read, create, rename, move, and delete chats. | The AI organizing chats for the member, and reading their plan and available models | — | Follows default |

### Collaboration

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Screen Share** | Allow members to share a screen or window with their agent. | Screen sharing into a chat | File uploads | Follows default |
| **Council** | Allow members to ask multiple models in parallel. | Council (also needs Pro) | — | Follows default |
| **Meetings** | Allow members to record meetings and create live transcripts. | Meeting recording and live transcripts | — | Follows default |
| **Sharing** | Allow members to publish Pages to a bearly.sh link. Turning this off doesn't close Pages already published; their publisher can still unpublish them. | Publishing Pages | — | Follows default |
| **Public links** | Allow anyone with a Page link to open it without signing in. Turning this off doesn't close links that are already public. | Links anyone can open | Sharing | Follows default |
| **Share with people and teams** | Allow members to restrict Page links to named people and teams. | Restricted Page links | Sharing | Follows default |

### Privacy & Security

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Memory Recall** | Allow Bearly to search and use past conversation context. | Memories in chats | — | Follows default |
| **PII Blocker** | Block personally identifiable information from being entered in chats. | Before a message is sent, email addresses, phone numbers, credit card numbers, and US Social Security numbers are replaced with "[REDACTED: _type_]", and a **Personal Information Redacted** notice appears. The message still sends. | — | Off |
| **End-to-end encryption** | Members can create chats that only their approved devices can read. Team admins and Bearly can't read or recover these chats, even after a member leaves. | Lets members set up [end-to-end encryption](https://bearly.ai/docs/manual/privacy-and-security.md). Hidden while **Require local encryption** is on. Enforced by Bearly's servers. | — | Off, in either mode |
| **Incognito chats** | Members can start chats locked to one device that delete themselves after a set time. Team admins and Bearly can't read or recover them. | Lets members on Pro and higher start [incognito chats](https://bearly.ai/docs/manual/privacy-and-security.md#incognito-chats). Turning it off stops new ones; existing ones stay until they're deleted. Enforced by Bearly's servers. | — | Off, in either mode |
| **Require local encryption** | Require new chats to use device-only encryption. | New chats can be opened only on the device that created them. Blocks end-to-end encryption. | — | Off |
| **Lock existing chats** | Lock existing chats to local access. The keys are unrecoverable. | Converts members' existing chats to device-only. Asks you to confirm **Lock All Existing Users Chats** and can't be undone. | Require local encryption | Off |
| **Send chats to support** | Let members send their chats and debug details to Bearly support. | Whether members can [send a chat to Bearly support](https://bearly.ai/docs/manual/privacy-and-security.md#send-a-chat-to-support). Members of an organization that requires EU-hosted models only or Zero Data Retention only can't send one either way | — | Follows default |
| **File uploads** | Allow members to upload and attach files. | Attachments, project file uploads (the **Files** tab), desktop folder sync, a meeting's **Ask about this meeting**, **Add to chat…**, and **Add to project**, the image editor's **Add** tile, the paperclip on prompt template file fields, and photos and other non-text files brought into a chat from Bearly's tool pages | — | Follows default |


Turning on **Lock existing chats** asks "This will lock all existing chats to local access only. Keys are unrecoverable. This action cannot be undone." Members' chats then open only on the device that holds the key. Turning off **Require local encryption** also turns this switch off, but chats already locked stay locked.


### Skills

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Skills** | Allow members to use Skills in chat. | Using Skills | — | Follows default |
| **Add Skills** | Allow members to install, remove, and distribute Skills. | Installing and removing Skills, including project Skills | Skills | Follows default |
| **Skill scripts** | Allow Skills to run installed skill files. | Skills that run files | Skills | Follows default |

**Skills** and **Add Skills** cover members' own skills: ones they write or import in **Chat Settings** → **Skills** and ones installed in the desktop app. With **Skills** off, members can't use their own skills, but skills your organization publishes still load. With **Add Skills** off, members keep, use, and can delete the skills they have, but can't write, import, or change them. Chat apps never use a member's own skills. Organization skills have their own switch, **Organization skills**, at the top of **Policies** in Bearly Platform; see [Share skills with your organization](https://bearly.ai/docs/manual/platform.md#share-skills-with-your-organization).

### Projects

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Create projects** | Allow members to create projects. | The **New project** button | — | Follows default |
| **Require project passwords** | Require a password when members create projects. | New projects must have a password, and **Remove** is hidden | — | Off |
| **Project collaboration** | Allow members to invite other people to projects. | **Share** and the role pickers on a project's **Sharing** tab | — | Follows default |
| **Project documents and data** | Allow members to add, remove, and sync project files. | Project file changes and folder sync | — | Follows default |

### Access

On Bearly Platform, the first two controls are also the switches at the top of **Policies**; see [Turn the API and CLI on or off](https://bearly.ai/docs/manual/platform.md#turn-the-api-and-cli-on-or-off).

| Control | Description in the editor | What it changes | Needs | Starts |
| --- | --- | --- | --- | --- |
| **Bearly API** | Members and service accounts can create API keys and call Bearly from their own code. | The **API keys** pane, and Bearly API requests from members and service accounts (enforced by Bearly's servers) | — | Follows default |
| **Bearly CLI** | Members can sign in to the Bearly CLI on their computers. | CLI sign-in and signed-in CLI devices (enforced by Bearly's servers) | — | Follows default |
| **Personal remote modules** | Allow members to configure their own remote modules. | The **Modules** pane | — | Off |
| **Unified settings resolution** | Use the current chat settings resolver. Turn this off only when Bearly support asks. | Leave it on | — | On |

## Billing

**You need:** the admin role, and an organization whose plan Bearly doesn't already provide directly. Organizations with a plan from Bearly have no **Billing** tab and contact support for changes.

Before the first purchase, **Give your organization Bearly** explains: "Every seat is a full plan — pick one, choose how many, and assign them to teammates right after checkout. The organization pays with its own card and invoice; personal plans stay separate."



1. Under **Choose a plan**, pick **Business**, **Analyst**, **Research**, or **Max**, and **Monthly** or **Yearly** (**save 20%** on Business, **2 months free** on the others). Business is $25 a seat a month or $240 a year for up to 25 seats, with everything in Pro. For more than 25, [ask for a quote](https://bearly.ai/schedule-demo?offer=quote). See [seat prices](https://bearly.ai/docs/manual/plans-and-credits.md#organization-seat-prices).
2. Set the number of seats — the total appears before you continue.
3. Select **Start checkout** and finish payment on the secure billing page — if you leave early, the tab shows "Billing setup didn't finish".
4. Back in **Billing**, assign open seats to members.



Once active, the tab shows the **Subscription** (billed monthly or yearly, with card status) and a summary of **Ready to assign**, **Ending at renewal**, **Seats**, **Renews**, and **Next invoice**. The **Seats** list groups open seats by plan; **Add seats** is at the top, and **Search seats…** appears once you have more than 20 seats. Each seat's **Seat actions** menu has:

- **Move seat** — gives the seat to someone else. The previous holder loses access immediately. The new holder gets the credits left on the seat for its current billing period, even if the previous holder deleted their account.
- **Unassign** — frees the seat for someone else.
- **Change plan** — the prompt shows the new plan's price per seat. An upgrade applies now with a prorated charge, and a downgrade is scheduled for renewal.
- **End at renewal** or **Reinstate**.

Seats go only to active members. A person uses the higher of their personal plan and their seat, and the allowances never add together. If payment fails, **Payment is past due** appears with a fix action, and seat access is blocked until it's paid. Every billing change emails all admins and appears in the **Audit log**. See [Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md).

## Usage

**You need:** the admin role.

Usage is on Bearly Platform's **Usage** page: spend and requests across Chat, the API, and the CLI, split by source, member, group, service account, key, or model, with CSV export, spending limits, and API credit. See [See usage](https://bearly.ai/docs/manual/platform.md#see-usage).

## Audit log

**You need:** the admin role.

The **Audit log** ("Changes people made to this organization, newest first.") is a tab in Chat and a page in Bearly Platform. It lists changes to the organization, settings, agent access, policies, members (added, edited, removed, suspended, resumed), invitations (sent, declined, cancelled), billing, identity, groups, and projects (access removed or deleted), with **Load more** for older entries. Entries show what changed, such as a spending limit or feature controls, with before and after values. On a computer, hover over a time for the full date. History starts from when the log was added, so older changes aren't listed. An empty log reads "No organization changes recorded yet."

The log also lists two things that aren't settings changes:

- A member's first acceptance of each [access banner](#see-who-accepted-the-banner) version: "Accepted the access banner (version 3)".
- Each export: "Exported the audit log (214 entries)". When the export was filtered, expand the entry to see its filters.

### Filter the audit log

The filters above the list narrow it, and **Load more** keeps to them:

- **Date**: **All time** (the default), **Last 7 days**, **Last 30 days**, **Last 90 days**, or **Custom…**, which adds **From** and **To** dates. Days follow your own time zone, and a custom range includes both end dates.
- **Person**: **Anyone**, or one member.
- **Category**: **All activity**, **Members**, **Groups**, **Policies and access**, **Settings**, **Projects**, **Access banner**, or **Exports**.
- **Search activity**: matches the entry's text, what it acted on, and the email of the person who made it.

When nothing matches, the log reads "No activity matches these filters." with **Clear filters**.

### Export the audit log

Select **Export CSV** to download the entries that match the current filters, newest first. The file has **Time (UTC)**, **Person**, **Action**, **Target**, **Summary**, and **Details** columns, and it's named for the organization and the day.

**Limits:** an export holds at most the newest 10,000 matching entries. When there are more, the log says "Exported the newest 10,000 entries. Narrow the dates to export older ones." A cell that a spreadsheet would read as a formula starts with an apostrophe (`'`), so it opens as text. The export adds its own entry to the log, which isn't in that file. If it fails, the log says "Couldn't export. Try again."

## Related

- [Bearly for companies](/enterprise) and [Bearly for higher education](/higher-education) — what Bearly offers an organization, and how to ask for a demo
- [Bearly Platform](https://bearly.ai/docs/manual/platform.md) — keys, service accounts, API credit, spending limits, and usage
- [Projects](https://bearly.ai/docs/manual/projects.md) — sharing with people, groups, and whole organizations
- [Privacy and security controls](https://bearly.ai/docs/manual/privacy-and-security.md) — what members control themselves
- [Plans, credits, and limits](https://bearly.ai/docs/manual/plans-and-credits.md) — seats, spending limits, and what happens at a limit
- [Team recipes](https://bearly.ai/docs/manual/combine/team-recipes.md)
- Feature guides: [Roll out an approved AI tool](https://bearly.ai/docs/platform/roll-out.md), [Policies](https://bearly.ai/docs/platform/policies.md), [Members](https://bearly.ai/docs/platform/members.md), [Microsoft Entra](https://bearly.ai/docs/platform/microsoft-entra.md)

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Projects: shared context, files, and settings](https://bearly.ai/docs/manual/projects.md)
- [Next: Run your organization in Bearly Platform](https://bearly.ai/docs/manual/platform.md)
- [Related: Privacy and security controls](https://bearly.ai/docs/manual/privacy-and-security.md)
- [Related: Change organization settings](https://bearly.ai/docs/platform/settings.md)
- [Related: Approvals, permissions, and Full access](https://bearly.ai/docs/manual/capabilities/permissions.md)
- [Related: Choose and compare models](https://bearly.ai/docs/manual/chat/models.md)
