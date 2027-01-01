# Showcase Script

Use this short script when presenting the project. Before any interactive demo, follow the [setup checklist](setup-checklist.md) and use an isolated database, a demo client, and a test-only Telegram destination. If these are unavailable, present only [screenshots](demo-screenshots.md) that have passed privacy review rather than sending a real lead.

## 1. Goal

Show how a simple web form can become a structured request flow.

## 2. Flow

1. Open the form with the demo client configuration.
2. Record the demo lead count after setup and before submitting one synthetic request using placeholder contact details and a neutral marker in the comment. The [seed script](../sql/003_demo_data.sql) already calls the website lead function once; a newly seeded database is not an empty lead list, and returned notification metadata from that SQL call is not a sent Telegram message.
3. Show the public response body and the matching demo lead row in PostgreSQL. Verify the count increased by one and the marker matches; HTTP 200 alone does not establish success.
4. Show the test-only manager notification, if that branch is configured; verify it refers to the same synthetic request. If delivery was not tested, label it untested rather than reusing an unrelated notification.
5. Explain the alternative private-chat Telegram flow and how the client configuration can be reused. For a rejected synthetic request, follow the negative check in [public demo notes](public-demo-notes.md).

## 3. Key Points

- Clear user entry point.
- Structured request handling.
- Simple manager workflow.
- Easy project adaptation.
- Public-safe sample data.
