# RAG Knowledge Assistant

Ingest files from Google Drive into two Pinecone indexes (external market knowledge and internal business knowledge), then answer business-metric questions from the internal index.

## Workflow exports

- `ingest-external-knowledge.json` — External_Data_Injust-3PO1bWzMitvRQk9Y.json
- `ingest-internal-knowledge.json` — RAG_Document_Injust-VHli911VPjnYDVod.json
- `query-knowledge.json` — RAG_Query-o8MHABHGBNEoIJQK.json

## Requirements

Google Drive, Pinecone, OpenAI embeddings, OpenRouter chat model and Cohere reranker credentials; n8n LangChain nodes.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

The two ingestion exports differ by target index. Set the same index names in ingestion and query flows where data must be searchable. Confirm document permissions and allowed data before embedding.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
