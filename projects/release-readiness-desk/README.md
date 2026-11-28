# Release Readiness Desk

Assess a release by coordinating intake, test, bug and dependency agents; recompute key counts in code; apply policy thresholds; generate and review a readiness memo; request approval before sending a release announcement.

## Workflow exports

- `bootstrap-release-data.json` — Release_Desk_-_one-time_sheet_setup-t7tCKaTy4qVPVQan.json
- `release-readiness.json` — Release_Readiness_Desk-lwvwwdWnfzVGWIeJ.json

## Requirements

Google Drive/Sheets, OpenRouter and Gmail credentials; n8n LangChain nodes. The bootstrap flow expects four CSV files and creates the Release Desk spreadsheet.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

Configure a release policy document and the data sheets before using the readiness workflow. The current thresholds are held in the workflow Hotfix, Minor and Major Rules nodes; the Drive policy document supplies additional context. The announcement email is sent only after the chat approval step. Both workflows are inactive by default. Sample CSVs and a policy example are in `sample-data/`.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
