# Credentials and data checklist

No credential secrets are stored in these workflow JSON files. Add credentials in n8n, then select them in the matching nodes.

| Integration | Projects |
|---|---|
| OpenRouter | feature-prioritization, finance-reporting, travel-planner, RAG assistant, release-readiness |
| OpenAI | daily digest, finance-reporting, travel-planner, RAG assistant, AI survey report |
| Google Sheets / Drive | daily digest, travel-planner, RAG assistant, release-readiness, AI survey report |
| Pinecone | finance-reporting, RAG assistant |
| Cohere | finance-reporting, RAG assistant |
| Slack | daily digest |
| Gmail | finance-reporting, LinkedIn poster, release-readiness, AI survey report |
| LinkedIn | LinkedIn poster |
| Brave Search | LinkedIn poster; community package `@brave/n8n-nodes-brave-search` |
| Anthropic | LinkedIn poster |
| GitHub / n8n API | workflow backup utility |

Values beginning `REPLACE_WITH_` are placeholders for account-specific resource IDs. The person, email, profile, channel, repository and dataset identifiers from the source exports have been removed or anonymized. `SampleCo` is fictional demo content.

Do not put API keys, OAuth tokens, exported n8n credential files, or real customer/employee data in the repository. A `.gitignore` is included for common local secret files.
