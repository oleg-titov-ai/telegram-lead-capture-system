# 🔐 Security Notes

This repository is designed as a public demo / portfolio project.

It must never contain production secrets, real customer data, private URLs, or real infrastructure details.

---

## 🚫 Never Commit

Do not commit:

- Telegram bot tokens
- n8n credentials
- PostgreSQL passwords
- PostgreSQL connection strings with passwords
- real Telegram `chat_id` values
- real manager group IDs
- private webhook URLs
- production domains if they are not intended for public use
- server IP addresses
- `.env` files with real values
- exported n8n credentials
- customer names
- real phone numbers
- real emails
- real leads
- database backups

---

## ✅ Safe Public Placeholders

Use placeholders like:

```text
https://example.com
https://n8n.example.com/webhook/lead-form
@demo_lead_bot
DEMO_OWNER_CHAT_ID
DEMO_GROUP_CHAT_ID
demo-client
demo@example.com
+7 000 000-00-00
CHANGE_ME_LOCALLY
```

---

## 🧪 Before Making Repository Public

Run a manual check for these keywords:

```text
token
password
secret
credential
chat_id
webhook
instanceId
versionId
.env
postgres
telegram
http
https
```

Also search for:

```text
real domains
server IP addresses
client names
phone numbers
email addresses
private company data
```

Review recent commit history as well as the current tree so removed secrets or real lead exports are not overlooked.

Confirm any demo webhook payload contains only synthetic names, phone numbers, emails, and client identifiers before committing it.

Confirm example domains and webhook URLs resolve only to neutral demo placeholders, never production infrastructure.

Confirm demo form fixtures and screenshots use the same synthetic contact set so no real lead data is mixed into examples. The [widget](../website/lead-widget.html) also submits `window.location.href` as `page_url` and `navigator.userAgent` as `user_agent`; review URL query strings, fragments and browser metadata separately. Use a neutral demo page and avoid including session identifiers or copied browser metadata in public payload examples.

Confirm sample webhook headers use placeholders and do not reveal production authentication or tracing values.

Confirm demo error examples contain generic messages and never copy raw database or workflow exceptions into public screenshots.

Confirm demo execution logs are scrubbed of real chat IDs, webhook URLs, and database connection details before publication.

The [demo schema](../sql/001_schema.sql) includes `leads.raw_data` as JSONB in addition to normalized contact fields; `crm_process_web_lead` stores the supplied input there. Redacting only the visible contact columns is not sufficient for a safe export. Use an isolated synthetic database for portfolio evidence, and inspect nested JSON, dialog state, and notification text as separate sources of identifiers before sharing.

Confirm published screenshots contain no notification previews, browser profiles, or other incidental account metadata.

---

## 🧩 n8n Export Rules

Public n8n workflow exports should not include:

- `credentials`
- `webhookId`
- real credential names
- production workflow IDs
- private instance IDs
- real chat IDs
- private URLs

Use [`n8n/workflow-placeholder.json`](../n8n/workflow-placeholder.json) as a public demo placeholder, not a production backup. Review exports locally for node parameters, pinned data, execution samples, and credential references; do not attach the original export or raw scan results to a public issue or pull request.

---

## 🧯 If a Secret Was Committed

If a real token or password was committed by mistake:

1. Revoke or rotate the token immediately.
2. Change the password locally / in the service dashboard.
3. Remove the secret from the repository.
4. Treat the old secret as compromised.

Do not rely only on deleting the file from GitHub history.
