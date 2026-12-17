---
name: xeo-site-report
description: Use for a website xEO report, site audit, site score or AI search visibility check, such as "do a xeo report for jam7.com". Claude works with the user on buyer questions and recommendations. AMP supplies measurements and report files.
---

# Run an xEO site report with AMP

Work with the user in this conversation. Keep the audit in AMP. Do not send the site report to `ask_agent`, create a card or substitute a web search. For a draft on an existing card, use `get_card_xeo_report` instead.

1. Check that this connection offers `get_xeo_site_audit` and `get_xeo_site_report`. If either is missing, use `get_workspace_context` to identify the workspace and check card read access. Explain which capability is missing. Suggest connecting with card read access or refreshing the plugin's tool list if access is already granted. Stop before requesting paid work.
2. When available, call `get_skill_guide` with `skill` set to `xeo-site-audit`. Use its portable instructions for the analysis. Use the supplied domain and market. If the domain is missing, check the approved Marketing Brain or ask the user.
3. Read `get_xeo_site_audit` by domain first, or by the exact `auditId` when resuming. Use a matching completed audit at no extra cost. State its date, market and scoring version. Label historical results and keep their original scores. If there is no saved result for the domain and the tool is available, check `get_xeo_health_check` with `includeClientReport` false for work already in progress. An access error is not an empty result.
4. For a new audit, check that `score_xeo_site` is available. Otherwise explain that a member or admin needs to grant site audit access. Use the user's brief and approved audience and competitor evidence to propose public buyer questions and rivals. Keep private details out of those questions. Send the domain, questions and a new `requestId` to `score_xeo_site` with the agreed inputs, without a confirmation token. Show the preview and questions, keeping the token private. Only after explicit approval, repeat the exact request with the returned `confirmationToken`. If the user changes the scope, get a new preview with a new request ID. AMP may return a matching audit directly.
5. Keep the returned `auditId` for follow-up. For queued or running work, report the phase. Use host task completion when available. Otherwise check once by that ID after the returned `pollIntervalMs` if present and the host can wait. If still pending, stop and offer to resume that same audit later. Never repeatedly open status views, restart the audit or poll agent chat. On failure, explain the next step.
6. For a completed audit call `get_xeo_site_report` with that exact `auditId`. Share the original HTML report and written strategy. Explain the strongest findings, evidence gaps and priority fixes in the user's context. Separate your recommendations from AMP's measurements. Never invent scores or citations.
