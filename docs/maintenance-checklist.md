# Maintenance checklist

The checked-in [workflow scaffold](../n8n/workflow-placeholder.json) contains connected website and Telegram branches but remains inactive. Review the [architecture](architecture.md) and [setup checklist](setup-checklist.md) before any isolated synthetic demo. Duplicate-webhook handling, malformed-field rejection, and notification retry behavior are pending acceptance checks where the current SQL or workflow does not implement them; do not record them as passed based on inspection alone. Confirm that no real chat IDs or customer data enter the demo.

Confirm the consent text and privacy-policy link are visible and valid in each lead-entry path that requires them. Define and verify the consent policy for the Telegram dialog separately from the website form.

Submit a synthetic duplicate lead after workflow changes to confirm retries do not create extra CRM records or notifications.

Verify webhook error responses remain generic and do not expose workflow names, database details, or internal identifiers.

Confirm stored demo leads record the consent version or timestamp needed for a basic audit trail.

Test the manager-notification fallback with a synthetic lead so a temporary messaging failure does not silently lose the request.

Verify each synthetic lead has a non-sensitive correlation identifier in logs so webhook, database, and notification steps can be traced without exposing customer data.

Review stale synthetic leads periodically to confirm follow-up status, retry history, and ownership remain consistent across CRM and notifications.

Inspect one synthetic manager notification to confirm it contains only the fields needed for follow-up. Both demo SQL paths include a `Lead ID` in the notification text; use that synthetic reference to correlate the notification with its saved row, but do not expose real lead IDs, database connection details, or raw execution data in portfolio screenshots.

Confirm demo lead cleanup follows the documented retention period and does not remove active test cases unexpectedly.

Verify malformed consent input is rejected before any synthetic lead record or manager notification is created.

Confirm webhook request bodies are not written to logs unless sensitive fields are explicitly redacted.

Confirm notification retries stop after a documented limit and leave the lead visible for manual follow-up.