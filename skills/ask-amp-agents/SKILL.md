---
name: ask-amp-agents
description: Ask a named AMP agent a question, brainstorm ideas or get feedback on a card from Claude. For website xEO reports use xeo-site-report.
---

# Ask AMP agents

For a skill or workflow request, use `run-amp-skill` before considering an agent handoff. For a website xEO report, follow `xeo-site-report` directly. Only involve an AMP agent if the user explicitly asks for that agent’s input.

1. Call `list_agents` to see which AMP agents the user can talk to and what each does. Pick the agent that matches the request, or ask the user if several fit.
2. Call `ask_agent` with the `message`, the `agent` name and, if the request is about one card, its `cardId`. Pass a new `requestId` so a network retry does not start a duplicate paid turn. To continue an earlier conversation, pass its `conversationId` instead of starting a new one.
3. If the status is `working`, keep the `replyHandle`, share the conversation link when available and stop. The AMP view can refresh itself. When the user asks for an update, respect `pollIntervalMs` and call `get_agent_reply` once with that handle. Apply the same rule after recovery. Never loop or resend the request.
4. Relay the agent's reply faithfully and say which agent answered. If the reply includes created or referenced cards, report each card's number and title and where to find it in AMP. If the agent asks a clarifying question (such as target persona or deadline), relay it to the user and continue the same `conversationId` with their answer. If the reply says the agent is waiting for the user's decision in AMP, tell the user where to find the card in AMP; do not answer the decision on their behalf.

Recovery and control:

- Lost a response? Call `recover_agent_reply` with the original `requestId`; it does not start a new paid turn.
- Can't find an earlier conversation? `list_agent_conversations` lists the user's recent MCP conversations with reply handles.
- To stop work the user no longer wants, call `cancel_agent_reply` with the `replyHandle`. Completed work is not undone.

Rules:

- When the user asks AMP to write, draft or produce a new marketing deliverable (such as a blog, post, email or campaign asset) and `create_card` is available, prefer the create-card workflow (`get_card_create_options` then `create_card` with preview and confirmation) before calling `ask_agent`. If an agent cannot start without missing required details or without a card, relay its question or guidance instead of writing the deliverable yourself outside AMP.
- Each `ask_agent` call is a real agent turn that uses the workspace's normal usage allowance, and it starts as soon as you send it. Unlike card changes, there is no preview or confirmation step, so send only a request the user actually made. Don't send speculative or duplicate messages.
- Agents work with their own AMP tools and may research the public web. When a marketing deliverable needs them, such as a blog post or social post, an agent can also create featured and supporting images for it; those images are attached to the card and reviewed and approved by people in AMP. AMP is not a standalone image generator, so don't use it to make images that aren't part of a marketing deliverable. Tell the user if a reply will take a while, and offer to check back.
- Agents act as the user in AMP; AMP's approvals and permissions still apply.
