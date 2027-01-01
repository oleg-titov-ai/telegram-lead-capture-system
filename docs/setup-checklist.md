# ✅ Setup Checklist

Use this checklist to deploy a demo or production version.

---

## 1. Telegram

- [ ] Create a Telegram bot using BotFather.
- [ ] Save the bot token locally or in n8n credentials.
- [ ] Do not commit the bot token to GitHub.
- [ ] Create a Telegram manager group.
- [ ] Add the bot to the manager group.
- [ ] Confirm the bot still has permission to post in the manager group after deployment changes.
- [ ] Get demo or production chat IDs locally.

---

## 2. PostgreSQL

- [ ] Create a PostgreSQL database.
- [ ] Run `sql/001_schema.sql`.
- [ ] Run `sql/002_functions.sql`.
- [ ] For an isolated demo database only, run `sql/003_demo_data.sql` after the schema and functions scripts succeed.
- [ ] Check that the demo client exists and uses placeholder contact data; do not load demo seed data into production.
- [ ] Start each baseline walkthrough with a fresh isolated demo database: `sql/003_demo_data.sql` upserts the demo client but also inserts a synthetic website lead via `crm_process_web_lead`, so rerunning the seed is not a clean reset.

---

## 3. n8n

- [ ] Create PostgreSQL credentials in n8n.
- [ ] Create Telegram credentials in n8n.
- [ ] Import the inactive [workflow placeholder](../n8n/workflow-placeholder.json) into a demo n8n instance. Inspect the existing connected website and Telegram branches; bind credentials and notification destinations to demo resources before any activation.
- [ ] Review the existing website webhook node and its test URL.
- [ ] Confirm the webhook accepts only the intended HTTP method.
- [ ] Record rejected HTTP methods in metadata-only operational logs.
- [ ] Reject unexpected webhook content types before processing input.
- [ ] Enforce a reasonable maximum webhook payload size.
- [ ] Log rejected oversized requests using metadata only, without storing submitted field values.
- [ ] Normalize and trim text fields before database writes and notifications.
- [ ] Validate the expected client identifier and allowed browser origin before processing website submissions. Treat the public client slug as routing metadata, not a credential; origin restrictions alone do not authenticate direct requests. Verify rejected synthetic submissions create no lead or manager notification.
- [ ] Confirm malformed requests return a clear 4xx response without creating a lead record.
- [ ] Review the existing Telegram trigger and private-chat filter.
- [ ] Test website form branch.
- [ ] Test Telegram bot branch.

---

## 4. Website Widget

- [ ] Copy `website/lead-widget.html` to the website.
- [ ] Replace `DEMO_WEBHOOK_URL` with your n8n webhook URL.
- [ ] Replace `DEMO_BOT_USERNAME` with your Telegram bot username.
- [ ] Replace `demo-client` with your real client slug.
- [ ] Check privacy policy and consent links.
- [ ] Verify consent status and timestamp are recorded with each website lead.
- [ ] Record the consent-text version so historical submissions remain auditable after policy updates.
- [ ] Validate maximum input lengths before submitting the form.
- [ ] Verify labels, focus order, and error messages remain usable with keyboard navigation.

---

## 5. Final Test

- [ ] Send a test website form request.
- [ ] Confirm the website receives a clear success or error response.
- [ ] Confirm success and error responses follow one documented JSON schema.
- [ ] Confirm webhook responses disable caching so prior submission results are not reused.
- [ ] Verify webhook responses declare `application/json` consistently.
- [ ] Confirm webhook responses stay within a small documented size limit.
- [ ] Confirm normal webhook responses complete within the documented timeout budget.
- [ ] Record webhook response status codes in operational logs without storing form contents.
- [ ] Include a non-sensitive request ID in logs to trace one submission across the workflow.
- [ ] Return the same non-sensitive request ID in the webhook response for support correlation.
- [ ] Confirm duplicate request IDs are rejected or linked to the existing lead instead of creating another record.
- [ ] Confirm all retry attempts preserve the original request ID for end-to-end correlation.
- [ ] Confirm the webhook response also exposes the request ID in a documented correlation header.
- [ ] Confirm the widget handles a webhook timeout without losing entered form data.
- [ ] Repeat the same submission and verify duplicate handling.
- [ ] Check that the lead is saved in PostgreSQL.
- [ ] Confirm stored lead timestamps use the documented application timezone.
- [ ] Check that Telegram notification is sent.
- [ ] Confirm manager notifications include only fields required for follow-up.
- [ ] Escape user-provided text before inserting it into Markdown or HTML-formatted manager notifications.
- [ ] Simulate a Telegram notification failure and verify the lead remains stored for retry.
- [ ] Confirm only one worker owns each notification retry attempt to prevent duplicate manager messages.
- [ ] Confirm retry ownership is released after worker failure so another worker can continue safely.
- [ ] Confirm retryable notification failures are visible in operational status without exposing lead contents.
- [ ] Monitor the age of pending manager notifications so stalled retries are visible.
- [ ] Stop retrying notifications after the documented maximum age and surface them for manual review.
- [ ] Reconcile queued, sent, failed, and expired notification counts after a retry test.
- [ ] Audit a retry test by request ID and confirm no manager receives the same notification twice.
- [ ] Confirm the oldest pending notification age is included in non-sensitive operational status.
- [ ] Confirm the pending-notification count and oldest age are reviewed together before declaring the queue healthy.
- [ ] Confirm a released retry lock cannot be reclaimed by the same failed worker instance.
- [ ] Confirm retry queue audit records identify the owning worker instance without storing lead contents.
- [ ] Confirm retry queue timestamps use the same documented timezone as lead creation timestamps.
- [ ] Open Telegram bot with `/start demo-client`.
- [ ] Complete the dialog.
- [ ] Check that Telegram lead is saved.
- [ ] Check that manager notification is sent.
- [ ] Trace one demo submission end to end by request ID and confirm no private form values appear in operational logs.
- [ ] Confirm demo webhook examples use placeholder domains rather than live customer domains.
- [ ] Verify one demo lead can be removed cleanly without leaving orphaned dialog-state records.
- [ ] Verify the previous stable workflow export or version is available before deploying a behavior-changing update.
- [ ] Test restoring the previous stable workflow version once so the documented rollback path is proven before production changes.
- [ ] Confirm a demo request ID shown in screenshots cannot be confused with a production correlation identifier.
- [ ] Reset demo leads and dialog state before recording a new portfolio walkthrough so screenshots start from a known clean state.
- [ ] Confirm the reset leaves zero pending demo notification retries before recording screenshots.
- [ ] Confirm demo cleanup also removes synthetic correlation IDs from prior walkthroughs before new screenshots are captured.
- [ ] Run one fresh synthetic submission after reset and confirm the workflow returns to the documented baseline state.
- [ ] Confirm the final demo walkthrough ends with zero unowned or expired notification retry locks.
- [ ] Confirm the final demo walkthrough also leaves the retry queue empty before capturing the closing portfolio screenshot.

---

## 6. Before Publishing Publicly

- [ ] Search repository for tokens.
- [ ] Search repository for passwords.
- [ ] Search repository for real chat IDs.
- [ ] Search repository for private webhook URLs.
- [ ] Search repository for real customer data.
- [ ] Confirm demo form examples use placeholder names, emails, and phone numbers only.
- [ ] Confirm partial uploads and client disconnects are rejected before any lead or retry state is created.