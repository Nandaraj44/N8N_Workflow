# Workflow review notes

- **Daily digest:** Four source agents feed a synthesizer. The Slack webhook responds to Slack URL verification; it is not an interactive `@mention` answer path. Slack posting, error alerts and run-state writes must be configured.
- **Travel planner:** The weather request has a fixed Lisbon date window; update it for a new destination and travel dates. The flow is built around the San Francisco–Lisbon route.
- **Finance report:** Monthly output is sent to the configured recipient without a review step. Use approved datasets and verify the recipient before activation.
- **LinkedIn poster:** Generated content can be posted publicly after email approval. Fill in only a profile approved for public use and test the approval path before activation.
- **Release readiness:** Code recomputes test, bug and dependency counts; thresholds are in the workflow's release-type rule nodes. The release announcement requires chat approval before email send.
- **GitHub backup:** The scheduled utility writes files to a GitHub repository. Configure a limited-scope credential and target repo before enabling.
- **AI survey report:** The scheduled flow downloads a survey file, computes unweighted statistics, runs analyst/critic checks, builds a PDF and emails it. Configure the Drive file, recipient and schedule; verify the dataset columns and review the report before enabling.
- All supplied workflow exports are inactive. Sample datasets and documents are synthetic examples.
