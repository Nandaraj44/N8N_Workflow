# Sample dataset guide

This fictional PM/TPM dataset is designed for the Multi-Agent Daily Digest n8n assignment. Sample date: 27 Nov 2026, Asia/Kolkata. The user is Maya Rao, Senior Product Manager for Payments. No real personal data or credentials are included.

## Included files
- `orchestrator_config.csv`: single source of truth for persona, enabled feeds, timezone, output channel and state mode.
- `email.csv`, `calendar.csv`, `slack.csv`, `jira.csv`: four independent source feeds with 4, 4, 5 and 5 records.
- `previous_state.csv`: prior run keys for new-versus-recurring item detection.
- `source_status_demo.csv`: optional failure simulation; Jira returns a mock 503 while other sources succeed.
- `agent_contracts.csv`: focused system prompt, input contract and output shape for four specialist agents and synthesizer.
- `expected_digest.csv`: reference prioritized outcome.

## Suggested n8n flow
Read config -> preflight validation -> create run timestamp/session ID -> fan out enabled feeds in parallel -> source-specific agents -> normalize JSON responses (failed/empty becomes status with empty items) -> merge -> synthesizer -> Slack/email/webhook output. Add an error workflow that logs failed node and error message. Use `item_key` for cross-source deduplication while retaining all `source_ids`.

## Teaching scenarios
`REL-204` is the top launch blocker across email, Slack and Jira; one action should retain all references. `API-118` is a decision needed by 15:00. Calendar has overlapping events CAL-702 and CAL-703 at 11:30. `MET-055` and `VND-077` are new in prior-run comparison. The source status demo should still yield a partial digest and name Jira as unavailable.

Credentials are intentionally placeholders: connect your own n8n credential and map `#pm-daily-digest` to a real channel only in your environment.
