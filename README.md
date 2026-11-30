# n8n Workflow Projects

A collection of independently documented n8n automation projects. Each folder under `projects/` contains importable workflow JSON exports and project-specific setup instructions. Integrations use credential placeholders so you can connect your own accounts in n8n.

## Projects

| Project | What it does | Primary integrations |
|---|---|---|
| [Multi-Agent Daily Digest](projects/multi-agent-daily-digest/README.md) | Parallel email, calendar, Slack and Jira agents; synthesis, Slack delivery, state and error alerts | Google Sheets, OpenAI, Slack |
| [Feature Prioritization Pipeline](projects/feature-prioritization-pipeline/README.md) | Planner, analyzer, critic and reviser turn a decision brief into a recommendation | OpenRouter |
| [Finance Reporting Agent](projects/finance-reporting-agent/README.md) | Monthly report from internal metrics and external market context | Pinecone, OpenRouter, OpenAI, Cohere, Gmail |
| [LinkedIn Trending Content Poster](projects/linkedin-trending-content-poster/README.md) | Draft, request approval and publish approved posts | Brave Search, Anthropic, Gmail, LinkedIn |
| [Accessible Multi-Agent Travel Planner](projects/multi-agent-travel-planner/README.md) | Coordinate flight, hotel and itinerary recommendations with accessibility checks | Google Sheets, OpenRouter, OpenAI, Open-Meteo |
| [RAG Knowledge Assistant](projects/rag-knowledge-assistant/README.md) | Ingest Drive documents to vector indexes and answer questions from retrieved context | Google Drive, Pinecone, OpenAI, OpenRouter, Cohere |
| [Release Readiness Desk](projects/release-readiness-desk/README.md) | Verify release data, apply policy, review a readiness memo and request approval | Google Drive, Google Sheets, OpenRouter, Gmail |
| [AI Survey Insight Report](projects/ai-survey-insight-report/README.md) | Compute survey statistics, draft and verify cited findings, build a PDF and email the report | Google Drive, OpenAI, Gmail |
| [n8n Workflow Backup to GitHub](projects/workflow-backup-to-github/README.md) | Scheduled export of workflows to a GitHub repository | n8n API, GitHub |

## Importing a workflow

1. Open the selected project README and configure its resources and credentials.
2. In n8n, import the project’s `workflow.json` (or named multi-workflow exports) from file.
3. Reconnect credentials and replace `REPLACE_WITH_...` values.
4. Review node packages, schedules, recipients, access scopes and external side effects.
5. Execute manually with sample data. Enable triggers only after the output and recipients are correct.

## Publication and safety

These files are sanitized templates: credential references and private resource IDs were removed, personal email/profile details were replaced, and workflows are inactive by default. Sample datasets are synthetic. Still review the diff and scan for organization-specific information before making the repository public. No license is included; choose a license only if you have the rights to publish these workflows and supporting materials.

This repository contains workflow definitions, not a hosted app. n8n version, installed node packages, external accounts, data sources and credentials are managed by each user.
