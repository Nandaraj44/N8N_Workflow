# Accessible Multi-Agent Travel Planner

Coordinate an accessible travel plan with specialist agents for flight selection, hotel selection, itinerary assembly and constraint checking.

## Workflow exports

- `workflow.json` — Multi_Agent_Workflow-I6l8ma0yQ8vEAFzZ.json

## Requirements

OpenRouter/OpenAI credentials and Google Sheets credentials for flight and hotel data. The weather lookup uses the public Open-Meteo archive API.

## Setup

1. Import the JSON file(s) into your n8n instance. Every exported workflow is inactive; enable only after configuration and review.
2. Create credentials in n8n and assign them to the nodes. Credential values are not included in these exports.
3. Replace every REPLACE_WITH_... value with your own resource ID, channel, profile or index. Reconnect Google Sheets, Drive, Pinecone, GitHub and other resource selectors in the node UI as needed.
4. Review schedules, recipients, data permissions and any external write/post actions before activation.
5. Run a manual execution with non-sensitive sample data and inspect the output before enabling the trigger.

## Project notes

The flow currently supports the San Francisco–Lisbon scenario and has a fixed Lisbon weather query window. Update the weather request before using it for other dates or destinations.

## Portability

These exports are sanitized templates. They do not include credentials, personal resource IDs or run history. They may need node-version adjustments for your n8n instance. See the repository root README for the overall project index and publishing checklist.
