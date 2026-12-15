---
name: review-and-update-cards
description: "Act on existing AMP cards with preview and confirmation: review work and approve or request changes, move a card to another stage, comment, edit a card's brief or fields, nudge stalled work, or (workspace admins only) archive or permanently delete a card. Use when the user wants to change a card rather than just read it."
---

# Review and update cards

Every write here is confirmed first. The first call changes nothing and returns a preview. Show the preview, STOP and wait for the user's explicit reply, and only in a later turn after the user agrees repeat the exact same arguments plus the returned `confirmationToken`. Members can create, read and update cards; viewers have read-only access; archiving and permanently deleting cards are restricted to workspace admins who granted the Card deletion permission.

Review a card

1. Call `get_card_review` with the `cardId` to read the work awaiting review, the previous version, quality evidence and review history. Summarise it for the user.
2. Call `decide_card_review` with `cardId`, `decision` (`approve` or `request_changes`), the `reviewIdentity` from step 1, and a `reason` when requesting changes. Confirm as above.

Move a card

- Call `get_card` for the current version, then `move_card` with `cardId`, `toStage` and `expectedVersion`. Add a `note` with rework instructions only when moving back to an earlier stage. Cards waiting on a review are decided with `decide_card_review`, not moved.

Comment

- Call `comment_on_card` with `cardId` and the `comment` text. The comment is posted as the user.

Edit details

- Call `get_card_edit_options` first for the current values, `expectedVersion` and `editRevision`. Then call `edit_card` with the required `cardId`, `expectedVersion` and `editRevision` on every call, plus only the fields you are changing; `customFields` is a patch, and null clears an optional field. Show the before and after values from the preview. Editing can supersede a pending review, so tell the user. It cannot change ownership, stage or card documents.

Nudge stalled work

- Call `find_cards` to get the exact in-flight card id and version, then `nudge_card` with `cardId` and `expectedVersion`. A nudge wakes the stage's assigned agent sooner; it never assigns, completes or moves the card. Use `allowAdminReenable` only if the user is a workspace admin and explicitly asks.

Archive a card (workspace admins only)

- Call `get_card` first for the current `cardId` and `version`, then call `archive_card` with `cardId` and `expectedVersion` (no `confirmationToken`) to preview. Show the preview clearly (archiving removes the card from active boards and settles pending approvals, and a workspace admin can restore it in AMP), STOP and wait for the user's explicit reply, then call `archive_card` again with the same `cardId`, `expectedVersion` and `confirmationToken`. Only one card can be archived per confirmation; never bulk-archive.

Permanently delete a card (workspace admins only)

- Call `get_card` first for the current `cardId` and `version`, then call `delete_card` with `cardId` and `expectedVersion` (no `confirmationToken`) to preview. Warn clearly in the preview that permanent deletion removes the card and its artifacts and cannot be undone, STOP and wait for the user's explicit reply, then call `delete_card` again with the same `cardId`, `expectedVersion` and `confirmationToken`. Only one card can be deleted per confirmation; never bulk-delete cards, and refuse any request to delete all or multiple cards at once.

Rules:

- If a version conflict is returned, re-read the card and show the user what changed before trying again.
- Approving, requesting changes and moving cards change live work. Make the consequence clear in the preview you show.
- Never confirm `archive_card` or `delete_card` in the same turn as the preview, and never bulk-delete or bulk-archive cards. If a non-admin asks to archive or delete a card, explain that only a workspace admin with the Card deletion permission can do that (or ask a workspace admin in AMP).
