# Changelog

All notable changes to this plugin are listed here, newest first. Versions follow semantic versioning.

## [1.0.24] - 2026-12-17

### Added

- Find current AMP skills by name or goal. Claude can run complete portable guides with your connected tools. Board work keeps its normal review and approvals.

### Changed

- You can request a fresh site measurement or a separate board card for a report.

## [1.0.23] - 2026-12-17

### Changed

- Claude now works with the user on xEO site reports using AMP's measurement tools and confirmed paid audits. Pending agent replies return a conversation link when available and resume on request.

## [1.0.22] - 2026-12-15

### Added

- Workspace admins who grant the Brain updates permission can now archive a Marketing Brain document (`archive_brain_document`) from Claude after an in-chat preview and single-use confirmation token, removing it from active agent search (restorable in AMP's Brain Library when eligible; otherwise the preview explains the recovery path). Single-copy core documents and Notion-synced documents stay protected, and there is no permanent delete tool for Brain documents.
- Workspace admins who grant the new Card deletion permission can now archive a board card reversibly (`archive_card`) or permanently delete one board card at a time (`delete_card`) after an in-chat preview and single-use confirmation token. Bulk card deletion is never supported.
- Added `get_card_xeo_report`, `archive_card` and `delete_card` to the tool reference (38 tools total).

### Changed

- Card creation now spans all member-visible boards (Members can create, read and update cards across visible boards; Viewers remain read-only; workspace admins also gain confirmed single-card archive and deletion).
- Updated the `marketing-brain`, `create-card`, `review-and-update-cards` and `get-started` skills, main guide, and tool reference to cover confirmed workspace-admin Brain document archiving, all-board card creation, confirmed workspace-admin card archiving and single-card deletion, and the Brain updates and Card deletion permissions.

## [1.0.21] - 2026-12-15

### Changed

- Updated the main guide and tool reference to reflect section-level Marketing Brain patching, always-in-chat unified diff previews with single-use confirmation tokens, saved xEO site audit and methodology corpus reads, and the AMP updates permission wording.

### Fixed

- Removed a duplicated trailing note from the bottom of the change notes.

## [1.0.20] - 2026-12-14

### Changed

- Updated the `marketing-brain` skill and tool reference for section-level Marketing Brain patching (`update_brain_document` with `section` and `expectedVersion`, optional `title`), unified diff previews before confirmation, and explicit stop-and-wait confirmation guidance (including checking connector tool permissions if a client approval prompt does not appear).

## [1.0.19] - 2026-12-14

### Changed

- Updated the `create-card`, `ask-amp-agents` and `marketing-brain` skills so requests asking AMP to write, draft or produce a deliverable prefer governed card creation when available, ask one concise question for genuinely missing required fields, and relay agent clarifications and created cards instead of writing deliverables outside AMP.

## [1.0.18] - 2026-12-14

### Changed

- Added `get_xeo_site_report` to the tool reference (34 tools total).
- Updated the `marketing-brain` skill and tool reference to document `nextDocumentKey` / `previousDocumentKey` navigation alongside `nextBodyOffset` and `expectedVersion` when reading long Brain documents.

## [1.0.17] - 2026-12-12

### Fixed

- Claude now follows the pages of one Brain document before proposing an edit. If the version changes, Claude starts the read again so the edit preserves the latest text.

## [1.0.16] - 2026-12-10

### Changed

- The main guide's permissions table lists each permission by its short name and consent-screen wording only, for the directory's policy check. The short descriptions now say card and Brain changes are confirmed first, because agent chats start without a preview. Nothing the plugin does has changed.

## [1.0.15] - 2026-12-10

### Added

- Workspace admins who grant the Brain updates permission can change a Marketing Brain document or add a new one as text from Claude, always after a preview and confirmation. The marketing-brain skill covers the flow, including converting a file to text first when Claude can read it. The tool reference also catches up with the xEO site audit tools. The new tools appear once production serves them; existing connections keep working and simply do not offer them until then.

## [1.0.14] - 2026-12-10

### Changed

- The brand banner is removed, because the directory accepts only images the plugin needs. The guide and short description keep their Jam 7 brand wording from 1.0.13. Nothing the plugin does has changed.

## [1.0.13] - 2026-12-10

### Changed

- The listing now opens with a Jam 7 brand banner made from the official Jam 7 wordmark, and the main guide and short description follow Jam 7's brand messaging. Nothing the plugin does has changed.

## [1.0.12] - 2026-12-10

### Changed

- Wording only, for the directory's policy check: the tool reference names each permission by its consent-screen short name, because the dotted permission names read as web addresses. The main guide lists each short name with its permission. Nothing the plugin does has changed.

## [1.0.11] - 2026-12-10

### Changed

- Wording only, for the directory's policy check. No file names another file of this plugin or a field of its configuration, the tool reference no longer names the transport's protocol, the security policy now sits in the main guide, and the publisher's email address is no longer repeated outside the main guide. Nothing the plugin does has changed.

## [1.0.10] - 2026-12-10

### Changed

- Wording only, for the directory's policy check: no commands, and no web or email addresses outside the main guide. Nothing the plugin does has changed.

## [1.0.9] - 2026-12-04

### Changed

- Wording only: the change notes no longer write the icon's file path as code. Nothing the plugin does has changed.

## [1.0.8] - 2026-12-03

### Fixed

- The tool reference now lists the Solo plan's limit of 120 requests per connection per hour alongside Team, Scale and Enterprise.

## [1.0.7] - 2026-12-03

### Changed

- The listing icon is now a 1024 × 1024 image made from the official Jam 7 brand artwork, because the directory needs a square icon of 512 to 2048 px.

## [1.0.6] - 2026-12-03

### Changed

- The listing icon moved to the folder where the directory expects it. The image is unchanged.

## [1.0.5] - 2026-12-03

### Changed

- The documentation entry now points at AMP's public setup guide.

### Removed

- A second logo image that the plugin never used.

## [1.0.4] - 2026-11-26

### Changed

- The display name is now "Agentic Marketing Platform® by Jam 7" (was "AMP by Jam 7"). The plugin name is unchanged.

## [1.0.3] - 2026-11-26

### Changed

- The publisher is now named by its legal entity, Jam 7 Limited.

## [1.0.2] - 2026-11-18

### Fixed

- The `marketing-brain` skill sends Claude to `list_agents` only when the connection offers it. AMP requires agent chat permission for it and does not offer it to viewers.

## [1.0.1] - 2026-11-17

### Fixed

- The `review-and-update-cards` skill now tells Claude to send `cardId`, `expectedVersion` and `editRevision` on every `edit_card` call, as AMP requires.
- The `ask-amp-agents` skill now says an `ask_agent` turn starts as soon as it is sent, with no preview or confirmation step, so Claude sends only requests the user made.
- The `marketing-brain` skill no longer tells Claude to call `search_amp_mentions`, which AMP exposes only to an assistant's reference picker. Loose names are now resolved with `search_cards`, `list_agents` and `search_marketing_brain`.

### Changed

- The plugin moved from MIT to a proprietary Jam 7 licence. You may use the plugin, unmodified, with AMP; other copying, modification, redistribution or commercial use needs Jam 7's written permission.

## [1.0.0] - 2026-11-11

### Added

- First public release of the AMP by Jam 7 plugin for Claude: the AMP connector with OAuth sign-in, and six skills (`get-started`, `marketing-brain`, `board-and-card-status`, `create-card`, `review-and-update-cards` and `ask-amp-agents`).


