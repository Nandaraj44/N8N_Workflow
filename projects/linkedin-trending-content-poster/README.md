# LinkedIn Trending Content Poster

Search weekday trending news, draft a LinkedIn post, request email approval, publish only after approval, and record post history / daily limits.

## Workflow exports

- `workflow.json` — LinkedIn_Trending_Content_Poster-dvsXzVm4Q6VGBLvf.json

## Requirements

Brave Search community node, Anthropic, Gmail and LinkedIn credentials.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

Profile details and recipient are replaced with placeholders. Posting is a public external action; keep inactive until the profile, approval recipient, content review and rate limits are configured.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
