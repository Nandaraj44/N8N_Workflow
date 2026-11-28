# Finance Reporting Agent

Generate a monthly financial standing report by retrieving internal product performance and external market context, reranking retrieved material, then emailing the report.

## Workflow exports

- `workflow.json` — Finance_Reporting_Agent-cLYC7EtDeJZsJ5ld.json

## Requirements

OpenRouter, OpenAI embeddings, Pinecone, Cohere reranking and Gmail credentials; separate internal and external Pinecone indexes.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

The workflow is scheduled monthly. Configure the recipient and verify that the internal and external knowledge bases contain approved material. It emails the report without a review/approval step.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
