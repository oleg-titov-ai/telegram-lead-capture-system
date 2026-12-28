# Public Demo Notes

Use this note when preparing a public demo of the repository.

## Demo Goals

- Follow the [showcase script](showcase-script.md) using an isolated demo workflow and synthetic form submission. Record the public webhook result, stored demo lead, and test-only notification outcome separately; a successful form response is not proof that the manager notification was delivered. Never send a demonstration to a real customer or production group.
- Include a negative synthetic check with an unknown or inactive demo client slug. The SQL function returns `ok=false` before inserting a lead for those cases; the current workflow can still return HTTP 200. Compare demo lead counts before and after the rejected submission and confirm no test notification is produced. Record observed results separately from the expected behavior.
- Treat missing or false consent as a separate pending acceptance test. The SQL function currently checks the client but does not enforce consent before insertion; a successful unknown-client test does not establish consent validation. See [workflow notes](../n8n/workflow-notes.md) and keep the public webhook inactive until the required rejection behavior has been implemented and verified locally.
- Explain the system architecture.
- Keep setup steps understandable.
- Use demo values only.
- Keep privacy notes visible.

## Before Sharing

- Check that the README is current.
- Check that examples are generic.
- Check that screenshots do not reveal real leads.
- Check that setup notes match the current workflow. If a local integration is unavailable, use reviewed screenshots and label the untested step rather than implying a live demonstration succeeded.
