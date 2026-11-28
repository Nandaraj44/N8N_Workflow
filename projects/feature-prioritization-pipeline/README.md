# Feature Prioritization Pipeline

Turn a product decision brief into a prioritization recommendation through a Planner → Analyzer → Critic → Reviser agent chain. The workflow contains a default B2B SaaS scenario and requests explicit scoring, capacity checks and critique.

## Workflow exports

- `workflow.json` — Feature_Prioritization_Pipeline-0QfF5TG1yvsXCRRB.json

## Requirements

OpenRouter credentials and n8n LangChain nodes.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

Chat-triggered workflow. Review its prompts and scoring assumptions before using recommendations for roadmap decisions.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
