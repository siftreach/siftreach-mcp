# SiftReach Remote MCP Tool Reference (Stage-Only)

Endpoint: `https://app.siftreach.com/api/mcp` (Streamable HTTP, OAuth 2.1 with PKCE `S256`).

Default assistant OAuth scopes (`read`, `write:leads`, `write:drafts`, `write:workspace`) expose **21 stage-only tools** with `destructiveHint: false` and `openWorldHint: false`. No tool can send live SMTP email or hard-delete workspace data.

## Read Tools (`read` scope)

All 9 read tools have `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`:

- `list_projects`: List authorized projects, slugs, and direct review URLs.
- `get_project_context`: Load ICP, active segments, active templates, prioritized Notebook rules, outreach counts, and `recommendedActions`.
- `get_project_overview`: Inspect 7-day sent counts, human replies, warm/hot leads, ready leads, and follow-ups due.
- `list_leads`: Search and filter leads by tab (`all`, `ready`, `contacted`, `archived`), status, segment, channel, or minimum fit score.
- `get_lead_details`: Read a lead's contact details, hooks, staged drafts, observations, and full email thread.
- `list_outreach_queue`: Preview eligible leads for `fresh`, `nudge`, `new_angle`, or `direct` outreach modes.
- `list_mail_threads`: List conversations by tab (`replies`, `sent`, `direct`, `bounced`), optionally filtered to `waitingOnly` or `unreadOnly`.
- `get_notebook`: Inspect active project rules, active global rules, pending suggestions, and recent observations.
- `get_job_status`: Poll status of a background workspace job by ID.

## Lead & Draft Staging Tools (`write:leads`, `write:drafts`)

All staging tools have `readOnlyHint: false`, `destructiveHint: false`, `openWorldHint: false`:

- `upsert_leads` (`write:leads`): Import or update 1 to 50 researched or trigger-signal prospects (with optional `whyNowSignal`, `whyNowSourceUrl`, and inline `draftSubject`, `draftBody`, and `templateId`) in one call, with automatic deduplication, `do_not_contact` protection, live quality benchmarks, and `reviewUrl` handoffs.
- `stage_lead_draft` (`write:drafts`): Stage 1 to 50 `initial` or `thread` drafts for human review (pass `drafts: [...]` for batch mode or top-level `leadId` + `body` for single mode) with live cold-email or DM benchmark checks.
- `update_or_archive_lead` (`write:leads`): Update or archive 1 to 50 leads (contact info, fit score, segment, or status/archive reason) in one call via `updates: [...]` or single-lead `leadId` + `patch`.
- `mark_direct_outreach_done` (`write:leads`): Record 1 to 50 manual direct contact-form, LinkedIn, social, or WhatsApp messages sent outside SiftReach (`items: [...]` or single mode).
- `log_lead_note` (`write:leads`): Record 1 to 50 manual outreach observations or follow-up notes (`notes: [...]` or single mode).

## Workspace & Notebook Tools (`write:workspace`)

All workspace tools have `readOnlyHint: false`, `destructiveHint: false`, `openWorldHint: false`:

- `update_project_settings`: Update ICP targeting, product summary, regions, exclusions, offer/proof, or outreach goal.
- `create_segment` / `update_segment`: Create, edit, or pause (`isActive: false`) audience segments.
- `create_template` / `update_template`: Create, edit, or pause outreach templates with live benchmark scoring (protects user-edited and sent templates unless `confirmOverwrite: true` after explicit confirmation).
- `save_notebook_rule` / `update_notebook_rule`: Save (1 to 25 rules in one call via `rules: [...]` or single `rule`), edit, approve, or retire Notebook rules (which strictly override templates).
