# ⚙️ n8n Workflow Notes

This document describes the recommended n8n workflow structure for the Telegram Lead Capture System.

The workflow has two branches:

1. Website form branch
2. Telegram bot branch

---

## 🌐 Website Branch

Recommended nodes:

```text
Webhook
Normalize Website Form
PostgreSQL: SELECT crm_process_web_lead(...)
Prepare Website Response
Respond to Webhook
IF Website Notify Owner
Send Website Owner Notification
IF Website Has Work Group
Send Website Work Group Notification
```

### Webhook Node

Recommended method:

```text
POST
```

Recommended demo path:

```text
lead-form
```

The final public demo URL should look like:

```text
https://n8n.example.com/webhook/lead-form
```

The checked-in [workflow placeholder](workflow-placeholder.json) uses `responseMode: responseNode`, an explicit HTTP 200 response with only `ok` and `message`, and a wildcard allowed origin. The demo response status is therefore not proof of successful lead processing: inspect the response body and verify persistence separately. Before production use, restrict origins to the intended client sites and define explicit error status handling; the current placeholder does not implement these checks.

Do not publish real production webhook URLs if the repository is public.

---

## 🧹 Normalize Website Form

Expected normalized object:

```json
{
  "source": "website_form",
  "client_slug": "demo-client",
  "product_type": "Steel pipe",
  "quantity": "100 pcs",
  "delivery_address": "Demo city",
  "customer_name": "Demo Customer",
  "customer_contact": "+7 000 000-00-00",
  "comment": "Demo comment",
  "page_url": "https://example.com",
  "user_agent": "Demo browser",
  "personal_data_agree": true,
  "privacy_policy_url": "https://example.com/privacy.html",
  "consent_url": "https://example.com/consent.html"
}
```

The normalization node also defaults a missing or empty `client_slug` to `demo-client`. This is a demo convenience, not client identification or authorization. Before using the workflow with multiple clients, require an explicit valid routing identifier and test that a synthetic request with the identifier omitted does not silently create a lead for the demo client.

The placeholder normalizes `personal_data_agree` to true only for the Boolean `true` or the string `"true"`. The checked-in [`crm_process_web_lead`](../sql/002_functions.sql) stores the input as `raw_data` but does not reject missing or false consent before inserting a lead. Before exposing this webhook, enforce consent on the server side when required by the form's policy. In an isolated demo, submit synthetic payloads with missing and false consent and verify both are rejected without a lead insert or notification; this is a pending acceptance check, not current behavior.

### PostgreSQL query example

Both SQL examples in this guide call functions that can change database state even though the outer statement is `SELECT`. Run them only against an isolated demo database with synthetic input; use ordinary read-only table queries to inspect existing leads or dialog state without submitting another request.

```sql
SELECT crm_process_web_lead(
  '{{ JSON.stringify($json).replace(/'/g, "''") }}'::jsonb
) AS result;
```

---

## 🤖 Telegram Branch

Recommended nodes:

```text
Telegram Trigger
IF: chat.type = private
Normalize Telegram Message
PostgreSQL: SELECT crm_process_tg_message(...)
Prepare Telegram Replies
Send Reply to User
IF Notify Owner
Send Owner Notification
IF Has Work Group
Send Work Group Notification
```

---

## 🔒 Important Telegram Filter

Process only private Telegram chats:

```text
message.chat.type = private
```

This prevents the bot from replying inside manager group chats. In an isolated demo, verify that a synthetic `private` chat reaches normalization while `group` and `supergroup` updates stop at the filter, before database writes or notifications. See the [setup checklist](../docs/setup-checklist.md) for the remaining workflow checks.

---

## 🧹 Normalize Telegram Message

Expected normalized object:

```json
{
  "source": "telegram_bot",
  "text": "MESSAGE_TEXT",
  "chat_id": "TELEGRAM_CHAT_ID",
  "user_id": "TELEGRAM_USER_ID",
  "username": "TELEGRAM_USERNAME",
  "first_name": "TELEGRAM_FIRST_NAME",
  "last_name": "TELEGRAM_LAST_NAME"
}
```

Example n8n Code node:

```js
const msg = $json.message || {};
const chat = msg.chat || {};
const from = msg.from || {};

return [{
  json: {
    source: 'telegram_bot',
    chat_id: chat.id,
    user_id: from.id || null,
    text: msg.text || '',
    username: from.username || chat.username || null,
    first_name: from.first_name || chat.first_name || null,
    last_name: from.last_name || chat.last_name || null
  }
}];
```

Before sending normalized input to PostgreSQL, reject or handle non-text and whitespace-only messages without advancing the dialog. The example maps missing text to an empty string, and the checked-in SQL function advances an active step without checking that the answer is nonblank. In an isolated demo, verify that an empty answer leaves the current step and lead count unchanged once validation is implemented.

### PostgreSQL query example

```sql
SELECT crm_process_tg_message(
  '{{ JSON.stringify($json).replace(/'/g, "''") }}'::jsonb
) AS result;
```

---

## 📤 Prepare Telegram Reply

The placeholder sends manager notifications in HTML parse mode, while `crm_process_web_lead` builds `owner_text` by concatenating form fields. Before enabling notifications, escape untrusted text for the chosen message format (or use plain text). Test with synthetic punctuation such as `A & B` and verify that the displayed text matches the input without a formatting error. This is a pending acceptance check, not a verified escaping guarantee.

In both connected placeholder branches, the group check is reached only through the true output of the `notify_owner` condition. When it is true, the owner-send node and group-ID check are separate downstream branches; no separate owner-ID guard precedes the owner send. Verify the intended owner-only, owner-plus-group and no-notification cases with synthetic destinations, and define the expected behavior if an owner ID is absent before activation.

Expected PostgreSQL result fields:

```json
{
  "ok": true,
  "public_message": "Thank you! Your request has been received.",
  "notify_owner": true,
  "owner_chat_id": "DEMO_OWNER_CHAT_ID",
  "owner_group_chat_id": "DEMO_GROUP_CHAT_ID",
  "owner_text": "Lead notification text"
}
```

---

## 🚫 Do Not Publish

Do not publish production exports containing:

- Telegram credentials IDs that identify a real n8n instance;
- real webhook IDs;
- real workflow instance IDs;
- real PostgreSQL credentials names;
- real chat IDs;
- real customer data;
- private domains or URLs.

For public GitHub repositories, use a cleaned demo workflow or documentation-only workflow notes.
