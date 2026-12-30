---
title: "Run your organization in Bearly Platform"
description: "How organization and group admins use Bearly Platform at platform.bearly.ai, including who can open it, every page (Overview, Members, Groups, Policies, Usage, Keys & access, Shared resources, Billing, Audit log, Settings), turning the Bearly API and Bearly CLI on or off, writing and publishing organization skills, organization API keys and service accounts with caps and rate limits, prepaid API credit, spending limits, and usage by source with CSV export."
canonical: "https://bearly.ai/docs/manual/platform/"
markdown: "https://bearly.ai/docs/manual/platform.md"
---

# Run your organization in Bearly Platform

HTML: [https://bearly.ai/docs/manual/platform/](https://bearly.ai/docs/manual/platform/)

> How organization and group admins use Bearly Platform at platform.bearly.ai, including who can open it, every page (Overview, Members, Groups, Policies, Usage, Keys & access, Shared resources, Billing, Audit log, Settings), turning the Bearly API and Bearly CLI on or off, writing and publishing organization skills, organization API keys and service accounts with caps and rate limits, prepaid API credit, spending limits, and usage by source with CSV export.

These instructions cover Bearly Platform in a web browser on a computer or phone.

Bearly Platform, at [platform.bearly.ai](https://platform.bearly.ai), is where admins run an organization: members, groups, policies, usage, billing, the audit log, and the keys that let scripts and services call Bearly. People keep chatting in Bearly as before; Platform is only for the people who manage the organization. For what an organization is and what each policy control does, see [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md).

## Open Bearly Platform

**Use it when:** you're an organization admin or a group admin and want to add people, change a policy, check spend, or give a script its own key.
**You need:** an admin role in an organization. Organization admins see every page. Group admins see **Overview**, **Members**, **Groups**, and **Usage** for the groups they manage.



1. Go to [platform.bearly.ai](https://platform.bearly.ai) and select **Sign in on bearly.ai** — you sign in with the same Bearly account you use for chat, then come back to Platform.
2. If you're in more than one organization, choose one from the switcher at the top of the left-hand menu. On a phone, select **Open navigation** first.



From Bearly Chat, open the account menu at the bottom of the sidebar and select **Bearly Platform**; it opens in your browser. From the desktop app or the iOS app, your browser opens Platform already signed in to the same account; if that hand-off doesn't finish, Platform asks you to sign in. Links to an organization's old Chat tabs open the matching Platform page.

**What other people see:** a member who isn't an admin sees "Bearly Platform is for organization and group admins" with **Open in Bearly Chat**, and keeps their organization's page in Chat. Someone with no organization sees "You're not in an organization yet" with **Create an organization**.

### Your organization's page in Bearly

Organization admins who open their organization's page in Bearly see a summary, with Platform a click away:

- A card for managing your organization on Bearly Platform, with **Go to Platform**.
- **This month**: **Spend this month**, **Members**, **Seats**, **API keys**, and **Plan**. Select a tile to open its page on Platform. **Seats** and **Plan** open **Billing** when your organization buys seats; otherwise they only show the number.
- **Top spenders this month**: the five biggest spenders, such as members or service accounts, with **See usage on Platform**. With no spend yet: "No spending yet this month."
- **Recent activity**: the last five audit log entries, with **See audit log on Platform**.
- **Access**: whether the API and CLI are on. Select it to open the switches on **Policies**.
- Under **Invite**, select **Add member** to add someone directly or send an [invitation](https://bearly.ai/docs/manual/organizations.md#invitations).

Each section loads on its own. If one can't load, it says so, with **Try again**. Group admins and members don't see this summary.

## Pages

| Page | What's on it | Who sees it |
| --- | --- | --- |
| **Overview** | This month's spend, members, seats, and API keys; your access settings (Zero Data Retention, Microsoft Entra sign-in, the default policy, and whether the API and CLI are on); and quick actions | Org and group admins |
| **Members** | Add, edit, suspend, and remove members; bulk add | Org and group admins |
| **Groups** | Groups, their admins, and their policies | Org and group admins |
| **Policies** | The **Access** switches and the policy editor | Org admins |
| **Usage** | Spend and requests by source, member, group, service account, key, and model; API credit; spending limits | Org admins; group admins for their groups |
| **Keys & access** | **API keys**, **Service accounts**, **CLI devices**, and **Provider keys** | Org admins |
| **Shared resources** | Projects and skills shared with the organization or its groups | Org admins |
| **Billing** | Seats and payment, when your organization buys seats | Org admins |
| **Audit log** | Changes people made to the organization, with filters and CSV export | Org admins |
| **Settings** | Domains, member directory, access banner, agent access, Zero Data Retention, Microsoft Entra, and the danger zone | Org admins |

**Members**, **Groups**, **Policies**, **Billing**, **Audit log**, and **Settings** work as described in [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md).

Chat apps are available by arrangement; email support@bearly.ai.

## Turn the API and CLI on or off

The **Access** section at the top of **Policies** has two switches for the API and CLI, followed by **Organization skills** (see [Share skills with your organization](#share-skills-with-your-organization)):

| Switch | When it's on |
| --- | --- |
| **Bearly API** | "Members and service accounts can create API keys and call Bearly from their own code." |
| **Bearly CLI** | "Members can sign in to the Bearly CLI on their computers." |

Turning a switch on saves right away. Turning one off asks first, such as **Turn off the Bearly API?** ("Active API keys and service accounts stop working right away. Nothing is deleted; turn it back on to restore them."), with **Keep it on** and **Turn off**. The API and CLI switches are separate: turning off one doesn't stop the other. While the policy editor below has unsaved changes, the switches wait: "Save or discard your policy changes first."

The switches set your default policy. The same two controls appear in the policy editor under **Access**, so a group's policy can turn them off for that group.

## Share skills with your organization

Organization admins write a skill once under **Shared resources** → **Organization skills**, choose who gets it, and publish it. Members then use it in their chats alongside their own skills.

**Use it when:** several people should follow the same instructions, such as a brand voice, a report format, or a review checklist.

**You need:** organization admin, with Bearly Platform on for your organization. The **Organization skills** switch in **Policies** → **Access** must be on for members to get published skills. Admins can write and publish while it's off.



1. **Shared resources** → **Organization skills** → **New skill**. Enter a **Name** (lowercase letters, numbers, and single hyphens; it can't change later), **When to use it** (the agent reads it to decide when to load the skill), and **Instructions**, then **Save draft**.
2. Under **Who gets it**, choose **Everyone** or **Specific groups**, then **Save who gets it**.
3. Select **Publish**. **What you get** below says which members have to turn on your organization's skills first.
4. To change it, select **Edit** and save. That makes a new version, and members keep the published one until you publish the new one. Under **Versions**, **Publish this version** restores an earlier one.



**What you get:** members see the skill in **Chat Settings** → **Skills** under your organization's name, read-only, and can type `@` and its name or let the agent load it. **Everyone** covers members on the organization's email domain, members who joined by accepting an invitation, and the admin who created the organization. A member whose account another organization manages gets only that organization's skills, with no switch for yours. Otherwise, a member an admin added directly whose address isn't on the domain doesn't receive organization skills until they select **Turn on** in **Chat Settings** → **Skills**, and members outside the domain can turn them off or on there under **Organization skills**. **Usage** on the skill's page shows its loads over the last 30 days, as totals. Publishing, restoring, withdrawing, deleting, and changing who gets a skill appear in the **Audit log**. Deleting an organization skill removes all of its versions.

**Limits:** a version can't be published if Bearly finds a key or token, hidden characters, a download piped into a shell, or scripts in it. The check doesn't catch every secret, so keep passwords and keys out of skills. Organization skills don't run scripts. They work on the web, in phone browsers, and in the desktop app. Turning **Organization skills** off in **Access** stops every published skill for members right away, and nothing is deleted. Until an admin switches it, it follows the default policy's **Feature access**: on with **Enabled by default**, off with **Disabled by default**.

**Combines with:** [Groups](https://bearly.ai/docs/manual/organizations.md#groups) to give a skill to one team first; the policy's **Skills** and **Add Skills** controls, which govern members' own skills, not the organization's (see [Policy control catalog](https://bearly.ai/docs/manual/organizations.md#skills)); [Routines](https://bearly.ai/docs/manual/capabilities/routines.md), whose skill picker lists them. Routines need Pro or higher and run in the desktop app while it's open.

For every step and its messages, see [Share skills with your organization](https://bearly.ai/docs/platform/skill-stores.md).

## Give a script or service its own key

**Keys & access** ("Let scripts, services and the Bearly CLI use your organization's models, within limits you set.") holds the organization's keys. Bearly Platform and organization keys are on by default for new organizations; if the page reads "Organization keys aren't turned on", contact Bearly to turn them on for your organization.

### Service accounts

A service account is a non-person identity for one script, service, or integration. Every key it holds shares its monthly cap and policy, and its spend is the organization's, paid from [API credit](#api-credit).



1. Open **Keys & access** → **Service accounts** and select **Add service account**.
2. Enter a **Name**, such as "Support ticket triage", and an optional **Description**.
3. Set a **Monthly cap** above $0 ("Calls stop for the rest of the month once its keys spend this much."), and choose a **Policy**, or keep **Organization default**, for which models and tools its keys can use.
4. Select **Add service account** — it appears with **Active**. Its menu has **Edit**, **Create key**, **Disable** ("Its keys stop working until you enable it"), and **Remove**.



Removing a service account stops its keys right away and keeps its usage history; you can't undo it.

### API keys



1. Open **Keys & access** → **API keys** and select **Create key**.
2. Choose a **Type**:
   - **Service account**: "For scripts and services. Spend counts against the service account's cap." Then choose the service account.
   - **Personal**: "Acts as you, with your policy and limits."
   - **Admin**: "Manages this organization through the API, such as reading usage or adding members. It can't call models." Choose what **It can** do: **Read usage**, **Read the audit log**, **Read members**, **Add and change members**, or **Create and revoke keys**. If Admin can't be chosen, the form says why.
3. Enter a **Name** that says where the key runs, such as "Nightly report job".
4. Optionally narrow the key: **Models** (**Every model its policy allows** or **Only models I choose**, still within its policy), a **Monthly cap**, **Requests per minute**, **Expires** (**Never**, **In 7 days**, **In 30 days**, **In 90 days**, or **In a year**), and a **Group** whose budget its spend also counts toward. Empty limits mean no limit of the key's own.
5. Select **Create key** — **Copy the key for _name_** shows the key, the API base URL `https://api.bearly.ai/v1`, and a first `curl` command, each with a copy button. "You won't see this key again." Store it in your secrets manager before you close the dialog.



**What you get:** a key listed with its type, who it acts as, its limits, when it was last used, and its status: **Active**, **Replaced**, **At cap**, **Expired**, or **Revoked**. **Show revoked** lists revoked keys too.

- **Edit** changes the name and limits.
- **Rotate** makes a new key with the same settings. Choose how long the current one keeps working: **Stop it now**, **Keep it for 1 hour**, or **Keep it for 24 hours**.
- **Revoke** stops the key right away. "You can't undo this."

Members still create their own personal keys in Chat: account menu → **Developers** → **API keys**. See [API keys](https://bearly.ai/docs/manual/api-and-agents.md#api-keys).

### CLI devices

**CLI devices** lists the computers where members signed in to the Bearly CLI. Sign out one device, all of one member's devices, or every device at once; they'll need to sign in again on each computer.

### Provider keys

**Provider keys** reads "Provider keys are coming soon." Nothing can be added yet.

**Limits:** keys call the Bearly API's model endpoints only. Admin keys can't call models. A service-account key is refused when its key, its service account, its group, or the organization reaches a monthly limit, until the 1st; when its requests per minute are used up, until the minute passes; and when the organization's API credit runs out, until an admin adds more. See [Errors](https://bearly.ai/docs/manual/api-and-agents.md#errors).
**Combines with:** [the Bearly API](https://bearly.ai/docs/manual/api-and-agents.md#the-bearly-api), [spending limits](#spending-limits), and [Usage](#see-usage).

## API credit

Service-account requests spend the organization's prepaid API credit. Org admins see the **API credit** panel on **Usage** with the **Balance**: "Service-account API requests spend this. When it runs out, they're refused until an admin adds more."



1. On **Usage**, select **Add credit**.
2. Under **Amount to add**, choose **$50**, **$100**, **$500**, or **Other** for any whole-dollar amount from $10 to $10,000, and select **Continue to payment** — you pay on a secure checkout page.
3. Back on **Usage**, **Credit added** confirms it, and the purchase appears in the panel's recent purchases. If the payment is still being confirmed, the panel says so.



API credit pays only for service-account requests, including from Claude Code and Codex. Each running request sets aside credit for the prompt and the longest reply it could write and gives back the rest when it finishes, so keep the balance well above what you expect to spend. Organizations whose contract includes pooled usage have it set up by Bearly, and their **Usage** page shows the pool instead of API credit. In a pooled-usage organization, admins can set pool limits for **Everyone**, groups, or individual members to a monthly dollar amount, **No limit**, or **No pool use** ("Can't draw from the pool."). Once a member's seat allowance is used up, the pool covers chat, API, and web, image, news, and video search.

## Spending limits

A spending limit caps a month's spend for the whole organization or for one group. Limits count spend in each UTC calendar month, and admins are emailed at 50%, 80%, and 100%.



1. On **Usage**, select **Add limit**.
2. Under **Applies to**, choose **Company** or a group, and enter the **Monthly limit**.
3. Under **At the limit**, choose:
   - **Pause**: service accounts and seat-billed members' API keys stop until the 1st, and seat-billed members' chat switches to **Bearly Fast**.
   - **Alert only**: spending continues, and admins get an email.
4. Select **Save**.



Each limit shows **Paused**, **Near limit**, or **Over limit** as the month goes.

## See usage

**Usage** shows spend and requests across Chat, the API, and the CLI, with days and months in UTC:

- **Period**: **This month**, **30 days**, **3 months**, or **12 months**, by day or by month, as spend or requests.
- **Spend**, **Requests**, and the **Company limit this month**.
- **Split by** **By source** (**Chat**, **API**, **CLI**, **Custom apps**, **Browser extension**), **By member**, **By group**, **By service account**, **By key**, or **By model**. Select a row in the breakdown to show only its usage; **Clear filters** shows everything again.
- **Export CSV** downloads what you're looking at. A very large export holds the first rows and says how many; choose a shorter period or add filters to export the rest.

Usage from before Platform has no source, key, or service account recorded; the page notes the date where that starts. When nothing was used in the period: "No usage in this period."

## Settings

**Settings** collects the organization-wide settings that used to sit on Chat's **Overview**: domains and who joins automatically, the member directory, the access banner, agent access, Zero Data Retention, Microsoft Entra sign-in and provisioning, and the danger zone. See [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md#settings). If adding your own domain isn't available for your organization, **Domains** says "Set up by Bearly"; email support@bearly.ai to add one.

## Try this

### Give a nightly script its own budget

A scheduled job that calls Bearly with its own key, a $50 monthly cap, and a 30-requests-a-minute limit, so a bug in the script can't run up your bill.

**Why it works:** a service account's cap covers every key it holds, and the key's own limits narrow it further. Service-account spend comes from API credit, and **Usage** splits it out by service account and key.
**You need:** org admin; **Bearly API** on under **Policies** → **Access**; API credit.



1. On **Usage**, select **Add credit** and add $50 or more.
2. In **Keys & access** → **Service accounts**, add "Nightly report" with a **Monthly cap** of 50.
3. In **API keys**, select **Create key**, choose **Service account** and Nightly report, name it "Nightly report job", set **Requests per minute** to 30 and **Expires** to **In 90 days**, and select **Create key**.
4. Copy the key into the job's secrets, and run the first `curl` command from the dialog to check it.
5. The next day, open **Usage** and set **Split by** to **By service account** — the job's spend is its own row.



**Swap in:** **Only models I choose** with `bearly-fast` for a cheap summarizer; a **Group** on the key so its spend also counts toward that team's budget; a spending limit with **Alert only** to hear about a runaway month without stopping anything.
**If it stalls:** `402` with "Your organization's API credit has run out" means add credit. `429` with "This service account reached its monthly spending limit" resets on the 1st, or raise the cap. "This key sent too many requests this minute" means slow the job or raise **Requests per minute**. `403` "Your organization's policy doesn't allow API keys" means **Bearly API** is off.

## Related

- [Bearly Platform guides](https://bearly.ai/docs/platform.md) — step-by-step guides for each admin task, from adding members to creating API keys.
- [Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md) — members, groups, the policy control catalog, billing, and the audit log.
- [Share skills with your organization](https://bearly.ai/docs/platform/skill-stores.md) — writing, publishing, and restoring organization skills, step by step.
- [Use Bearly from scripts and agents](https://bearly.ai/docs/manual/api-and-agents.md) — the Bearly API, models, and errors.
- [Recipes for teams and projects](https://bearly.ai/docs/manual/combine/team-recipes.md) — team setups that combine these pages.

## Continue through the documentation

- [Manual index](https://bearly.ai/docs/manual.md): Browse every page of the Bearly Manual.
- [Documentation index](https://bearly.ai/docs.md): Browse every Bearly guide.
- [Previous: Run Bearly for an organization](https://bearly.ai/docs/manual/organizations.md)
- [Next: Privacy and security controls](https://bearly.ai/docs/manual/privacy-and-security.md)
- [Related: Automate with Routines](https://bearly.ai/docs/manual/capabilities/routines.md)
- [Related: Share skills with your organization](https://bearly.ai/docs/platform/skill-stores.md)
- [Related: Use Bearly from scripts and agents](https://bearly.ai/docs/manual/api-and-agents.md)
- [Related: Get started with Bearly Platform](https://bearly.ai/docs/platform.md)
