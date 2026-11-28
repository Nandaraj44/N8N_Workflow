# n8n Workflow Backup to GitHub

Run on a daily schedule, retrieve workflows from an n8n instance and create or update matching JSON files in a GitHub repository.

## Workflow exports

- `workflow.json` — Backup_Workflows_to_GitHub-OqAbckLOKG8nVjkF.json

## Requirements

n8n API and GitHub OAuth credentials; n8n API access to the source instance.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

Set the destination owner/repository and check GitHub permissions and commit behavior. The workflow is disabled in the public export to prevent unattended writes.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
