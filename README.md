# Agentic Marketing Platform® by Jam 7 for Claude

AMP, Jam 7's Agentic Marketing Platform®, is a Growth Operating System. It holds your brand, positioning, personas and proof in one Shared Marketing Brain. Specialist Growth Agents work from it, with your team reviewing what they produce. Every brief, decision and result goes back into the Brain, so each campaign starts where the last one finished.

This plugin brings AMP into Claude. Ask what your Brain says about an audience and get answers with their sources. See what is moving on your boards. Brief new work, review drafts and talk to your AMP agents without leaving the conversation.

AMP will not fix a strategy you have not written. It turns an approved one into consistent, on-brand output, week after week.

- Connector: https://actions.jam7.com/mcp
- Tool reference: [TOOLS.md](./TOOLS.md)

## Before you start

You need an AMP workspace from Jam 7 on a paid plan, and an AMP user account in that workspace. Viewers get read-only tools. Creating or changing work needs a Member or Admin role, and you choose whether to allow it when you sign in.

## Connect

Add AMP from the Claude directory, then sign in with your AMP account. On Team and Enterprise plans, an owner may need to add the connector for the organisation first.

## Signing in

AMP uses OAuth 2.0 with PKCE. Claude opens Jam 7's sign-in page, where you sign in with your AMP account, pick one workspace and approve the permissions Claude may use. Claude then acts as you, with your AMP role, and only in that workspace. You can disconnect at any time from Claude or from AMP's connected apps page, and access stops straight away.

## What Claude can do

### Read (no changes)

- **Search the Marketing Brain**, **read a Brain document** and **search the marketing methodology corpus**: answers about your brand, audiences, positioning, messaging and methodology, with the sources named.
- **Board status**, **search cards**, **find in-flight cards**, **get a card** and **read a card's deliverable**: see what is in progress, blocked, waiting for review or done.
- **Saved xEO site audits, health checks, site reports and card draft comparisons**: read saved audit findings, written research strategy, site reports and card draft xEO comparisons without starting a new paid audit.
- **Find AMP references**: find cards and documents that mention something.
- **Card creation options**, **card editing options** and **card review**: the boards, card types, fields and review evidence that writes need.
- **Workspace context** and **connected profile**: which workspace and account are connected.
- **AMP skill guides**: list and read summaries of the skills on your boards.
- **List agents**, **get an agent's reply**, **recover a reply** and **find your conversations**.

### Write (each one asks you first)

Every write tool is marked destructive, so Claude asks before it runs. AMP also shows a preview first and makes the change only after you confirm it. Members can create, read and update cards across all visible boards; viewers get read-only tools. Brain documents have no permanent delete—only archive (restorable in AMP's Brain Library when eligible). For cards, workspace admins who granted the Card deletion permission can archive a card reversibly or permanently delete one card at a time after an in-chat preview and single-use confirmation token; bulk deletion is never supported.

- ✏️ **Create card**: brief new work into AMP as a card across any visible board.
- ✏️ **Comment on a card**.
- ✏️ **Edit card details**: title, brief, deadline or fields.
- ✏️ **Decide a card review**: approve, or request changes.
- ✏️ **Move a card** to another stage, under the board's rules.
- ✏️ **Nudge** whoever has claimed a card.
- ✏️ **Archive a card** (workspace admins who granted the Card deletion permission): archive one card after an in-chat preview and single-use confirmation token. Archiving is reversible—a workspace admin can restore the card in AMP.
- ✏️ **Permanently delete a card** (workspace admins who granted the Card deletion permission): permanently delete one card at a time after an in-chat preview and single-use confirmation token. Permanent deletion cannot be undone; bulk deletion is never supported.
- ✏️ **Ask an AMP agent**: sends your request to an AMP marketing agent in your workspace. Agents can research the public web.
- ✏️ **Stop an AMP reply** that is still running.
- ✏️ **Update, upload or archive a Brain document** (workspace admins who granted the Brain updates permission): Claude can patch a single Markdown section or read the whole document for a full replacement (showing a unified diff preview), upload a new text document (converting a file to text when it can), or archive a document so agents stop using it. Every change shows an in-chat preview and requires a single-use confirmation token before it takes effect. When eligible, a workspace admin can restore an archived document in AMP's Brain Library (otherwise the preview explains the recovery path), and single-copy core documents and Notion-synced documents stay protected. There is no permanent delete tool for Brain documents.
- ✏️ **Score a site for xEO**: starts a new paid site audit only after you confirm; saved audits and health checks are reads.

### Images

AMP is not a standalone image generator. As part of a marketing deliverable, such as a blog post or social post, an AMP agent can create featured and supporting images for that deliverable. These are design assets attached to the card, and people in your workspace review and approve them in AMP before they are used. AMP does not generate video or audio.

### Permission names

Sign-in asks for these permissions. TOOLS.md uses the short names.

| Short name | Consent screen wording |
| --- | --- |
| Brain search | Search this workspace's Marketing Brain |
| Brain updates | Update, upload and archive Marketing Brain documents, confirming each change first |
| Card read | Read board cards, artefacts, and saved xEO health checks |
| Skill guides | Read board skill guides and published portable MCP guides |
| Card create | Create board cards |
| Card nudge | Nudge an in-flight card's claimant |
| Agent chat | Talk to your AMP agents as you, within your usual usage limits |
| Card changes | Comment on, decide reviews for and move cards, confirming each change first |
| Card editing | Edit card titles, briefs, deadlines and supported fields, confirming each change first |
| Card deletion | Archive and permanently delete board cards, confirming each change first |
| xEO site audits | Start confirmed xEO site audits within your usual usage limits |
| AMP updates | Receive AMP updates you can read, with controls in MCP settings |

## Skills

| Skill | Use it to |
| --- | --- |
| `get-started` | Check which workspace, role and permissions are connected |
| `marketing-brain` | Answer brand and audience questions from the approved Marketing Brain, with sources, and update, upload or archive Brain documents as a workspace admin |
| `board-and-card-status` | Get board status, find a card and read its latest deliverable |
| `create-card` | Brief new work into AMP as a card |
| `review-and-update-cards` | Approve or request changes, move, comment on, edit, nudge, or (as a workspace admin) archive or permanently delete cards |
| `run-amp-skill` | Discover current AMP workflows by goal and run complete portable guides in chat |
| `xeo-site-report` | Choose buyer questions with Claude and read AMP site evidence and reports |
| `ask-amp-agents` | Talk to your AMP marketing agents and collect their replies |

## Try it

- "Using AMP, what does our Marketing Brain say about our primary audience? Cite the documents."
- "Give me a status update on my AMP boards. What's blocked or waiting for review?"
- "Ask the AMP content agent for three headline options for the launch blog card."
- "Create an AMP card to draft a LinkedIn post announcing our webinar next Thursday."

## What is sent and stored

The plugin runs no local code or scripts. Claude talks only to AMP's connector at https://actions.jam7.com/mcp and to Jam 7's sign-in pages at https://os.jam7.com. Each tool call sends AMP what you asked for, such as a search query, a card brief or a message to an agent. AMP returns Marketing Brain excerpts, card details and deliverables, agent replies, and your AMP name, email and workspace name. AMP never receives your Claude conversation or memory, and keeps an audit record of each tool call.

- Privacy Notice: https://os.jam7.com/privacy
- Terms of Use: https://os.jam7.com/terms

## Support and security

- Support: compliance@jam7.com or https://jam7.com/contact
- Security issues: email compliance@jam7.com privately, not as a public GitHub issue. Include what you found, the steps to reproduce it and the impact you expect. We aim to acknowledge reports within three working days. Please do not test against other customers' data, run denial-of-service tests or use social engineering. Only the latest release is supported.

## Licence

Proprietary, copyright Jam 7 Limited. All rights reserved. You may use this plugin, unmodified, to connect Claude to AMP; any other copying, modification, redistribution or commercial use needs Jam 7's written permission. The licence grants no rights to the AMP service, which is governed by the Terms of Use.
