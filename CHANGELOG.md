# Changelog

All notable changes to this plugin are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [1.0.10] - 2026-12-10

### Changed

- The directory's policy check now refuses install and shell commands, settings and hook wording, and web or email addresses outside the README, changelog, licence and link fields. The README no longer gives install commands. The security policy and tool reference no longer give web or email addresses and point to the README for contacts instead. A setup skill no longer names sign-in secrets, and the manifests drop their schema links. Nothing the plugin does has changed.

## [1.0.9] - 2026-12-04

### Changed

- The changelog no longer writes the listing icon's file path as code. The plugin directory reads an image path written as code as something the plugin could run, and refused the version for it. Nothing the plugin does has changed.

## [1.0.8] - 2026-12-03

### Fixed

- The tool reference now lists the Solo plan's limit of 120 requests per connection per hour alongside Team, Scale and Enterprise.

## [1.0.7] - 2026-12-03

### Changed

- The listing icon is now a 1024 × 1024 image rendered from the official Jam 7 brand vector. The plugin directory needs a square icon of 512 to 2048 px, and the earlier 165 px image was too small to show.

## [1.0.6] - 2026-12-03

### Changed

- The listing icon moved into the plugin's manifest folder, where the plugin directory expects it. The image is unchanged.

## [1.0.5] - 2026-12-03

### Changed

- The documentation link now points at AMP's public setup guide.

### Removed

- A second, directory-form logo image that the plugin never used. The plugin's icon is unchanged.

## [1.0.4] - 2026-11-26

### Changed

- The plugin's display name is now "Agentic Marketing Platform® by Jam 7" (was "AMP by Jam 7"). The plugin name `amp-by-jam7` is unchanged.

## [1.0.3] - 2026-11-26

### Changed

- The publisher is now named by its legal entity, Jam 7 Limited, in the plugin manifest and the marketplace owner. The directory's name check read "Jam 7" as a look-alike of another publisher.

## [1.0.2] - 2026-11-18

### Fixed

- The `marketing-brain` skill sends Claude to `list_agents` only when the connection offers it. AMP requires agent chat permission for it and does not offer it to viewers.

## [1.0.1] - 2026-11-17

### Fixed

- The `review-and-update-cards` skill now tells Claude to send `cardId`, `expectedVersion` and `editRevision` on every `edit_card` call, as AMP requires.
- The `ask-amp-agents` skill now says an `ask_agent` turn starts as soon as it is sent, with no preview or confirmation step, so Claude sends only requests the user made.
- The `marketing-brain` skill no longer tells Claude to call `search_amp_mentions`. AMP exposes that tool only to an assistant's reference-picker UI, so Claude cannot call it. Loose names are now resolved with `search_cards`, `list_agents` and `search_marketing_brain`.

### Changed

- Licence changed from MIT to a proprietary Jam 7 licence. You may install and use the plugin, unmodified, with AMP; other copying, modification, redistribution or commercial use needs Jam 7's written permission.

## [1.0.0] - 2026-11-11

### Added

- First public release of the AMP by Jam 7 plugin for Claude.
- Connector configuration for the AMP remote MCP server, with OAuth sign-in.
- Six skills: `get-started`, `marketing-brain`, `board-and-card-status`, `create-card`, `review-and-update-cards` and `ask-amp-agents`.
- The `jam7` marketplace for the plugin.
