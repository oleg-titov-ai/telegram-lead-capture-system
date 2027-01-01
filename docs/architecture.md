# 🧩 Architecture

This project documents two lead capture flows. The diagrams describe the recommended integration; use the [n8n workflow notes](../n8n/workflow-notes.md) for node order, webhook method, response preparation, and the private-chat filter. Verify both branches locally before treating the diagrams as a tested deployment:

1. Website form flow
2. Telegram bot dialog flow

---

## 🌐 Website Form Flow

```text
Website lead form
        ↓
n8n POST Webhook
        ↓
Normalize website form data
        ↓
PostgreSQL function crm_process_web_lead()
        ↓
Save valid lead in PostgreSQL
        ↓
Prepare and return public response to website
        ↓
If requested by result: notify owner / configured manager group
```

### Main idea

A customer submits a website form. n8n receives the request, normalizes the data, sends it to PostgreSQL, and returns a public response to the website. If the lead is accepted, the workflow may notify the owner and/or manager group.

The [demo widget](../website/lead-widget.html) parses the response as JSON and resets the form only when the response's `ok` field is truthy; it does not check the HTTP status separately. For local integration tests, return an explicit boolean `ok` and a public-safe message, and verify that rejection, malformed JSON, and network failure leave the entered synthetic fields intact. Prevent duplicate processing on the server rather than relying on the widget to disable repeated submissions.

The current [`crm_process_web_lead`](../sql/002_functions.sql) checks that the client exists and is active, then inserts the lead and its raw input. It does not enforce consent, required-field validation, or HTML escaping of notification text. Each accepted call inserts a lead; the function does not implement a request-id deduplication check. Treat these as pending server-side acceptance criteria, including replaying one synthetic submission after a simulated response failure, before enabling public submissions.

---

## 🤖 Telegram Bot Flow

```text
Website Telegram button
        ↓
Telegram bot /start client_slug
        ↓
n8n Telegram Trigger
        ↓
Filter: private chat only
        ↓
Normalize Telegram message
        ↓
PostgreSQL function crm_process_tg_message()
        ↓
Save dialog state / save lead
        ↓
Send reply to customer
        ↓
If requested by result: notify owner / configured manager group
```

### Main idea

A customer clicks the Telegram button on the website. The bot starts with `/start client_slug`, asks short questions, stores dialog state in PostgreSQL, creates a lead, and notifies managers.

The current start-command parser matches the `/start` prefix and removes occurrences of that text to derive the client slug; it does not validate an exact command token. Before multi-client deployment, define exact parsing and test valid `/start demo-client`, bare `/start`, and malformed prefix input such as `/startdemo-client` using synthetic dialogs; malformed commands must not accidentally reset or advance a dialog.

The current [`crm_process_tg_message`](../sql/002_functions.sql) resets an existing dialog for the same client and chat when `/start` with that client slug is repeated. For subsequent messages it selects the most recently updated incomplete dialog for the chat, regardless of client. This can leave older incomplete dialogs eligible after a newer one finishes; before multi-client deployment, define explicit dialog-switching and expiry behavior and test with two synthetic clients in one test chat. The function also rechecks client activity before advancing an existing dialog. If a client becomes inactive mid-dialog, it returns an unavailable-channel message without completing or clearing the dialog; reactivation may therefore make that dialog eligible again. Verify this transition with synthetic records before treating deactivation as cancellation.

---

## 🗄️ PostgreSQL Role

PostgreSQL stores:

- clients;
- active Telegram dialogs;
- leads;
- optional payment records.

In the [demo schema](../sql/001_schema.sql), deleting a client cascades to its dialogs and payments, but lead rows are retained with `client_id` set to `NULL`. Client removal is therefore not a lead-data erasure or demo reset mechanism. Define lead retention separately and verify cleanup only with synthetic records in an isolated database.

Business logic is handled by PostgreSQL functions:

- `crm_process_web_lead(input_data jsonb)`
- `crm_process_tg_message(input_data jsonb)`

---

## 🔐 Security Model

Production values must not be published:

- Telegram bot tokens;
- n8n credentials;
- PostgreSQL credentials;
- real chat IDs;
- private webhook URLs;
- real leads;
- personal customer data.

Use demo placeholders in public examples.
