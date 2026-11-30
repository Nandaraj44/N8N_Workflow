# AI Survey Insight Report

Turn a survey spreadsheet into a fact-checked PDF report and email it to a configured recipient. The workflow computes descriptive statistics in code, asks an analyst agent to draft cited findings, checks the claims deterministically, then sends the finished PDF.

## Workflow export

- `workflow.json` — sanitized n8n workflow export, inactive by default

## Flow

1. A Schedule Trigger starts the run. Configure its interval in n8n before activation.
2. Google Drive downloads the selected survey file.
3. CSV/TSV/TXT files go directly to the statistics code; other files use the Excel extraction node.
4. The statistics node calculates respondent counts, shares, comparison groups and fact IDs from the input data.
5. The analyst agent drafts findings with citations to those fact IDs. A code node checks citations, values, bases, group sizes and causal phrasing.
6. The critic reviews the checked draft and returns structured verdicts. A final deterministic gate removes any finding that still fails validation.
7. A code node builds a PDF report with charts, findings and an audit section, then Gmail emails the PDF.

## Requirements

- n8n with built-in Schedule Trigger, Google Drive, IF, Code, Extract From File, Gmail and LangChain Agent / OpenAI Chat Model / Structured Output Parser nodes.
- Google Drive, OpenAI and Gmail credentials configured in n8n.
- A survey file in Google Drive with columns expected by the statistics code. The workflow's analysis questions and column mappings are tailored to the example developer AI tools survey; adapt the code and prompts for a different questionnaire.

## Setup

1. Import `workflow.json` into n8n. It is inactive by default.
2. Connect your Google Drive and OpenAI credentials to their nodes and connect Gmail to the Email PDF Report node.
3. Replace `REPLACE_WITH_GOOGLE_DRIVE_FILE_ID` and `REPLACE_WITH_REPORT_RECIPIENT_EMAIL` in the node settings.
4. Select a survey file that the workflow is designed to analyze. Confirm its schema, column names, response categories, sample sizes and question definitions against the Compute Survey Statistics code and agent prompts.
5. Configure the Schedule Trigger and review the generated PDF and email recipient with a manual run before enabling the schedule.

## Important behavior

- The workflow emails a report as an external side effect. Keep it disabled until the recipient and data handling are reviewed.
- Deterministic checks reduce unsupported-number and citation errors; they do not prove that a survey question or interpretation is appropriate. Review the report before using it for decisions.
- Counts and shares are unweighted. The workflow's thresholds and column mappings are specific to the original survey design. Small groups and causal claims are intentionally excluded.
- No survey data or credentials are bundled in this project.