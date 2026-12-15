# AMP MCP tool reference

Reference for every tool the AMP MCP server offers to an AI assistant. It covers each tool's class, the permission it needs (named as on AMP's consent screen) and its side effects, for directory reviewers and for workspace admins deciding what to allow.

## Connecting

- **Transport:** MCP streamable transport.
- **Sign-in:** OAuth with PKCE. Clients register themselves with dynamic client registration, so nothing has to be issued in advance. Discovery starts from the server's protected-resource metadata.
- **Who can connect:** a user of an AMP workspace on a paid plan. Each connection acts as that one user, in the one workspace they choose, with their current AMP role. Access is checked on every call, and disconnecting stops it straight away.
- **Read-only by default:** sign-in grants only the three read permissions (Brain search, Card read and Skill guides). Every write permission is a separate opt-in on the consent screen. A Viewer in AMP gets read tools only, whatever they tick.
- **Confirmation:** the eight card tools (`create_card`, `nudge_card`, `comment_on_card`, `edit_card`, `decide_card_review`, `move_card`, `archive_card`, `delete_card`), the three Brain management tools and a new site audit first return a preview of the change and act only when the call confirms it. `update_brain_document`, `upload_brain_document`, `archive_brain_document`, `archive_card` and `delete_card` always return an in-chat preview (with a unified diff on Brain updates) and require the returned single-use confirmation token in a follow-up turn. An assistant should show that preview to the user and wait for their agreement.
- **No preview:** `ask_agent` and `cancel_agent_reply` act as soon as they are called. `ask_agent` starts a paid agent turn straight away, so an assistant should send only a request the user actually made, and hosts should rely on their own approval prompt for both.

## Classes

- **Read** retrieves information and changes nothing.
- **Write** creates or changes workspace data, and the change can be added to or reversed.
- **Sensitive write** cannot be undone by the same tool, spends the workspace's agent allowance, or moves live work on. Hosts should ask the user every time.

AMP takes no payments and moves no money. Brain documents are never permanently deleted (only archived). Single-card permanent deletion is restricted to workspace admins who explicitly grant the Card deletion permission and confirm each card individually.

## Read tools

| Tool                       | Permission        | What it does                                                                                                        |
| -------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| `search_marketing_brain`   | Brain search      | Searches approved Marketing Brain documents in the workspace and returns cited passages                             |
| `read_brain_document`      | Brain search      | Reads approved Brain documents or sections in pages                                                                |
| `search_training_corpus`   | Brain search      | Searches Jam 7's anonymised marketing methodology corpus and returns citations; reads no other customer's data      |
| `search_cards`             | Card read         | Lists cards the user can read                                                                                       |
| `get_card`                 | Card read         | Reads one card's details and deliverable summaries                                                                  |
| `read_card_artifact`       | Card read         | Reads the bounded, customer-visible content of one card's deliverable                                               |
| `get_board_status`         | Card read         | Summarises boards, active cards by stage and reviews waiting on the user                                            |
| `get_xeo_site_audit`       | Card read         | Reads a saved xEO site audit; starts no new audit                                                                 |
| `get_xeo_health_check`     | Card read         | Reads the saved xEO health check from an audit; changes nothing                                                     |
| `get_xeo_site_report`      | Card read         | Reads the written strategy and designed site report for a completed xEO audit, optionally in parts; starts no new audit |
| `get_card_review`          | Card read         | Reads the work awaiting review and its evidence                                                                     |
| `get_card_xeo_report`      | Card read         | Compares an eligible content card's latest saved draft and previous version for xEO phrases, readability and tone, optionally in parts; changes nothing |
| `list_skill_guides`        | Skill guides      | Lists the AMP skills available on the workspace's boards                                                            |
| `get_skill_guide`          | Skill guides      | Summarises one AMP skill and names the card type that runs it                                                       |
| `get_card_create_options`  | Card create       | Reads the boards, card types and fields that `create_card` accepts                                                  |
| `find_cards`               | Card nudge        | Finds in-flight cards and their current version                                                                     |
| `get_card_edit_options`    | Card editing      | Reads a card's editable values, version and edit revision                                                           |
| `list_agents`              | Agent chat        | Lists the AMP agents the user can talk to                                                                           |
| `get_agent_reply`          | Agent chat        | Reads the reply to an earlier `ask_agent` message; starts no new work                                               |
| `recover_agent_reply`      | Agent chat        | Recovers a lost reply by its request ID; starts no new work                                                         |
| `list_agent_conversations` | Agent chat        | Lists the user's own recent conversations with AMP agents                                                           |
| `get_workspace_context`    | none              | Returns the connected user, workspace, role and granted permissions                                                 |
| `get_profile`              | none              | Returns a stable profile ID, email and workspace name so the host can identify the connection                       |
| `search_amp_mentions`      | none              | Used only by the host's reference picker and hidden from the model; finds cards, Brain documents and agents by name |

## Write tools

| Tool              | Permission        | Side effects                                                                                                                                                                                                       | Recovery                                                               |
| ----------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `create_card`     | Card create       | Creates one card on the board's first stage. If the card's AMP agent is active it can start work, and that work can use the public web                                                                             | Idempotent by a caller key, so a retry never makes a duplicate         |
| `nudge_card`      | Card nudge        | Wakes the agent already working on one card sooner. Never assigns, completes or moves work                                                                                                                         | Idempotent; has no lasting effect beyond the earlier wake              |
| `comment_on_card` | Card changes      | Adds a comment as the user. Does not change stage or remove anything                                                                                                                                               | Comments add to the card's history                                     |
| `edit_card`       | Card editing      | Changes a card's title, brief, deadline or fields after a before-and-after preview. Can replace a pending review, and a saved field can let the card's agent continue. Cannot change ownership, stage or documents | Version-checked; returns the reverse changes so the edit can be undone |

## Sensitive write tools

| Tool                 | Permission       | Side effects                                                                                                                                                                                            | Why sensitive                                                         |
| -------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `ask_agent`          | Agent chat       | Starts a real AMP agent turn as the user as soon as it is called, with no preview step. The agent can research the public web and, for a marketing deliverable, create images that people review in AMP | Uses the workspace's agent allowance                                  |
| `cancel_agent_reply` | Agent chat       | Stops in-progress agent work for one reply as soon as it is called, with no preview step. Completed work and card progress are kept                                                                     | The stopped turn cannot be resumed                                    |
| `decide_card_review` | Card changes     | Approves or requests changes on a review routed to the user. Approving can move the card on and wake the next agent                                                                                     | The decision settles the review and cannot be undone by the same tool |
| `move_card`          | Card changes     | Moves a card to another stage under the board's rules. The new stage's agent can start work                                                                                                             | Changes the live board; version-checked, so a stale move is refused   |
| `score_xeo_site`       | xEO site audits  | Starts a new paid xEO site audit only after a preview and confirmation; reading a saved or running audit needs neither. The audit reads public web pages and answer engines                                  | Spends workspace usage on a new audit                                 |
| `update_brain_document` | Brain updates    | Workspace admins only. Updates one Marketing Brain document (either patching a single Markdown section or replacing the full body) after a unified diff preview and confirmation, and approves that exact version for agents. Approving the Buzz Monitoring register can resume waiting agent work | Sets the facts agents treat as approved; not undone by the same tool  |
| `upload_brain_document` | Brain updates    | Workspace admins only. Adds one new Brain document as text after a preview and confirmation, approved for agents as above. The assistant converts a file it can read to text first; no file bytes reach AMP    | Sets the facts agents treat as approved; not undone by the same tool  |
| `archive_brain_document` | Brain updates   | Workspace admins only. Archives one Marketing Brain document after an in-chat preview and confirmation so agents stop using it; archiving an eligible audience document can trigger a background Brain quality check that reads public web pages. Single-copy core documents and Notion-synced documents stay protected | Removes the document from active agent search; restorable by a workspace admin in AMP's Brain Library when eligible (otherwise the preview explains the recovery path), not undone by the same tool |
| `archive_card`       | Card deletion    | Workspace admins only. Archives one board card after an in-chat preview and single-use confirmation token, settles pending approvals on the card, and can wake held or blocked sibling cards whose AMP agent can use the public web | Removes the card from active boards; reversible by a workspace admin in AMP, not undone by the same tool |
| `delete_card`        | Card deletion    | Workspace admins only. Permanently deletes one board card and its deliverables by `cardId` and `expectedVersion` after an in-chat preview and single-use confirmation token, settles pending approvals, logs a deletion tombstone event, and can wake held or linked sibling cards whose AMP agent can use the public web | Permanent and cannot be undone; single card only, never bulk delete |

## Status, errors and limits

- For `read_brain_document`, `offset` pages through matching documents. To continue one document, pass its `nextDocumentKey` (or `previousDocumentKey`) as `documentKey` without other paging arguments, or pass its `exactDocumentKey` as `documentKey`, its `version` as `expectedVersion` and its `nextBodyOffset` as `bodyOffset`. Keep the same section if reading a section.
- For `update_brain_document`, prefer patching one section when editing a structured Markdown document: read the target section (and `version`) with `read_brain_document`, then pass `exactDocumentKey` as `documentKey`, `version` as `expectedVersion`, the heading as `section`, and the section's replacement `body` (omit `title` to keep the current title). For a full-document replacement, read the entire document without a section filter first and pass `exactDocumentKey` and `expectedVersion`. Every update returns a unified diff preview before confirmation; stop and wait for the user's reply before confirming. If the version changes, start over with the latest text and show a fresh preview. If the server cannot return the full text for a full replacement, leave the document unchanged.
- For `archive_brain_document`, read the document first with `read_brain_document` to get its `exactDocumentKey` and `version`, then pass `exactDocumentKey` as `documentKey` and `version` as `expectedVersion`. The first call changes nothing and returns an in-chat preview with a single-use confirmation token; stop and wait for the user's explicit reply before calling again in a later turn with the same arguments and token. If the version changes, re-read and preview again. Archiving removes the document from active agent search; when eligible, a workspace admin can restore it in AMP's Brain Library (otherwise the preview explains the recovery path). Single-copy core documents and Notion-synced documents stay protected.
- For `archive_card` and `delete_card`, read the card first with `get_card` to get its `cardId` and current `version`, then pass `cardId` and `expectedVersion` (one card at a time; bulk deletion is never supported). The first call changes nothing and returns an in-chat preview with a single-use confirmation token; stop and wait for the user's explicit reply before calling again in a later turn with the same arguments and token. If the version changes, re-read and preview again. Archiving can be restored by a workspace admin in AMP; permanent deletion cannot be undone.
- Long agent work does not block the call. `ask_agent` returns a reply handle, and `get_agent_reply` collects the answer when it is ready.
- Errors come back as tool results with a plain-language message and a stable error class, so the assistant can explain what happened or repair its request. Refusals that need the user, such as a missing permission, name the permission to grant.
- A missing or expired sign-in returns a 401 error with the protected-resource metadata, so the host can sign in again. A missing permission returns 403 naming the permission needed.
- Requests are limited per connection per hour by the workspace's plan: Solo 120, Team 600, Scale 1,800, Enterprise uncapped. Over the limit returns a 429 error that says when to retry.

