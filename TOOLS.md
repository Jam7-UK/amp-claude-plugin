# AMP MCP tool reference

Reference for every tool the AMP MCP server (`https://actions.jam7.com/mcp`) offers to an AI assistant. It covers each tool's class, the permission it needs and its side effects, for directory reviewers and for workspace admins deciding what to allow.

## Connecting

- **Endpoint:** `https://actions.jam7.com/mcp` (MCP over streamable HTTP).
- **Sign-in:** OAuth 2.0 with PKCE. Clients register themselves with dynamic client registration, so no client ID or secret has to be issued. Discovery starts from the server's protected-resource metadata.
- **Who can connect:** a user of an AMP workspace on a paid plan. Each connection acts as that one user, in the one workspace they choose, with their current AMP role. Access is checked on every call, and disconnecting stops it straight away.
- **Read-only by default:** sign-in grants only the three read permissions (`brain.read`, `amp.card.read`, `amp.skill.read`). Every write permission is a separate opt-in on the consent screen. A Viewer in AMP gets read tools only, whatever they tick.
- **Confirmation:** the six card tools (`create_card`, `nudge_card`, `comment_on_card`, `edit_card`, `decide_card_review`, `move_card`) first return a preview of the change and act only when the call confirms it. An assistant should show that preview to the user and wait for their agreement.
- **No preview:** `ask_agent` and `cancel_agent_reply` act as soon as they are called. `ask_agent` starts a paid agent turn straight away, so an assistant should send only a request the user actually made, and hosts should rely on their own approval prompt for both.

## Classes

- **Read** retrieves information and changes nothing.
- **Write** creates or changes workspace data, and the change can be added to or reversed.
- **Sensitive write** cannot be undone by the same tool, spends the workspace's agent allowance, or moves live work on. Hosts should ask the user every time.

AMP takes no payments, moves no money and deletes nothing: there is no delete tool.

## Read tools

| Tool                       | Permission        | What it does                                                                                                        |
| -------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| `search_marketing_brain`   | `brain.read`      | Searches approved Marketing Brain documents in the workspace and returns cited passages                             |
| `read_brain_document`      | `brain.read`      | Reads one approved Brain document, bounded in length                                                                |
| `search_training_corpus`   | `brain.read`      | Searches Jam 7's anonymised marketing methodology corpus and returns citations; reads no other customer's data      |
| `search_cards`             | `amp.card.read`   | Lists cards the user can read                                                                                       |
| `get_card`                 | `amp.card.read`   | Reads one card's details and deliverable summaries                                                                  |
| `read_card_artifact`       | `amp.card.read`   | Reads the bounded, customer-visible content of one card's deliverable                                               |
| `get_board_status`         | `amp.card.read`   | Summarises boards, active cards by stage and reviews waiting on the user                                            |
| `get_card_review`          | `amp.card.read`   | Reads the work awaiting review and its evidence                                                                     |
| `list_skill_guides`        | `amp.skill.read`  | Lists the AMP skills available on the workspace's boards                                                            |
| `get_skill_guide`          | `amp.skill.read`  | Summarises one AMP skill and names the card type that runs it                                                       |
| `get_card_create_options`  | `amp.card.create` | Reads the boards, card types and fields that `create_card` accepts                                                  |
| `find_cards`               | `amp.card.nudge`  | Finds in-flight cards and their current version                                                                     |
| `get_card_edit_options`    | `amp.card.edit`   | Reads a card's editable values, version and edit revision                                                           |
| `list_agents`              | `amp.agent.chat`  | Lists the AMP agents the user can talk to                                                                           |
| `get_agent_reply`          | `amp.agent.chat`  | Reads the reply to an earlier `ask_agent` message; starts no new work                                               |
| `recover_agent_reply`      | `amp.agent.chat`  | Recovers a lost reply by its request ID; starts no new work                                                         |
| `list_agent_conversations` | `amp.agent.chat`  | Lists the user's own recent conversations with AMP agents                                                           |
| `get_workspace_context`    | none              | Returns the connected user, workspace, role and granted permissions                                                 |
| `get_profile`              | none              | Returns a stable profile ID, email and workspace name so the host can identify the connection                       |
| `search_amp_mentions`      | none              | Used only by the host's reference picker and hidden from the model; finds cards, Brain documents and agents by name |

## Write tools

| Tool              | Permission        | Side effects                                                                                                                                                                                                       | Recovery                                                               |
| ----------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `create_card`     | `amp.card.create` | Creates one card on the board's first stage. If the card's AMP agent is active it can start work, and that work can use the public web                                                                             | Idempotent by a caller key, so a retry never makes a duplicate         |
| `nudge_card`      | `amp.card.nudge`  | Wakes the agent already working on one card sooner. Never assigns, completes or moves work                                                                                                                         | Idempotent; has no lasting effect beyond the earlier wake              |
| `comment_on_card` | `amp.card.write`  | Adds a comment as the user. Does not change stage or remove anything                                                                                                                                               | Comments add to the card's history                                     |
| `edit_card`       | `amp.card.edit`   | Changes a card's title, brief, deadline or fields after a before-and-after preview. Can replace a pending review, and a saved field can let the card's agent continue. Cannot change ownership, stage or documents | Version-checked; returns the reverse changes so the edit can be undone |

## Sensitive write tools

| Tool                 | Permission       | Side effects                                                                                                                                                                                            | Why sensitive                                                         |
| -------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `ask_agent`          | `amp.agent.chat` | Starts a real AMP agent turn as the user as soon as it is called, with no preview step. The agent can research the public web and, for a marketing deliverable, create images that people review in AMP | Uses the workspace's agent allowance                                  |
| `cancel_agent_reply` | `amp.agent.chat` | Stops in-progress agent work for one reply as soon as it is called, with no preview step. Completed work and card progress are kept                                                                     | The stopped turn cannot be resumed                                    |
| `decide_card_review` | `amp.card.write` | Approves or requests changes on a review routed to the user. Approving can move the card on and wake the next agent                                                                                     | The decision settles the review and cannot be undone by the same tool |
| `move_card`          | `amp.card.write` | Moves a card to another stage under the board's rules. The new stage's agent can start work                                                                                                             | Changes the live board; version-checked, so a stale move is refused   |

## Status, errors and limits

- Long agent work does not block the call. `ask_agent` returns a reply handle, and `get_agent_reply` collects the answer when it is ready.
- Errors come back as tool results with a plain-language message and a stable error class, so the assistant can explain what happened or repair its request. Refusals that need the user, such as a missing permission, name the permission to grant.
- A missing or expired sign-in returns HTTP 401 with the protected-resource metadata, so the host can sign in again. A missing permission returns 403 naming the permission needed.
- Requests are limited per connection per hour by the workspace's plan: Solo 120, Team 600, Scale 1,800, Enterprise uncapped. Over the limit returns HTTP 429 with `Retry-After`.

## Support

- Setup guide: <https://os.jam7.com/connectors>
- Support: <https://jam7.com/contact>
- Security: see [SECURITY.md](./SECURITY.md)
- Privacy: <https://os.jam7.com/privacy> · Terms: <https://os.jam7.com/terms>
