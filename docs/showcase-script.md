# Showcase Script

Use this short script when presenting the project. Before any interactive demo, follow the [setup checklist](setup-checklist.md) and use an isolated database, a demo client, and a test-only Telegram destination. If these are unavailable, present only [screenshots](demo-screenshots.md) that have passed privacy review rather than sending a real lead.

## 1. Goal

Show how a simple web form can become a structured request flow.

## 2. Flow

1. Open the form with the demo client configuration.
2. Submit one synthetic request using placeholder contact details.
3. Show the public response and matching demo lead row in PostgreSQL.
4. Show the test-only manager notification, if that branch is configured; verify it refers to the same synthetic request.
5. Explain the alternative private-chat Telegram flow and how the client configuration can be reused.

## 3. Key Points

- Clear user entry point.
- Structured request handling.
- Simple manager workflow.
- Easy project adaptation.
- Public-safe sample data.
