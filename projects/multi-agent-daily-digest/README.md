# Multi-Agent Daily Digest

Build a personalized daily digest from email, calendar, Slack and Jira. Four source agents run in parallel; a synthesizer deduplicates, prioritizes and posts to Slack. Includes preflight validation, source health, prior-run state and failure alerts.

## Workflow exports

- `workflow.json` — Multi-Agent Daily Digest.json

## Requirements

Google Sheets, OpenAI, Slack; n8n built-in AI nodes; public HTTPS endpoint only if enabling the Slack Events API webhook.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

The webhook path returns Slack URL-verification challenges. This workflow is a scheduled digest; it does not route @mentions into an interactive Q&A response. All project exports are inactive by default.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
