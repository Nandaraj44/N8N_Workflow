# Before publishing

- [ ] Confirm you have rights to publish every workflow, prompt, sample file and included data.
- [ ] Review `git diff` and search for secrets, emails, internal hostnames, Google resource IDs, Slack IDs and personal profile content.
- [ ] Confirm every workflow JSON is inactive and contains no credential values.
- [ ] Replace only placeholders in your own n8n instance; do not commit actual IDs or tokens.
- [ ] Choose and add a license if you want others to reuse the work. No license is included because ownership/redistribution terms were not specified.
- [ ] Keep the GitHub repository private until the review is complete; changing repository visibility is a separate GitHub action.
- [ ] Create a release or publish the repository only after review.

The workflow exports here are sanitized, inactive copies. Original exports are kept only in the ignored local `.local/source-exports/` directory and are not part of the publishable tree.
