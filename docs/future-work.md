# Future Work

Small improvements to consider next.

## Short Term

- Review the [README](../README.md) documentation links and [setup checklist](setup-checklist.md) against the current workflow before activation.
- Use the existing [showcase script](showcase-script.md) for a synthetic website submission and the alternative Telegram user journey; refresh screenshots or sample messages only if they differ from the current demo.
- Prioritize the pending server-side consent validation described in the [workflow notes](../n8n/workflow-notes.md) before exposing the website webhook.

## Medium Term

- Document transport-level rejection before payload parsing; use synthetic oversized, truncated, and malformed-framing requests to specify the stable status and redacted diagnostic, verifying that decoding, lead persistence, notification enqueueing, and accepted-lead metrics are never reached.
- Document request-body timeout and client-disconnect behavior alongside validation examples; use synthetic uploads that finish within the limit, time out before parsing, and disconnect after a partial body to specify the status and redacted diagnostic, with incomplete payloads discarded before any lead is created or updated.
- Document a single generic error contract for transport-level rejections so malformed uploads return stable, non-sensitive status codes.
- Document an explicit `Content-Encoding` allowlist and reject unsupported encodings before payload decoding; use synthetic identity, supported compressed, stacked, unknown, and malformed values to specify normalized matching, stable rejection status, size-limit order, and redacted diagnostics without retaining request bodies.
- Document that transport-level rejections do not increment accepted-lead, retry, or notification metrics.
- Document separate wire and decoded body-size limits, with a compressed-payload example that rejects an oversized decoded request before parsing and leaves accepted-lead, retry, and notification metrics unchanged.
- Add consent notes.
- Add delivery failure notes.
- Add an onboarding checklist.
- Add a bounded replay example showing duplicate lead submissions remain idempotent.

## Portfolio

- Keep privacy notes visible.
- Show the system flow clearly.

## Maintenance verification backlog

These are proposed checks, not evidence of implemented or verified behavior. Record synthetic inputs and observed outcomes when checking an item, and keep unperformed checks explicitly untested.

Maintenance note: verify unsupported content encodings are rejected before parsing without creating lead, retry, or notification state.

Maintenance note: verify replaying one synthetic request with the same idempotency key returns a consistent response without duplicating lead or notification state.

Maintenance note: verify reusing an idempotency key with a different synthetic payload returns a safe conflict without changing stored lead state.

Maintenance note: verify malformed UTF-8 input is rejected with a generic response before lead normalization or notification work begins.

Maintenance note: verify unsupported request content types are rejected before normalization without creating lead or notification state.

Maintenance note: document and test the maximum accepted payload size before request parsing so rejection behavior stays predictable.

Maintenance note: verify malformed Unicode input is rejected or normalized without altering valid lead fields.

Maintenance note: document the deduplication key and retention window used to make webhook retries safe.

Maintenance note: document when abandoned lead-capture conversations expire and which non-sensitive state is cleared.

Maintenance note: document rate-limit responses and retry timing so repeated requests cannot create duplicate lead state.

Maintenance note: document the consent-policy version and timestamp recorded before a lead is persisted.

Maintenance note: verify structured logs omit contact fields while retaining request IDs and safe processing outcomes.

Maintenance note: document notification retry limits and the safe terminal status used after repeated delivery failures.

- Document the transaction boundary between lead persistence and notification enqueueing; inject synthetic failures before and after that boundary to specify rollback or recovery, verifying each accepted lead retains exactly one notification intent rather than assuming two separate writes are atomic.

- Define a recovery procedure for leads persisted successfully when notification delivery is temporarily unavailable.

- Define validation behavior for incomplete contact details so recoverable leads remain editable without entering the notification queue.

- Document recipient validation with synthetic missing, malformed, and unauthorized destination settings; specify blocked dispatch and a redacted operator warning, preserving the pending notification without falling back to another chat or exposing lead content.

- Define a concise operator checklist for reviewing and replaying notification jobs that reached a retry limit.

- Document how duplicate form submissions are linked to an existing lead without overwriting newer contact details.

- Define how stale draft leads are distinguished from active conversations before automated cleanup.

- Document the audit trail required when an operator manually corrects or resubmits a captured lead; use synthetic edits to record timestamp, operator role, reason, changed field names, source revision, and resulting notification action without storing previous or replacement contact values in public diagnostics.

- Document how consent status is preserved when a user resumes an incomplete lead-capture conversation; compare synthetic granted, missing, and withdrawn consent states, requiring renewed consent where needed rather than treating conversation resumption as permission to submit or notify.

- Document validation of contact-field corrections using synthetic valid and rejected edits; specify that rejected edits preserve the saved revision and queued notification state, with no partially applied contact changes or raw rejected values in logs.

- Document how queued notifications are handled when the configured recipient changes before delivery; use synthetic old and new destinations to define whether routing is snapshotted or re-resolved, require authorization validation at send time, and prevent fallback to an obsolete recipient without logging chat identifiers or lead payloads.

- Document which lead fields are snapshotted when a notification is queued and which are resolved again at delivery time; use a synthetic lead edited after enqueue to define immutable consent and submission evidence, refreshable contact fields, revision identifiers, and suppression when delivery-time validation fails.

- Document how notification retries react when a lead is withdrawn or marked invalid after the first delivery attempt.

- Document the consent and data-freshness checks required before replaying a notification from the dead-letter queue; use synthetic active, withdrawn, expired, and edited leads to define operator approval, delivery-time revalidation, a new replay attempt identifier, and cancellation without restoring stale contact payloads.

- Document how final lead status is preserved when the notification channel becomes unavailable during submission; use a synthetic committed lead and mocked channel outage to distinguish accepted submission from pending notification, preserving the lead identifier and preventing a delivery failure from creating a second lead on retry.

- Document how notification deduplication is preserved when delivery moves to a replacement recipient group; use synthetic delivered, pending, and unknown-outcome records to define migration eligibility, retain a stable notification key, and prevent changing the destination from resetting confirmed delivery state.

- Document the non-sensitive audit event recorded when a notification destination is changed by an operator; define timestamp, authorized operator role, opaque destination aliases, reason, and outcome using a synthetic change, excluding raw chat identifiers, credentials, and lead payloads.

- Document the maximum notification-queue age and the review required before an expired item can be replayed; use synthetic entries just below, at, and above expiry to define eligibility, requiring current consent and operator approval for replay without resetting age automatically on retry.

- Document how notification state is reconciled when delivery acknowledgement arrives after the worker timeout; use a synthetic delayed success response to define the delivery-key state transition, suppress a queued duplicate retry, and keep unresolved timeouts distinct from confirmed delivery without logging contact payloads.

- Document recovery when persistence fails around Telegram webhook acknowledgement; use a synthetic transaction failure to specify acknowledgement only after durable commit, duplicate-update handling on retry, and reconciliation for prematurely acknowledged failures without assuming Telegram will redeliver them.

- Document how lead edits are reconciled when contact details change while the owner notification is still queued; use synthetic before-and-after revisions to specify which version is sent, recheck consent immediately before delivery, and prevent stale contact details from appearing in retries.

- Document contact-field normalization and validation without retaining rejected raw phone numbers or email addresses; use synthetic malformed phone and email inputs to specify user-facing validation codes and verify raw rejected values do not enter logs, dead-letter records, or notification payloads.

- Document dead-letter retention and redaction rules so failed lead notifications do not preserve unnecessary contact data; use synthetic failures to define retained status fields, expiry, and cleanup checks, excluding raw contact payloads and revalidating consent before any operator-approved replay.

- Document notification-state recovery after an owner unblocks the bot following a failed delivery attempt; use mocked owner interaction to define reactivation, recheck consent and lead validity before replay, and verify a previously delivered notification is not sent again.

- Document duplicate-contact reconciliation when a user restarts the chat and resubmits an existing lead; use a consented synthetic repeat submission to define the matching key, field-update precedence, and owner-notification decision without merging distinct contacts or reviving withdrawn consent.

- Document recording consent source and timestamp without retaining the original message body in operational logs; define the source label and UTC timestamp format using a synthetic consent event, and specify how missing consent evidence blocks submission without logging message text.

- Document notification routing recovery when a Telegram group is migrated and receives a replacement chat identifier; mock the migration response to specify authorized destination mapping, persistence across restart, and one queued notification delivery without logging real chat identifiers or lead payloads.

- Document how pending owner notifications are revalidated when a lead is deleted or withdrawn before delivery; use synthetic queued leads to specify a final eligibility check, cancellation of stale notifications, and a redacted outcome that retains no contact payload.

- Document owner-group permission checks after administrator roles change so lead notifications do not fail silently; mock allowed, send-denied, and group-unavailable responses to specify queue preservation and a redacted operator alert without sending real lead data.

- Document safe webhook-secret rotation with an overlap window that avoids dropping incoming lead submissions; use synthetic old and new secrets to verify both work only during overlap, the old value is rejected after cutover, and no secret value appears in logs.

- Document queue backpressure and notification prioritization when Telegram rate limits delay owner alerts; use synthetic queues below and above the threshold to specify priority classes, FIFO behavior within each class, Retry-After handling, and redacted backlog metrics.

- Document retention and cleanup of abandoned lead conversations that never reach final consent or submission; define the expiry clock and retained fields, then use synthetic expired and active sessions to verify cleanup does not remove in-progress submissions or log contact details.

- Document privacy-safe owner notification templates that expose only the contact details required for follow-up; include a synthetic example and an explicit included/omitted field list, keeping consent evidence and internal diagnostics out of the message.

- Document escalation for owner notifications that remain queued beyond the expected delivery window; specify the threshold and use synthetic queue entries just below and above it to verify one redacted alert per overdue notification.

- Document canonical international phone formatting while preserving the user's original value only where operationally necessary; use synthetic examples for country prefixes, separators, and invalid input, with expected normalized values or validation errors and no raw numbers in logs.

- Document verification of public bot links after a username change so website entry points do not become stale; check both visible link text and destination, preserving any intended start parameter without submitting a real lead.

- Document safe escaping of user-supplied text in owner notifications; include synthetic angle brackets, ampersands, and Markdown punctuation, with expected literal rendering for the configured Telegram parse mode.

- Document idempotent owner-notification delivery when a worker restarts after Telegram accepts a message but before local acknowledgement is stored; use a synthetic accepted response and stable delivery key to specify recovery behavior and verify the restart does not produce a second owner alert.

- Document how opt-out requests are handled when a lead later restarts the flow from a shared Telegram account; use synthetic contacts to verify that restarting alone does not restore consent or reveal an earlier lead's details.

- Document link-preview suppression for owner notifications so URL-like user input cannot trigger unintended external fetches or misleading preview cards; use synthetic reserved-domain text to verify literal escaped rendering, disabled previews, and unchanged delivery status without contacting the destination.

- Document owner-notification behavior when escaped lead text approaches Telegram message-length limits; use synthetic below, at, and above-limit payloads to specify safe splitting or rejection, preserve field labels and delivery keys, and ensure contact data is neither silently truncated nor duplicated across parts.

- Document how unsupported photos, documents, voice notes, and other attachments are handled during lead capture; use synthetic Telegram updates to specify a text-only clarification prompt, no attachment download or persistence, and no advancement of the five-question flow.

- Document handling of stale or replayed inline-button callbacks from earlier lead-flow steps; use synthetic callback identifiers and conversation versions to specify acknowledgement, a safe restart prompt, and no mutation of the current lead or consent state.

- Document how Telegram edited-message updates affect an in-progress or already submitted lead; use synthetic edits before validation, after consent, and after durable submission to define accepted corrections versus a new-flow prompt without silently rewriting delivered owner notifications.

- Document how forwarded messages and quoted replies are treated during lead capture; use synthetic updates to accept only the user's explicit text for the current question, ignore forwarded attribution and reply metadata, and avoid persisting third-party identities or advancing the flow on an empty quote.

- Document owner-notification routing when the destination supergroup uses forum topics; use synthetic `message_thread_id` values for valid, closed, deleted, and unavailable topics to keep each lead in the configured thread, fail visibly, and never fall back to an unrelated topic.

- Document how Telegram media groups are handled during an active lead flow; use synthetic albums with one caption, multiple captions, delayed parts, and unsupported media to define one bounded acknowledgement, preserve message ordering, and avoid advancing the form more than once.

- Document durable Telegram update-offset handling across process restarts; replay synthetic ordered, duplicate, skipped, and out-of-order `update_id` sequences to checkpoint only after durable state changes, avoid reprocessing submitted leads, and surface gaps without silently advancing past them.

- Document handling of Telegram `retry_after` responses while acknowledging a lead or notifying its owner; use synthetic short, excessive, repeated, and missing delay values to bound retries, preserve one delivery key, and avoid blocking unrelated conversations or duplicating a submitted lead.

- Document owner-destination migration when Telegram returns `migrate_to_chat_id` for an upgraded group; use synthetic valid, repeated, conflicting, and unavailable migration responses to update the configured destination atomically, preserve one lead-delivery key, and avoid notifying both old and new chats.

- Document mutual exclusion between Telegram webhook delivery and long polling during deployment or recovery; use synthetic overlapping, webhook-only, polling-only, and transition states to enforce one active ingestion path, preserve update offsets, and avoid processing the same lead twice.

- Document handling of bidirectional and other invisible Unicode controls in lead fields and owner notifications; use synthetic plain, right-to-left, override, isolate, and zero-width text to preserve the submitted value for audit while rendering a clearly bounded safe preview that cannot disguise field labels or log structure.

- Document owner-notification behavior when the bot loses required rights or is removed from the destination chat; use synthetic authorized, forbidden, not-member, and restored responses to retain one pending delivery key, alert through the documented non-sensitive channel, and avoid repeated sends or fallback to another chat.

- Document deployment checks for Telegram `allowed_updates` changes so newly handled or retired update types do not create silent ingestion gaps; use synthetic old, new, overlapping, and unsupported update sets to verify the active webhook or polling configuration before cutover, preserve the durable offset, and avoid replaying submitted leads.

- Document safe deployment behavior for Telegram `drop_pending_updates`; use synthetic empty, expected-backlog, stale-backlog, and accidental-enable cases to require an explicit reviewed reason, record only update counts and age ranges, and prevent routine restarts from silently discarding unprocessed lead submissions.

- Document monitoring and rotation of Telegram webhook TLS certificates before expiry; use synthetic valid, near-expiry, expired, hostname-mismatched, and untrusted-chain states to define alert and cutover behavior, keep pending updates intact, and avoid logging certificate private material or lead payloads.

- Document operational checks for Telegram `getWebhookInfo` fields such as pending update count and last delivery error; use synthetic healthy, growing-backlog, stale-error, and unavailable responses to define alert thresholds and recovery evidence without logging webhook URLs, secret tokens, chat identifiers, or lead payloads.

- Document safe bounds for Telegram webhook `max_connections` and worker concurrency; use synthetic low, expected, excessive, and unavailable capacity settings to define backpressure, per-lead ordering, database connection limits, and rollout checks without replaying updates or exposing lead content.

- Document retry and reconciliation behavior for Telegram 5xx, gateway, and malformed API responses; use synthetic transient, repeated, bodyless, invalid-JSON, and recovered responses to bound retries, preserve one update or delivery key, avoid duplicate owner notifications, and keep lead payloads out of diagnostics.

- Document validation of malformed or newly introduced Telegram update shapes before lead processing; use synthetic missing identifiers, wrong field types, unknown update kinds, oversized nesting, and valid updates to acknowledge or quarantine safely, preserve the durable offset policy, and avoid logging raw contact payloads.

- Document owner-notification recovery when a Telegram group is migrated to a supergroup and its chat identifier changes; use synthetic pre-migration, migration-event, duplicate-event, stale-target, and verified-new-target cases to update routing exactly once, preserve lead idempotency, and avoid logging chat identifiers or lead payloads.

- Document owner-notification behavior when the bot loses permission to post in the configured Telegram destination; use synthetic allowed, read-only, removed, restored, and ambiguous API responses to preserve accepted leads, suppress duplicate retries, alert without exposing chat identifiers or payloads, and resume only after a verified capability check.

- Document safe owner-notification formatting when lead fields contain Telegram markup characters or message entities; use synthetic plain, escaped, multiline, malformed-entity, and maximum-length values to preserve readable content, fall back to unformatted text on parse rejection, avoid duplicate notifications, and expose no real contact data in fixtures.

- Document validation of Telegram shared-contact messages used for lead details; use synthetic self-owned, third-party, missing-number, oversized-name, malformed, and duplicate contacts to require the documented consent and field rules, preserve one lead identity, and keep phone numbers and user identifiers out of diagnostics.

- Document handling of voice notes, documents, stickers, and other media received during a text-based lead step; use synthetic supported-text, small-media, oversized-media, unsupported-type, and duplicate-update cases to provide a clear retry prompt, avoid downloading unnecessary content, preserve conversation state, and keep file identifiers out of logs.

- Document behavior when a user edits an earlier Telegram message after the lead flow has advanced; use synthetic pre-step edit, current-step edit, post-submission edit, duplicate edit, and unsupported edit cases to define whether the change is ignored or explicitly reapplied, preserve one lead identity, and avoid duplicate owner notifications.

- Document prompt-language selection from Telegram language metadata; use synthetic supported, region-specific, missing, malformed, and changed-language cases to choose one documented fallback, keep a lead flow on a consistent prompt version, preserve field meaning across languages, and avoid logging user language alongside contact payloads.

- Document atomic handling of a `/cancel` or restart command during an active lead conversation; use synthetic empty, partially completed, concurrently submitted, repeated-cancel, and delayed-update cases to clear only the intended session, retain no orphan draft fields, avoid owner notifications for cancelled leads, and start a new flow explicitly.

- Document behavior when a user responds through a stale reply keyboard from an earlier lead-flow version; use synthetic current, previous-version, removed-option, free-text, repeated-tap, and delayed-update cases to map only explicitly compatible choices, request clarification otherwise, preserve one lead identity, and avoid duplicate owner notifications.

- Document validation of Telegram deep-link `/start` payloads before they influence a lead flow; use synthetic valid, unknown, expired, oversized, malformed, repeated, and cross-campaign payloads to allow only documented routing, preserve one lead identity, fall back safely, and keep referral values out of logs and owner notifications.

- Document handling of Telegram `my_chat_member` updates when the bot is blocked, removed, restored, or granted new chat permissions; use synthetic private, group, duplicate, reordered, and delayed membership events to stop or resume only documented messaging, preserve lead state safely, and keep chat and user identifiers out of diagnostics.

- Document handling of stale or forged Telegram callback queries from inline lead-flow buttons; use synthetic current, previous-version, unknown-data, expired-message, repeated-tap, and delayed-query cases to accept only documented state transitions, answer callbacks safely, preserve one lead identity, and avoid duplicate owner notifications.

- Document normalization and validation of typed phone numbers before lead submission; use synthetic E.164, local-format, leading-zero, extension-bearing, Unicode-digit, malformed, and boundary-length values to preserve the user's original display value separately, require an unambiguous country context, avoid false identity merges, and keep numbers out of logs.

- Document startup detection of conflicting Telegram webhook and long-polling delivery modes; use synthetic webhook-only, polling-only, both-enabled, stale-webhook, duplicate-update, and unavailable-status cases to select one configured mode, block ambiguous consumption, preserve update idempotency, and keep webhook URLs and tokens out of diagnostics.

- Document graceful worker shutdown while Telegram updates are in flight; use synthetic idle, mid-step, database-committed, notification-pending, timeout, duplicate-redelivery, and forced-stop cases to stop accepting new work, finish or abandon at a documented transaction boundary, preserve update idempotency, and avoid duplicate owner notifications after restart.

- Document owner-notification behavior when the destination chat enables Telegram message auto-delete; use synthetic disabled, short-timer, changed-timer, deleted-before-review, resend-requested, and unavailable-setting cases to record durable lead state independently, avoid automatic duplicate notifications, and keep chat identifiers and lead payloads out of diagnostics.

- Document owner-notification handling when a formatted lead exceeds Telegram message limits; use synthetic exact-boundary, oversized-field, escaped-markup, Unicode, attachment-caption, and retry cases to apply one deterministic truncation or chunking policy, preserve a single lead identity, avoid duplicate alerts, and keep full lead payloads out of diagnostics.

- Document owner-notification behavior when the bot loses permission to post in the configured destination; use synthetic allowed, restricted, removed, topic-closed, permission-restored, and duplicate-update cases to preserve the submitted lead durably, surface one redacted operational alert through the documented channel, avoid fallback to an unrelated chat, and prevent duplicate notifications after recovery.

- Document owner-notification delivery when the destination group enables Telegram slow mode; use synthetic disabled, active, changed-delay, queued-multiple-leads, retry-after, restart, and permission-restored cases to preserve submission order and one delivery key per lead, bound retries without blocking intake, and avoid duplicate notifications after recovery.

- Document suppression of Telegram link previews in owner notifications containing user-supplied URLs; use synthetic ordinary, shortened, redirecting, internationalized, malformed, and markup-adjacent links to render inert reviewed text, prevent Telegram or third parties from fetching previews, preserve the original lead value separately, and keep URLs out of diagnostics.

- Document owner-notification handling when an outbound Telegram request times out with an unknown delivery outcome; use synthetic pre-send failure, post-accept timeout, returned-message-id, duplicate retry, restart, and destination-unavailable cases to persist one delivery attempt state, reconcile before any resend where possible, preserve the lead, and surface duplicate risk without exposing its payload.

- Document owner replies to lead notifications using a stable non-sensitive lead reference; use synthetic valid-reply, missing-reference, forged-reference, deleted-message, migrated-chat, duplicate-reply, and unauthorized-chat cases to map actions only to the intended durable lead, reject ambiguous context, avoid exposing contact data in callback metadata, and preserve an auditable state transition.

- Document the audible-versus-silent policy for owner notifications; use synthetic normal, silent-hours, priority-lead, destination-override, unsupported-option, retry, and restart cases to derive notification mode only from reviewed configuration, preserve the same lead and delivery key, never let user-supplied fields control alert behavior, and avoid duplicate sends when the mode changes.

- Document owner acknowledgement through Telegram message reactions without treating arbitrary reactions as workflow commands; use synthetic allowed, removed, changed, duplicate, delayed, unauthorized-user, migrated-chat, and missing-message cases to map only a reviewed reaction to the stable lead reference, preserve one acknowledgement state, and keep contact data out of reaction metadata and logs.

- Document behavior when an owner deletes a lead notification after delivery; use synthetic retained, deleted, auto-deleted, reply-before-delete, reaction-before-delete, resend-requested, and duplicate-update cases to keep the durable lead independent of Telegram message history, preserve acknowledgement state already recorded, avoid automatic re-notification, and expose no deleted payload in diagnostics.

- Document owner-notification correction when a lead is amended after delivery; use synthetic editable, edit-expired, deleted-message, superseded-change, duplicate-update, and send-unknown cases to bind corrections to the stable lead record, avoid stale overwrites, prefer an auditable follow-up when editing is unsafe, and keep previous contact values out of routine logs.

- Document notification routing when an owner changes the destination while deliveries are queued; use synthetic old-route, new-route, in-flight, send-unknown, duplicate-change, rollback, and unavailable-destination cases to bind each attempt to one reviewed route version, prevent cross-destination duplicates, preserve durable lead state, and keep raw chat identifiers out of logs.

- Document splitting of owner notifications that exceed Telegram message limits; use synthetic exact-limit, oversized-field, multiline, Unicode, retry, partial-send, and duplicate-update cases to preserve field boundaries and ordering, bind all parts to one delivery identity, avoid resending accepted parts, and keep real lead data out of fixtures and logs.

- Document owner-notification behavior when a configured Telegram forum topic is closed, archived, reopened, deleted, or replaced; use synthetic open, closed, archived, missing-thread, permission-restored, send-unknown, and duplicate-update cases to preserve the durable lead, avoid silently rerouting sensitive content, require an explicitly reviewed fallback, and keep raw chat identifiers out of logs.

- Document approval of a new owner group or channel before it can receive lead notifications; use synthetic bot-added, bot-removed, permission-limited, ownership-changed, test-message-rejected, approved, and duplicate-approval cases to verify the destination with a non-sensitive probe, require an authorized operator decision, avoid sending lead payloads during setup, and keep raw chat identifiers out of logs.

- Document handling when a customer edits or deletes an intake message after the lead has been stored; use synthetic pre-save-edit, post-save-edit, deletion, duplicate-update, out-of-order-update, completed-lead, and unauthorized-editor cases to bind changes to the stable lead record, require an auditable correction path, avoid silently rewriting owner history, and keep previous contact values out of routine logs.

- Document handling of a lead-subject data deletion or restriction request; use synthetic verified, unverified, duplicate, withdrawn, partially-retained, legal-hold, and completed cases to authenticate the request through a reviewed channel, separate optional data from required audit records, stop future notifications where applicable, record only a minimal outcome, and never promise deletion beyond the documented retention policy.

- Document a verified lead-subject access or portability request; use synthetic verified, unverified, duplicate, narrowed-scope, expired-download, partially-retained, and completed cases to export only documented fields through a reviewed channel, exclude internal routing and unrelated records, apply bounded link lifetime, record a minimal outcome, and keep real contact data out of fixtures and routine logs.

- Document an optional owner-to-customer reply path before enabling it; use synthetic authorized-owner, unauthorized-user, quoted-lead, stale-lead, blocked-customer, send-unknown, and duplicate-reply cases to bind the reply to one stable lead, show the destination before sending, avoid exposing internal notes or prior contacts, preserve an auditable outcome, and keep message bodies out of routine logs.

- Document destination-specific field masking for owner notifications; use synthetic full-access, limited-role, external-group, missing-policy, changed-role, queued-before-change, and retry cases to render only the fields approved for the destination's current policy, preserve one stable delivery identity, avoid leaking hidden values through replies or logs, and block delivery when policy resolution is ambiguous.

- Document owner actions sent by anonymous administrators in Telegram groups; use synthetic visible-admin, anonymous-admin, forwarded, edited, duplicate, unauthorized, and identity-unavailable updates to accept privileged acknowledgement or routing changes only when the documented authorization rule can be proven, preserve the lead's stable reference, and keep actor and contact details out of routine logs.

- Document owner-destination identity when a Telegram group title or public username changes without a chat migration; use synthetic unchanged, renamed, username-added, username-removed, stale-display, conflicting-lookup, and unauthorized-destination cases to keep routing bound to the reviewed stable chat identifier, refresh only non-sensitive display metadata, avoid duplicate delivery, and keep raw identifiers and lead payloads out of logs.

- Document owner-notification behavior when the configured Telegram destination enables protected-content restrictions; use synthetic disabled, enabled, changed-after-queue, copy-attempt, forward-attempt, retry, and setting-unavailable cases to keep the durable lead record authoritative, avoid relying on forwarding as workflow state, preserve one delivery identity, and keep chat identifiers and lead payloads out of diagnostics.

- Document that Telegram pin, unpin, and related service-message updates do not create or mutate leads; use synthetic owner-notification pin, unrelated-message pin, unpin, duplicate-update, delayed-update, deleted-message, and unauthorized-actor cases to preserve the durable lead and delivery state, avoid duplicate owner alerts, and keep message text and identifiers out of routine logs.

- Document behavior when Telegram `language_code` or the user's selected locale changes during an active lead flow; use synthetic unchanged, supported-change, unsupported-change, missing-code, delayed-update, resumed-session, and concurrent-message cases to keep already answered fields bound to one prompt schema, switch future prompts only through a reviewed rule, preserve one lead identity, and avoid logging locale alongside contact data.

- Document parsing of Telegram commands that include a bot-username mention in group chats; use synthetic `/start`, `/cancel`, addressed-to-this-bot, addressed-to-another-bot, mixed-case, trailing-argument, edited, and repeated-update cases to execute only explicitly supported commands, preserve the current lead on ambiguity, avoid duplicate owner notifications, and keep usernames and contact data out of logs.

- Document owner replies to any part of a split Telegram notification; use synthetic first-part, middle-part, final-part, stale-part, deleted-part, duplicate-reply, and unrelated-message cases to map only the stable delivery identity back to the intended lead, enforce current authorization and consent, avoid duplicate customer contact, and keep lead content out of reply metadata and logs.

- Document conversation scoping when the same Telegram user starts lead flows in more than one chat; use synthetic private-only, group-only, simultaneous, migrated-chat, delayed-message, cancelled-one-chat, and completed-one-chat cases to bind state to the reviewed user-and-chat context, prevent answers crossing sessions, preserve separate lead identities, and keep chat identifiers out of logs.

- Document handling of updates whose sender identity is supplied through Telegram `sender_chat`, including channel posts and anonymous group-origin messages; use synthetic owner-user, authorized-chat, unrelated-channel, missing-user, forwarded, edited, and repeated-update cases to require the reviewed authorization identity, never treat a chat identity as an owner account implicitly, preserve lead state, and keep sender/chat identifiers out of routine logs.

- Document rotation of the Telegram webhook secret token; use synthetic current-token, planned-overlap, new-token, stale-token, missing-header, repeated-delivery, and rollback cases to authenticate every update before parsing, bound any overlap window explicitly, reject unknown tokens without changing lead state, avoid duplicate owner notifications, and keep token values and update payloads out of logs.

- Document handling of Telegram service-only updates such as `write_access_allowed` when no lead answer is present; use synthetic expected-service, unexpected-service, delayed, repeated, reordered, unsupported, and mixed-with-message cases to leave the active lead step unchanged, acknowledge only documented events, avoid duplicate owner notifications, and keep chat, user, and payload identifiers out of routine logs.

- Document handling of Telegram `web_app_data` updates if a Web App entry point is enabled; use synthetic expected-session, missing-session, stale-session, oversized, malformed, repeated, wrong-chat, and unsupported cases to accept only documented payload schemas after current authorization and consent checks, preserve one lead identity, avoid duplicate notifications, and keep payload contents and identifiers out of routine logs.

- Document handling of Telegram message-reaction updates during an active lead flow; use synthetic added, removed, changed, anonymous, delayed, repeated, unsupported, and reaction-to-owner-notification cases to keep reactions from advancing lead fields or changing consent, process only explicitly documented analytics if any, avoid duplicate notifications, and keep user, chat, message, and reaction details out of routine logs.

- Document handling of Telegram `users_shared` and `chat_shared` service messages from request buttons; use synthetic expected-button, missing-request, stale-request, wrong-step, repeated, oversized-selection, unauthorized-chat, and unsupported cases to accept only documented sharing flows after current consent checks, never treat shared identities as ordinary lead answers implicitly, avoid duplicate notifications, and keep identifiers out of routine logs.

- Document handling of Telegram `poll` and `poll_answer` updates during an active lead flow; use synthetic open-poll, closed-poll, anonymous-answer, changed-answer, retracted-answer, delayed, repeated, and unrelated cases to keep poll activity from advancing lead fields or changing consent, process only explicitly supported survey behavior if configured, avoid duplicate owner notifications, and keep voter and poll identifiers out of routine logs.

- Document handling of Telegram `inline_query` and `chosen_inline_result` updates if inline mode is enabled; use synthetic authorized-user, unauthorized-user, empty-query, oversized-query, stale-result, repeated-choice, disabled-mode, and unrelated-chat cases to keep inline activity isolated from private lead state, expose only reviewed non-sensitive suggestions, avoid creating or submitting leads implicitly, and keep query text and identifiers out of routine logs.

- Document handling of optional vCard data inside a Telegram shared-contact payload; use synthetic phone-only, name-fields, organization, notes, embedded-media-like, malformed, oversized, third-party-contact, and repeated cases to accept only explicitly reviewed lead fields after current consent checks, discard unsupported vCard properties without parsing them into free text, avoid duplicate submission, and keep raw contact data out of logs.

- Document handling of Telegram Business updates such as `business_connection`, `business_message`, edited business messages, and deleted business-message notifications; use synthetic connected, disconnected, authorized, unauthorized, edited, deleted, delayed, repeated, and unsupported cases to keep business-channel events isolated from private lead state unless explicitly mapped, preserve one lead identity, avoid duplicate owner notifications, and keep message contents and identifiers out of routine logs.

- Document validation of Telegram `callback_query` updates from inline keyboards during a lead flow; use synthetic current-button, stale-message, expired-step, repeated-click, altered-payload, unauthorized-user, deleted-message, and unsupported-action cases to bind each callback to one active reviewed state transition, answer stale queries without advancing the lead, avoid duplicate owner notifications, and keep callback data and identifiers out of routine logs.

- Document handling of Telegram chat-boost and removed-chat-boost updates when group activity is enabled; use synthetic added, removed, anonymous, gifted, delayed, repeated, unauthorized-chat, and unsupported cases to keep boost events from advancing lead fields or changing consent, process only explicitly reviewed aggregate behavior if any, avoid duplicate owner notifications, and keep booster and chat identifiers out of routine logs.

- Document handling of Telegram live-location messages and subsequent location edits during a lead flow; use synthetic initial-location, moving-update, stopped-sharing, stale-update, repeated-update, wrong-step, unauthorized-chat, and unsupported cases to capture at most the explicitly consented reviewed location state, avoid continuously rewriting a submitted lead, prevent duplicate owner notifications, and keep coordinates and identifiers out of routine logs.

- Document handling of Telegram forum-topic service updates such as topic creation, closure, reopening, and renaming in owner groups; use synthetic active-topic, renamed, closed, reopened, deleted-thread, unrelated-topic, delayed, and repeated cases to preserve the lead's stable thread routing only when explicitly configured, never advance customer lead fields from service events, avoid duplicate notifications, and keep topic and chat identifiers out of routine logs.

- Document rejection and privacy handling for unexpected Telegram Passport data in a lead-capture update; use synthetic absent, empty, encrypted-payload-present, repeated, wrong-step, unauthorized-chat, malformed, and unsupported cases to avoid decrypting or mapping identity documents into lead fields, preserve the current flow without submission, prevent owner notifications containing passport material, and keep payloads and identifiers out of logs and diagnostics.

- Document handling of Telegram proximity-alert service messages during a lead flow; use synthetic entered-radius, left-radius, repeated, delayed, unrelated-users, wrong-step, unauthorized-chat, and unsupported cases to keep proximity events from advancing lead fields or changing consent, avoid deriving or storing movement history, prevent duplicate owner notifications, and keep locations and identifiers out of routine logs.

- Document handling of Telegram video-chat service updates in owner groups; use synthetic started, ended, participants-invited, scheduled, delayed, repeated, unrelated-chat, and unsupported cases to keep video-chat events from advancing lead fields or changing consent, preserve configured lead-thread routing without creating a lead implicitly, avoid duplicate owner notifications, and keep participant and chat identifiers out of routine logs.

- Document handling of Telegram giveaway service updates such as creation, completion, and winner announcements in owner groups; use synthetic created, completed, winner-selected, delayed, repeated, unrelated-chat, forwarded, and unsupported cases to keep giveaway events from advancing lead fields or changing consent, preserve configured lead routing without creating a lead implicitly, avoid duplicate owner notifications, and keep participant and chat identifiers out of routine logs.

- Document Telegram Business connection lifecycle updates separately from lead messages; use synthetic connected, reauthorized, disabled, revoked, delayed, repeated, out-of-order, and unknown-business cases to refresh only the authorized routing state, stop privileged sends after revocation, avoid creating or advancing a lead implicitly, make duplicate transitions harmless, and exclude business, chat, and user identifiers from routine logs.

- Document Telegram chat-join requests as administrative service updates rather than lead input; use synthetic approved, declined, expired, repeated, delayed, unrelated-chat, forwarded, and malformed cases to require an explicitly configured destination and owner action, avoid creating or advancing a lead implicitly, make duplicate decisions harmless, preserve consent state, and exclude applicant and chat identifiers from routine logs.

- Document verification of Telegram bot-command scopes and menu-button settings after deployment; use synthetic private-chat, owner-group, unrelated-group, administrator, language-specific, missing-command, stale-menu, and unsupported-client cases to expose only the reviewed actions for each context, avoid changing lead or consent state during configuration checks, keep retries idempotent, and exclude chat and user identifiers from routine logs.

- Document Telegram inline queries and chosen inline results as non-lead interactions by default; use synthetic empty, partial, repeated, delayed, chosen-result, unrelated-user, unsupported-format, and malformed cases to return only reviewed public-safe suggestions, avoid creating or advancing a lead or changing consent, keep duplicate selections harmless, require an explicit handoff before collecting contact data, and exclude query text and identifiers from routine logs.

- Document Telegram poll and poll-answer updates as non-lead interactions by default; use synthetic anonymous, non-anonymous, closed, retracted-answer, repeated, delayed, unrelated-chat, and malformed cases to avoid creating or advancing a lead or changing consent, keep duplicate updates harmless, permit an explicit reviewed survey-to-lead handoff only when configured, and exclude question text, voter choices, chat IDs, and user IDs from routine logs.

- Document Telegram chat-boost and boost-removal updates as administrative service events rather than lead input; use synthetic added, renewed, removed, delayed, repeated, unrelated-chat, anonymous-source, and malformed cases to avoid creating or advancing a lead or changing consent, keep duplicate transitions harmless, notify an owner only when an explicit reviewed policy requires it, and exclude booster, chat, and user identifiers from routine logs.

- Document Telegram forum-topic closed, reopened, edited, and deleted service updates separately from lead messages; use synthetic closed, reopened, renamed, deleted, delayed, repeated, unrelated-chat, and unknown-thread cases to update only configured routing metadata, avoid creating or advancing a lead or changing consent, stop sends to unavailable topics without retry storms, make duplicates harmless, and exclude topic, chat, and user identifiers from routine logs.

- Document Telegram shipping, pre-checkout, successful-payment, and refund updates as non-lead service events unless an explicit reviewed commerce flow is enabled; use synthetic shipping, approved, declined, paid, refunded, repeated, delayed, unrelated-chat, and malformed cases to avoid creating or advancing a lead or changing consent, make duplicate updates harmless, never acknowledge a charge without authoritative state, and exclude payment, user, and chat identifiers from routine logs.

- Document Telegram direct-message-topic and suggested-post updates separately from lead messages; use synthetic proposed, approved, declined, edited, withdrawn, delayed, repeated, unrelated-chat, and malformed cases to update only explicitly configured publishing state, avoid creating or advancing a lead or changing consent, keep duplicate transitions harmless, collect contact data only through a reviewed handoff, and exclude post text, topic IDs, chat IDs, and user IDs from routine logs.

- Document Telegram callback-query handling for inline keyboard actions; use synthetic valid-current, stale-button, repeated-tap, delayed, unknown-payload, wrong-chat, unauthorized-user, and malformed cases to bind opaque payloads to one reviewed server-side action, acknowledge promptly without advancing lead state twice, preserve consent and configured routing, reject expired actions safely, and exclude payload contents, chat IDs, and user IDs from routine logs.

- Document Telegram message-reaction-count updates as aggregate engagement events rather than lead input; use synthetic increase, decrease, paid-reaction, delayed, repeated, unrelated-message, unavailable-breakdown, and malformed cases to avoid creating or advancing a lead or changing consent, keep duplicate aggregates harmless, permit only reviewed non-personal analytics when configured, avoid deriving individual identities from counts, and exclude message, chat, and user identifiers from routine logs.

- Document Telegram Business bot-rights updates separately from lead messages; use synthetic rights-granted, rights-reduced, send-revoked, read-revoked, delayed, repeated, unknown-business, and malformed cases to refresh only the authorized capability state, stop privileged actions immediately when rights disappear, avoid creating or advancing a lead or changing consent, keep duplicate transitions harmless, and exclude business, chat, user, and connection identifiers from routine logs.

- Document edited Telegram message and channel-post updates separately from new lead events; use synthetic text-correction, media-caption edit, delayed edit, repeated edit, edit-after-deletion, unrelated-chat, unsupported-content, and malformed cases to update only the previously authorized record, never create or advance a lead from an edit alone, preserve consent and provenance, keep duplicates harmless, and exclude message, chat, and user identifiers from routine logs.

- Document deleted Telegram Business-message updates separately from lead-state changes; use synthetic single-delete, batch-delete, delayed, repeated, unknown-connection, already-redacted, unrelated-chat, and malformed cases to remove or tombstone only the authorized message reference, never delete the lead or alter consent automatically, keep retries idempotent, preserve minimal audit provenance, and exclude business, chat, user, and message identifiers from routine logs.

- Document purchased paid-media updates separately from lead and payment-intent events; use synthetic valid-purchase, repeated, delayed, unknown-user, unrelated-chat, unsupported-media, refunded-later, and malformed cases to acknowledge only the authorized purchase state, never create or advance a lead or change consent automatically, avoid downloading media during routine handling, keep duplicates harmless, and exclude purchase, chat, user, and message identifiers from routine logs.

- Document Telegram message-origin and forwarding metadata without treating it as verified lead identity; use synthetic user-forward, channel-forward, hidden-sender, copied-text, nested-forward, delayed, repeated, and malformed cases to preserve only the reviewed provenance needed for context, never create or advance a lead or change consent from origin metadata alone, avoid dereferencing source chats automatically, keep duplicates harmless, and exclude source, chat, user, and message identifiers from routine logs.

- Document location, live-location, and venue updates as sensitive optional lead context; use synthetic static-location, live-edit, live-stop, venue-without-address, delayed, repeated, unrelated-chat, and malformed cases to store nothing unless the configured flow and consent explicitly require it, never create or advance a lead from coordinates alone, discard precision that is not needed, stop processing live updates promptly, and exclude coordinates, venue, chat, user, and message identifiers from routine logs.

- Document Telegram write-access-allowed updates separately from lead consent and marketing permission; use synthetic attachment-menu, web-app, explicit-request, repeated, delayed, unknown-user, unrelated-chat, and malformed cases to refresh only the transport capability authorized by Telegram, never create or advance a lead or infer communication consent, keep duplicate transitions harmless, stop outbound actions when capability is absent, and exclude chat, user, request, and message identifiers from routine logs.

- Document Telegram shipping-query and pre-checkout-query updates separately from lead capture; use synthetic expected-invoice, unknown-invoice, expired-session, repeated, delayed, currency-mismatch, unsupported-shipping, and malformed cases to acknowledge only the configured payment flow after current authorization checks, never create or advance a lead or change consent automatically, keep replies bounded and idempotent, and exclude invoice, payment, chat, user, and payload identifiers from routine logs.

- Document Telegram giveaway-completed and winner metadata separately from lead capture; use synthetic completed-with-winners, no-winner, delayed, repeated, unrelated-chat, hidden-winner, unknown-giveaway, and malformed cases to update only reviewed campaign analytics when configured, never create or advance a lead or change consent from giveaway status, avoid contacting winners automatically, keep duplicates harmless, and exclude giveaway, chat, user, and message identifiers from routine logs.

- Document proximity-alert and location-derived service messages separately from lead content; use synthetic approach, depart, delayed, repeated, unknown-pair, unrelated-chat, live-location-ended, and malformed cases to leave the active lead step and consent unchanged, store no coordinates or movement history, avoid owner notifications unless explicitly configured for the service event, keep duplicates harmless, and exclude location, chat, user, and message identifiers from routine logs.

- Document Telegram video-chat scheduled, started, ended, and participant-invite service messages separately from lead capture; use synthetic scheduled, started, ended, invited, delayed, repeated, unrelated-chat, and malformed cases to leave the active lead step and consent unchanged, avoid creating contacts or owner notifications unless explicitly configured for the service event, keep duplicates harmless, and exclude chat, user, invite, and message identifiers from routine logs.

- Document Telegram chat-background-set service messages separately from lead capture; use synthetic preset, custom, reset, delayed, repeated, unrelated-chat, mid-flow, and malformed cases to leave the active lead step and consent unchanged, avoid creating contacts or owner notifications from appearance changes, keep duplicates harmless, and exclude background, chat, user, and message identifiers from routine logs.

- Document Telegram users-shared and chat-shared request responses separately from lead capture; use synthetic expected-request, unknown-request, expired-step, repeated, delayed, unauthorized-chat, empty-selection, and malformed cases to accept only the explicitly configured selection flow, never create or advance a lead or infer consent from shared identifiers alone, keep duplicates harmless, and exclude request, user, chat, and message identifiers from routine logs.

- Document Telegram chat-boost-added service messages separately from lead capture; use synthetic first-boost, repeated-boost, delayed, unrelated-chat, anonymous-source, mid-flow, duplicate-update, and malformed cases to leave the active lead step and consent unchanged, avoid creating contacts or owner notifications from boost activity, keep duplicates harmless, and exclude boost, chat, user, and message identifiers from routine logs.

- Document Telegram pinned-message, new-chat-title, new-chat-photo, and delete-chat-photo service messages separately from lead capture; use synthetic each-event, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, missing-payload, and malformed cases to leave the active lead step and consent unchanged, avoid creating contacts or owner notifications from presentation changes, keep duplicates harmless, and exclude chat, user, media, and message identifiers from routine logs.

- Document Telegram connected-website service messages separately from lead capture; use synthetic expected-domain, unknown-domain, repeated, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to leave the active lead step and consent unchanged, never treat a website connection as a submitted lead or marketing opt-in, keep duplicates harmless, and exclude domain, chat, user, and message identifiers from routine logs.

- Document Telegram message-auto-delete-timer-changed service messages separately from lead capture; use synthetic enabled, disabled, shortened, extended, delayed, repeated, unrelated-chat, mid-flow, and malformed cases to leave the active lead step and consent unchanged, keep durable lead records independent of Telegram retention, avoid automatic duplicate owner notifications, and exclude timer, chat, user, and message identifiers from routine logs.

- Document Telegram general-forum-topic-hidden and general-forum-topic-unhidden service messages separately from lead capture; use synthetic hidden, unhidden, delayed, repeated, unrelated-chat, mid-flow, destination-topic-affected, and malformed cases to leave the active lead step and consent unchanged, pause owner routing only when the explicitly configured destination becomes unavailable, keep duplicates harmless, and exclude chat, topic, user, and message identifiers from routine logs.

- Document Telegram chat-boost-removed updates separately from lead capture; use synthetic expired, source-removed, repeated, delayed, unrelated-chat, anonymous-source, mid-flow, and malformed cases to leave the active lead step and consent unchanged, avoid creating, downgrading, or notifying leads from boost lifecycle changes, keep duplicates harmless, and exclude boost, chat, user, and message identifiers from routine logs.

- Document Telegram message-reaction-count updates separately from individual reactions and lead capture; use synthetic aggregate-increase, aggregate-decrease, hidden-voters, delayed, repeated, unrelated-chat, mid-flow, and malformed cases to update only reviewed anonymous analytics when configured, never create or advance a lead or infer consent, avoid contacting reactors, keep duplicates harmless, and exclude chat, message, reaction, and user identifiers from routine logs.

- Document Telegram successful-payment service messages separately from lead capture; use synthetic expected-invoice, unknown-invoice, duplicate, delayed, currency-mismatch, amount-mismatch, refunded-later, unrelated-chat, and malformed cases to reconcile only the configured payment flow after current authorization checks, never create or advance a lead or change consent automatically, keep processing idempotent, and exclude invoice, payment, chat, user, and payload identifiers from routine logs.

- Document Telegram refunded-payment service messages separately from lead capture; use synthetic full-refund, partial-refund-unsupported, duplicate, delayed, unknown-payment, currency-mismatch, unrelated-chat, and malformed cases to reconcile only the configured payment flow against an authoritative prior payment, never create, advance, delete, or contact a lead automatically, keep processing idempotent, and exclude invoice, payment, chat, user, and payload identifiers from routine logs.

- Document Telegram paid-message-price-changed service updates separately from lead capture; use synthetic enabled, disabled, increased, decreased, delayed, repeated, unrelated-chat, mid-flow, and malformed cases to update only explicitly configured paid-message policy after authorization checks, leave the active lead step and consent unchanged, never create or contact a lead from the service event, keep duplicates harmless, and exclude price, chat, user, and message identifiers from routine logs.

- Document Telegram giveaway-created service messages separately from lead capture; use synthetic scheduled, prepaid, channel-linked, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from giveaway metadata, keep duplicate updates harmless, and exclude giveaway, chat, user, and message identifiers from routine logs.

- Document Telegram video-chat-participants-invited service messages separately from lead capture; use synthetic single-invite, multiple-invite, self-invite, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to leave the active lead step and consent unchanged, never create, advance, score, or contact leads from participant invitations, keep duplicates harmless, and exclude chat, participant, user, and message identifiers from routine logs.

- Document Telegram video-chat-scheduled service messages separately from lead capture; use synthetic near-term, future, rescheduled, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to leave the active lead step and consent unchanged, never create, advance, score, remind, or contact a lead from the scheduled chat, keep duplicate updates harmless, and exclude schedule, chat, user, and message identifiers from routine logs.

- Document Telegram forum-topic-created service messages separately from lead capture; use synthetic named-topic, icon-only, general-topic-adjacent, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to leave the active lead step and consent unchanged, never create, advance, score, route, or contact a lead from topic creation, keep duplicate updates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram video-chat-ended service messages separately from lead capture; use synthetic normal-end, short-session, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, missing-duration, and malformed cases to leave the active lead step and consent unchanged, never create, advance, score, follow up, or contact a lead from call completion, keep duplicate updates harmless, and exclude duration, chat, user, and message identifiers from routine logs.

- Document Telegram video-chat-started service messages separately from lead capture; use synthetic expected-chat, unexpected-chat, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, missing-context, and malformed cases to leave the active lead step and consent unchanged, never create, advance, score, route, remind, or contact a lead from call startup, keep duplicate updates harmless, and exclude chat, user, and message identifiers from routine logs.

- Document Telegram forum-topic-closed service messages separately from lead capture; use synthetic expected-topic, destination-topic, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, already-closed, and malformed cases to leave the active lead step and consent unchanged, pause owner routing only when the explicitly configured destination becomes unavailable, never create, advance, score, or contact a lead from topic closure, keep duplicates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram forum-topic-reopened service messages separately from lead capture; use synthetic expected-topic, configured-destination, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, already-open, and malformed cases to leave the active lead step and consent unchanged, resume owner routing only after the explicitly configured destination is revalidated, never create, advance, score, or contact a lead from topic reopening, keep duplicates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram direct-messages-topic-created service updates separately from lead capture; use synthetic expected-topic, named-topic, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, missing-context, and malformed cases to leave the active lead step and consent unchanged, never create, advance, score, route, or contact a lead from topic creation, keep duplicate updates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram direct-messages-topic-closed service updates separately from lead capture; use synthetic expected-topic, configured-destination, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, already-closed, and malformed cases to leave the active lead step and consent unchanged, pause routing only when the explicitly configured destination becomes unavailable, never create, advance, score, or contact a lead from topic closure, keep duplicate updates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram direct-messages-topic-reopened service updates separately from lead capture; use synthetic expected-topic, configured-destination, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, already-open, and malformed cases to leave the active lead step and consent unchanged, resume routing only after the explicitly configured destination is revalidated, never create, advance, score, or contact a lead from topic reopening, keep duplicate updates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram forum-topic-edited service messages separately from lead capture; use synthetic name-change, icon-change, both-changed, delayed, repeated, unrelated-chat, configured-destination, mid-flow, unauthorized-chat, and malformed cases to leave the active lead step and consent unchanged, refresh routing labels only for the explicitly configured destination after revalidation, never create, advance, score, or contact a lead from topic edits, keep duplicate updates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram direct-messages-topic-edited service updates separately from lead capture; use synthetic name-change, icon-change, both-changed, delayed, repeated, unrelated-chat, configured-destination, mid-flow, unauthorized-chat, and malformed cases to leave the active lead step and consent unchanged, refresh routing labels only for the explicitly configured destination after revalidation, never create, advance, score, or contact a lead from topic edits, keep duplicate updates harmless, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram paid-media-purchased service updates separately from lead capture; use synthetic expected-payload, unknown-payload, delayed, repeated, amount-mismatch, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured purchase flow after authorization checks, leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from the purchase event, keep processing idempotent, and exclude purchase, payload, chat, user, and message identifiers from routine logs.

- Document Telegram suggested-post-approved service updates separately from lead capture; use synthetic approved-unchanged, scheduled, price-adjusted, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured suggested-post workflow after authorization checks, leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from approval, keep processing idempotent, and exclude post, price, schedule, chat, user, and message identifiers from routine logs.

- Document Telegram suggested-post-declined service updates separately from lead capture; use synthetic declined-unchanged, declined-after-edit, delayed, repeated, unrelated-chat, mid-flow, unauthorized-chat, unknown-post, and malformed cases to reconcile only an explicitly configured suggested-post workflow after authorization checks, leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from the decline event, keep processing idempotent, and exclude post, chat, user, and message identifiers from routine logs.

- Document Telegram suggested-post-paid service updates separately from lead capture; use synthetic expected-payment, unknown-post, duplicate, delayed, amount-mismatch, currency-mismatch, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured suggested-post workflow against authoritative prior approval, leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from payment, keep processing idempotent, and exclude post, payment, amount, chat, user, and message identifiers from routine logs.

- Document Telegram suggested-post-refunded service updates separately from lead capture; use synthetic full-refund, partial-refund-unsupported, duplicate, delayed, unknown-post, unknown-payment, amount-mismatch, currency-mismatch, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured suggested-post workflow against authoritative prior payment, leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from the refund, keep processing idempotent, and exclude post, payment, amount, chat, user, and message identifiers from routine logs.

- Document Telegram `checklist_tasks_added` service updates separately from lead capture; use synthetic known-checklist, unknown-checklist, duplicate, delayed, empty-task-set, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured checklist workflow against authoritative prior state, leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from the service update, keep processing idempotent, and exclude checklist, task, chat, user, and message identifiers from routine logs.

- Document Telegram `checklist_tasks_done` service updates separately from lead capture; use synthetic known-checklist, unknown-checklist, partial-completion, repeated-completion, reopened-task, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured checklist workflow against authoritative prior state, leave the active lead step and consent unchanged, never create, advance, score, or contact a lead from task completion, keep processing idempotent, and exclude checklist, task, chat, user, and message identifiers from routine logs.

- Document Telegram `direct_message_price_changed` service updates separately from lead capture; use synthetic expected-change, increase, decrease, zero-price, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured messaging-cost policy from authoritative state, leave the active lead step and consent unchanged, never create, advance, score, charge, or contact a lead from the service update, keep processing idempotent, and exclude price, chat, user, and message identifiers from routine logs.

- Document Telegram `gift_upgrade_sent` service updates separately from lead capture; use synthetic expected-upgrade, unknown-gift, duplicate, delayed, unrelated-chat, missing-prior-gift, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured gift workflow against authoritative prior state, leave the active lead step and consent unchanged, never create, advance, score, charge, or contact a lead from the upgrade, keep processing idempotent, and exclude gift, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `unique_gift` service updates separately from lead capture; use synthetic known-gift, unknown-gift, upgraded-gift, duplicate, delayed, unrelated-chat, missing-prior-event, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured gift workflow against authoritative prior state, leave the active lead step and consent unchanged, never create, advance, score, value, charge, or contact a lead from the gift, keep processing idempotent, and exclude gift, owner, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `gift` service updates separately from lead capture; use synthetic known-gift, unknown-gift, duplicate, delayed, refunded-later, upgraded-later, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured gift workflow against authoritative state, leave the active lead step and consent unchanged, never create, advance, score, value, charge, or contact a lead from the gift, keep processing idempotent, and exclude gift, sender, owner, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `paid_message_price_changed` service updates separately from lead capture; use synthetic expected-change, increase, decrease, zero-price, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured paid-message policy from authoritative state, leave the active lead step and consent unchanged, never create, advance, score, charge, or contact a lead from the service update, keep processing idempotent, and exclude price, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `boost_added` service updates separately from lead capture; use synthetic known-chat, unknown-chat, single-boost, multiple-boost, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured boost workflow from authoritative state, leave the active lead step and consent unchanged, never create, advance, score, reward, charge, or contact a lead from the boost, keep processing idempotent, and exclude boost, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `removed_chat_boost` updates separately from lead capture; use synthetic known-boost, unknown-boost, single-removal, multiple-removal, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured boost workflow against authoritative prior state, leave the active lead step and consent unchanged, never create, advance, score, penalize, charge, or contact a lead from the removal, keep processing idempotent, and exclude boost, source, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `chat_boost` updates separately from lead capture; use synthetic known-chat, unknown-chat, new-boost, renewed-boost, source-changed, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured boost workflow against authoritative update identity, leave the active lead step and consent unchanged, never create, advance, score, reward, charge, or contact a lead from the boost, keep processing idempotent, and exclude boost, source, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `edited_business_message` updates separately from lead capture; use synthetic known-message, unknown-message, text-edit, media-edit, repeated-edit, delayed-edit, unrelated-connection, mid-flow, unauthorized-connection, and malformed cases to reconcile only an explicitly configured business-message workflow against authoritative prior state, leave the active lead step and consent unchanged, never create, advance, rescore, or contact a lead solely from the edit, keep processing idempotent, and exclude business, connection, chat, user, message, and content identifiers from routine logs.

- Document Telegram `deleted_business_messages` updates separately from lead capture; use synthetic known-message, unknown-message, single-delete, batch-delete, repeated-delete, delayed-delete, unrelated-connection, mid-flow, unauthorized-connection, and malformed cases to reconcile only an explicitly configured business-message workflow against authoritative prior state, leave the active lead step and consent unchanged, never delete a lead, erase required audit state, advance, rescore, or contact a lead solely from the update, keep processing idempotent, and exclude business, connection, chat, user, message, and content identifiers from routine logs.

- Document Telegram `business_connection` updates separately from lead capture; use synthetic connection-enabled, connection-disabled, rights-changed, known-connection, unknown-connection, duplicate, delayed, unrelated-user, mid-flow, unauthorized-update, and malformed cases to reconcile only an explicitly configured business connection against authoritative state, leave the active lead step and consent unchanged, never create, advance, rescore, message, or contact a lead solely from the connection update, keep processing idempotent, and exclude business, connection, rights, chat, user, and message identifiers from routine logs.

- Document Telegram `message_reaction_count` updates separately from lead capture; use synthetic known-message, unknown-message, count-increase, count-decrease, multiple-reactions, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured aggregate-engagement workflow against authoritative prior state, leave the active lead step and consent unchanged, never identify reactors, create, advance, rescore, reward, or contact a lead from aggregate counts, keep processing idempotent, and exclude reaction, chat, user, message, and content identifiers from routine logs.

- Document Telegram `purchased_paid_media` updates separately from lead capture; use synthetic known-purchase, unknown-purchase, duplicate, delayed, amount-mismatch, unsupported-currency, unrelated-user, mid-flow, unauthorized-update, and malformed cases to reconcile only an explicitly configured paid-media workflow against authoritative prior state, leave the active lead step and consent unchanged, never create, advance, rescore, refund, charge, or contact a lead solely from the purchase, keep processing idempotent, and exclude purchase, payment, media, chat, user, transaction, and message identifiers from routine logs.

- Document Telegram `chat_join_request` updates separately from lead capture; use synthetic approved-chat, unknown-chat, duplicate-request, delayed-request, already-member, expired-invite-link, unrelated-user, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured membership-review workflow against authoritative chat state, leave the active lead step and consent unchanged, never create, advance, rescore, approve, decline, message, or contact a lead solely from the request, keep processing idempotent, and exclude invite, chat, user, request, message, and content identifiers from routine logs.

- Document Telegram `shipping_query` updates separately from lead capture; use synthetic known-invoice, unknown-invoice, supported-address, unsupported-address, duplicate, delayed, amount-mismatch, unrelated-user, mid-flow, unauthorized-update, and malformed cases to update only an explicitly configured checkout workflow against authoritative payment state, leave the active lead step and consent unchanged, never create, advance, rescore, approve shipping, charge, message, or contact a lead solely from the query, keep processing idempotent, and exclude invoice, address, shipping, chat, user, payment, and message identifiers from routine logs.

- Document Telegram `pre_checkout_query` updates separately from lead capture; use synthetic known-invoice, unknown-invoice, valid-total, total-mismatch, supported-currency, unsupported-currency, duplicate, delayed, unrelated-user, mid-flow, unauthorized-update, and malformed cases to update only an explicitly configured checkout workflow against authoritative payment state, leave the active lead step and consent unchanged, never create, advance, rescore, approve payment, charge, message, or contact a lead solely from the query, keep processing idempotent, and exclude invoice, currency, payment, chat, user, query, and message identifiers from routine logs.

- Document Telegram `chat_member` updates separately from lead capture; use synthetic member-joined, member-left, member-restricted, member-promoted, member-demoted, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured membership workflow against authoritative chat state, leave the active lead step and consent unchanged, never create, advance, rescore, approve, ban, message, or contact a lead solely from the membership update, keep processing idempotent, and exclude membership, rights, chat, user, actor, and message identifiers from routine logs.

- Document Telegram `passport_data` service messages separately from lead capture; use synthetic expected-scope, unexpected-scope, duplicate, delayed, empty-data, unsupported-element, decryption-failure, unrelated-user, mid-flow, unauthorized-chat, and malformed cases to route only an explicitly configured identity workflow under its reviewed retention policy, leave the active lead step and consent unchanged, never copy passport fields into lead notes, logs, analytics, owner notifications, or scoring, never create, advance, message, or contact a lead solely from the service message, keep processing idempotent, and exclude passport, credential, file, chat, user, and message identifiers from routine logs.

- Document Telegram `proximity_alert_triggered` service messages separately from lead capture; use synthetic expected-chat, unexpected-chat, threshold-entered, threshold-left, duplicate, delayed, unrelated-user, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured safety workflow with the minimum reviewed state, leave the active lead step and consent unchanged, never store precise location, infer a route, create, advance, rescore, message, or contact a lead solely from the service message, keep processing idempotent, and exclude location, proximity, traveler, watcher, chat, user, and message identifiers from routine logs.

- Document Telegram `giveaway_winners` service messages separately from lead capture; use synthetic known-giveaway, unknown-giveaway, winners-present, no-winners, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured giveaway workflow against authoritative state, leave the active lead step and consent unchanged, never create, advance, rescore, reward, message, or contact a lead solely from the service message, keep processing idempotent, and exclude giveaway, winner, prize, chat, user, and message identifiers from routine logs.

- Document Telegram `giveaway_completed` service messages separately from lead capture; use synthetic known-giveaway, unknown-giveaway, completed-with-winners, completed-without-winners, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to close only an explicitly configured giveaway workflow against authoritative state, leave the active lead step and consent unchanged, never create, advance, rescore, reward, message, or contact a lead solely from the service message, keep processing idempotent, and exclude giveaway, winner, prize, chat, user, and message identifiers from routine logs.

- Document Telegram `chat_background_set` service messages separately from lead capture; use synthetic known-chat, unknown-chat, background-added, background-changed, background-removed, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured presentation workflow, leave the active lead step and consent unchanged, never copy background media or metadata into lead records, create, advance, rescore, message, or contact a lead solely from the service message, keep processing idempotent, and exclude background, media, chat, user, and message identifiers from routine logs.

- Document Telegram `general_forum_topic_hidden` and `general_forum_topic_unhidden` service messages separately from lead capture; use synthetic hidden, unhidden, duplicate, delayed, unknown-forum, unrelated-chat, configured-destination-topic, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured owner-notification routing workflow against authoritative forum state, leave the active lead step and consent unchanged, never reroute sensitive lead content silently or create, advance, rescore, message, or contact a lead solely from the service message, keep processing idempotent, and exclude forum, topic, chat, user, and message identifiers from routine logs.

- Document Telegram `forum_topic_edited` service messages separately from lead capture; use synthetic known-topic, unknown-topic, name-changed, icon-changed, both-changed, duplicate, delayed, unrelated-chat, configured-destination-topic, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured owner-notification routing workflow against authoritative forum state, leave the active lead step and consent unchanged, never reroute sensitive lead content silently or create, advance, rescore, message, or contact a lead solely from the service message, keep processing idempotent, and exclude topic, icon, chat, user, and message identifiers from routine logs.

- Document Telegram `suggested_post_approval_failed` updates separately from lead capture; use synthetic known-post, unknown-post, duplicate, delayed, unsupported-error, retryable-error, nonretryable-error, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured suggested-post workflow against authoritative state, leave the active lead step and consent unchanged, never create, advance, rescore, retry publication blindly, message, or contact a lead solely from the failure update, keep processing idempotent, and exclude post, approval, error, chat, user, and message identifiers from routine logs.

- Document Telegram `video_chat_participants_invited` service messages separately from lead capture; use synthetic known-chat, unknown-chat, one-participant, multiple-participants, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured community-event workflow with the minimum reviewed state, leave the active lead step and consent unchanged, never copy participant lists into lead records, create, advance, rescore, message, or contact a lead solely from the service message, keep processing idempotent, and exclude participant, video-chat, chat, user, and message identifiers from routine logs.

- Document Telegram `video_chat_scheduled` service messages separately from lead capture; use synthetic known-chat, unknown-chat, future-start, past-start, rescheduled-start, duplicate, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured community-event workflow against authoritative chat state, leave the active lead step and consent unchanged, never create, advance, rescore, message, invite, or contact a lead solely from the service message, keep processing idempotent, and exclude schedule, video-chat, chat, user, and message identifiers from routine logs.

- Document Telegram `video_chat_started` and `video_chat_ended` service messages separately from lead capture; use synthetic started-known-chat, ended-known-chat, ended-with-duration, unknown-chat, duplicate-start, duplicate-end, end-without-start, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured community-event workflow against authoritative chat state, leave the active lead step and consent unchanged, never create, advance, rescore, message, invite, or contact a lead solely from either service message, keep processing idempotent, and exclude duration, video-chat, chat, user, and message identifiers from routine logs.

- Document Telegram `suggested_post_paid` and `suggested_post_refunded` updates separately from lead capture; use synthetic known-post, unknown-post, paid, refunded, duplicate-paid, duplicate-refund, refund-without-paid, amount-mismatch, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured suggested-post payment workflow against authoritative payment state, leave the active lead step and consent unchanged, never create, advance, rescore, charge, refund, message, or contact a lead solely from either update, keep processing idempotent, and exclude post, payment, amount, currency, chat, user, and message identifiers from routine logs.

- Document Telegram `suggested_post_declined` updates separately from lead capture; use synthetic known-post, unknown-post, explicit-decline, duplicate-decline, decline-after-approval, decline-after-payment, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to close only an explicitly configured suggested-post workflow against authoritative state, leave the active lead step and consent unchanged, never create, advance, rescore, republish, message, or contact a lead solely from the decline update, keep processing idempotent, and exclude post, decline, payment, chat, user, and message identifiers from routine logs.

- Document Telegram `suggested_post_approved` updates separately from lead capture; use synthetic known-post, unknown-post, approved, approved-with-scheduled-send, duplicate-approval, approval-after-decline, approval-after-payment, delayed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured suggested-post workflow against authoritative state, leave the active lead step and consent unchanged, never create, advance, rescore, publish twice, message, or contact a lead solely from the approval update, keep processing idempotent, and exclude post, approval, schedule, payment, chat, user, and message identifiers from routine logs.

- Document Telegram `direct_messages_topic` context separately from lead capture; use synthetic known-topic, unknown-topic, topic-created, topic-renamed, topic-closed, topic-reopened, duplicate-message, delayed-message, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to route only an explicitly configured owner-notification workflow against authoritative topic state, leave the active lead step and consent unchanged, never copy topic metadata into lead records or create, advance, rescore, message, or contact a lead solely from topic context, keep processing idempotent, and exclude topic, chat, user, and message identifiers from routine logs.

- Document Telegram `message_auto_delete_timer_changed` service messages separately from lead capture; use synthetic timer-enabled, timer-shortened, timer-extended, timer-disabled, duplicate-change, delayed-change, unknown-chat, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured retention-awareness workflow against authoritative chat state, leave the active lead step and consent unchanged, never treat Telegram deletion timing as consent withdrawal or durable-record deletion and never create, advance, rescore, message, or contact a lead solely from the service message, keep processing idempotent, and exclude timer, chat, user, and message identifiers from routine logs.

- Document Telegram pinned-message context separately from lead capture; use synthetic pin-known-message, pin-unknown-message, replace-pin, unpin, duplicate-pin, delayed-pin, unrelated-chat, mid-flow, unauthorized-chat, deleted-source-message, and malformed cases to update only an explicitly configured owner-reference workflow against authoritative chat state, leave the active lead step and consent unchanged, never copy pinned content into lead records or create, advance, rescore, message, or contact a lead solely because a message was pinned, keep processing idempotent, and exclude pinned content, chat, user, and message identifiers from routine logs.

- Document Telegram `connected_website` service messages separately from lead capture; use synthetic expected-domain, unknown-domain, duplicate-connection, delayed-message, domain-changed, website-disconnected-out-of-band, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured account-linking workflow against authoritative state, leave the active lead step and consent unchanged, never treat website connection as marketing consent or copy domain or login metadata into lead records, and never create, advance, rescore, message, or contact a lead solely from the service message, keep processing idempotent, and exclude domain, login, chat, user, and message identifiers from routine logs.

- Document Telegram `successful_payment` service messages separately from lead capture; use synthetic known-invoice, unknown-invoice, expected-amount, amount-mismatch, expected-currency, currency-mismatch, duplicate-payment, delayed-payment, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured payment workflow against authoritative provider state, leave the active lead step and consent unchanged, never create, advance, rescore, grant access, message, or contact a lead solely from an unverified service message, keep processing idempotent, and exclude invoice payloads, payment credentials, amounts, chat, user, and message identifiers from routine logs.

- Document Telegram `refunded_payment` service messages separately from lead capture; use synthetic known-payment, unknown-payment, full-refund, partial-refund-if-supported, duplicate-refund, refund-before-payment-record, amount-mismatch, currency-mismatch, delayed-refund, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to reconcile only an explicitly configured payment workflow against authoritative provider state, leave the active lead step and consent unchanged, never create, advance, rescore, revoke access, message, or contact a lead solely from an unverified service message, keep processing idempotent, and exclude invoice payloads, payment credentials, amounts, chat, user, and message identifiers from routine logs.

- Document Telegram `forum_topic_closed` and `forum_topic_reopened` service messages separately from lead capture; use synthetic known-topic-close, known-topic-reopen, unknown-topic, duplicate-close, duplicate-reopen, reopen-without-close, delayed, configured-owner-destination, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured owner-notification routing workflow against authoritative forum state, leave the active lead step and consent unchanged, never reroute sensitive lead content silently or create, advance, rescore, message, or contact a lead solely from either service message, keep processing idempotent, and exclude topic, forum, chat, user, and message identifiers from routine logs.

- Document Telegram `forum_topic_created` service messages separately from lead capture; use synthetic known-forum, unknown-forum, configured-owner-destination, unconfigured-topic, duplicate-create, delayed-create, topic-already-renamed, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to register only an explicitly configured owner-notification routing target against authoritative forum state, leave the active lead step and consent unchanged, never copy topic metadata into lead records or create, advance, rescore, reroute sensitive content, message, or contact a lead solely from the service message, keep processing idempotent, and exclude topic, icon, forum, chat, user, and message identifiers from routine logs.

- Document Telegram `group_chat_created`, `supergroup_chat_created`, and `channel_chat_created` service messages separately from lead capture; use synthetic expected-owner-chat, unknown-chat, duplicate-create, delayed-create, migrated-group, configured-destination, unconfigured-destination, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured owner-notification setup workflow against authoritative chat state, leave the active lead step and consent unchanged, never create, advance, rescore, copy members, message, or contact a lead solely from a chat-creation service message, keep processing idempotent, and exclude chat type, title, member, user, and message identifiers from routine logs.

- Document Telegram `new_chat_title`, `new_chat_photo`, and `delete_chat_photo` service messages separately from lead capture; use synthetic title-changed, photo-added, photo-replaced, photo-deleted, duplicate-change, delayed-change, unknown-chat, configured-owner-chat, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured owner-presentation workflow against authoritative chat state, leave the active lead step and consent unchanged, never copy titles or photos into lead records or create, advance, rescore, message, or contact a lead solely from appearance changes, keep processing idempotent, and exclude title, photo, media, chat, user, and message identifiers from routine logs.

- Document Telegram `new_chat_members` and `left_chat_member` service messages separately from lead capture; use synthetic member-added, member-removed, bot-added, bot-removed, duplicate-event, delayed-event, member-rejoined, configured-owner-chat, unrelated-chat, mid-flow, unauthorized-chat, and malformed cases to update only an explicitly configured owner-notification or access workflow against authoritative chat state, leave the active lead step and consent unchanged, never copy member profiles into lead records or create, advance, rescore, message, or contact a lead solely from membership changes, keep processing idempotent, and exclude member, chat, user, and message identifiers from routine logs.

- Document Telegram group-to-supergroup migration service messages using paired `migrate_to_chat_id` and `migrate_from_chat_id` handling separately from lead capture; use synthetic known-group-migration, unknown-source, unknown-target, duplicate-pair, target-before-source, delayed-pair, configured-owner-destination, mid-flow, unauthorized-chat, conflicting-mapping, and malformed cases to update only one explicitly configured owner-routing reference against authoritative chat state, leave the active lead step and consent unchanged, never merge lead identities, copy chat history, or create, advance, rescore, message, or contact a lead solely from migration metadata, keep processing idempotent, and exclude source, target, chat, user, and message identifiers from routine logs.

- Document Telegram contact, location, and venue messages as explicit user-provided lead inputs rather than implicit consent or identity proof; use synthetic expected-contact-step, self-contact, third-party-contact, expected-location-step, live-location, stopped-live-location, venue-with-address, duplicate-message, delayed-message, unrelated-step, unauthorized-chat, and malformed cases to accept only the minimum configured field for the active flow after clear consent, never infer ownership, residence, precise movement, or marketing permission from shared metadata, never retain live-location updates beyond the reviewed purpose, keep processing idempotent, and exclude phone numbers, coordinates, addresses, venue, chat, user, and message identifiers from routine logs.

- Document forwarded Telegram messages and `forward_origin` metadata separately from lead capture; use synthetic forwarded-user, forwarded-hidden-user, forwarded-chat, forwarded-channel, copied-without-origin, protected-content, duplicate-forward, delayed-forward, expected-step, unrelated-step, unauthorized-chat, and malformed cases to accept only explicitly requested message content for the active flow after clear consent, never treat forward origin as verified identity, consent, ownership, or contact permission, never copy source metadata into lead records or contact the apparent source, keep processing idempotent, and exclude forwarded content, origin, chat, user, channel, and message identifiers from routine logs.

- Document Telegram reply, quote, and `external_reply` metadata separately from lead capture; use synthetic reply-to-known-message, reply-to-deleted-message, partial-quote, quote-position-mismatch, external-reply-user, external-reply-chat, external-reply-channel, duplicate-reply, delayed-reply, expected-step, unrelated-step, unauthorized-chat, and malformed cases to use only explicitly requested current-message content for the active flow, never copy quoted or external source content into lead records, infer identity or consent from reply context, or contact an apparent source, keep processing idempotent, and exclude quoted content, origin, chat, user, channel, and message identifiers from routine logs.

- Document Telegram link-preview and text-link metadata separately from lead capture; use synthetic plain-URL, generated-preview, preview-disabled, text-link-entity, multiple-links, redirecting-link, private-host-example, duplicate-message, edited-message, expected-step, unrelated-step, unauthorized-chat, and malformed cases to store only explicitly requested user-visible text for the active flow after clear consent, never fetch preview targets during ingestion, copy preview titles or images into lead records, infer identity or consent from domains, follow redirects, or contact linked parties, keep processing idempotent, and exclude URLs, domains, preview content, chat, user, and message identifiers from routine logs.

- Document Telegram `message_thread_id`, `is_topic_message`, and reply-routing metadata separately from lead identity and consent; use synthetic configured-topic, unconfigured-topic, topic-message, general-topic-message, reply-within-topic, reply-across-topic, closed-topic, reopened-topic, duplicate-message, delayed-message, mid-flow, unauthorized-chat, and malformed cases to route only explicitly configured owner notifications against authoritative forum state, leave the active lead step and consent unchanged, never merge leads by thread, copy topic metadata into lead records, or expose sensitive content to another topic, keep processing idempotent, and exclude topic, thread, reply, chat, user, and message identifiers from routine logs.

- Document Telegram `has_media_spoiler` and `show_caption_above_media` presentation metadata separately from lead capture; use synthetic photo-with-spoiler, video-with-spoiler, spoiler-removed-by-edit, caption-above-media, caption-below-media, duplicate-media, delayed-edit, expected-media-step, unrelated-step, unauthorized-chat, unsupported-media, and malformed cases to accept only explicitly requested media or caption content for the active flow after clear consent, never treat spoiler state or caption position as semantic data, bypass media validation, copy hidden previews into lead records, or infer consent from presentation choices, keep processing idempotent, and exclude media, caption, preview, chat, user, and message identifiers from routine logs.

- Document Telegram `message_effect_id` and other visual-effect metadata separately from lead capture; use synthetic no-effect, known-effect, unknown-effect, effect-added, effect-changed-by-edit, duplicate-message, delayed-edit, expected-step, unrelated-step, private-chat, group-chat, unauthorized-chat, and malformed cases to process only the explicitly requested message content for the active flow, never treat an effect as sentiment, priority, consent, identity, or lead score, copy effect metadata into lead records, or trigger owner contact solely from presentation choices, keep processing idempotent, and exclude effect, content, chat, user, and message identifiers from routine logs.

- Document Telegram message and caption entity offsets using the Bot API's UTF-16 code-unit semantics before extracting links, commands, mentions, or formatting; use synthetic ASCII-text, supplementary-plane-emoji, combining-mark, zero-width-joiner-sequence, right-to-left-text, overlapping-entities, out-of-range-offset, truncated-text, edited-caption, duplicate-message, expected-step, unauthorized-chat, and malformed cases to validate entity ranges against the exact received text before using explicitly requested content, never slice by byte or Unicode-scalar index, repair invalid ranges silently, infer identity or consent from mentions, or expose extracted values in logs, keep processing idempotent, and exclude text, entity, link, chat, user, and message identifiers from routine logs.

- Document Telegram `via_bot`, `sender_chat`, and `author_signature` attribution metadata separately from lead identity and consent; use synthetic direct-user-message, sent-via-known-bot, sent-via-unknown-bot, anonymous-group-admin, channel-sender, channel-post-signature, forwarded-channel-content, duplicate-message, edited-message, expected-step, unauthorized-chat, and malformed cases to accept only explicitly requested current-message content for the active flow, never treat attribution metadata as verified identity, consent, ownership, or contact permission, merge leads by channel or bot, or copy signatures into lead records, keep processing idempotent, and exclude bot, sender, signature, channel, chat, user, and message identifiers from routine logs.

### Media album handling

Treat Telegram albums as a bounded group keyed by `media_group_id`, while allowing for out-of-order, delayed, duplicate, or edited messages. Accept only the requested file types, define a short completion window for partial albums, and never use the group identifier as a lead identity or authorization signal.

### Paid media messages

Handle Telegram paid-media or paid-post messages as unsupported input unless the lead flow explicitly requests that content type. Do not attempt to unlock or copy protected media, treat payment metadata as consent or lead identity, or persist purchase details; return a neutral prompt for an allowed attachment and keep retries idempotent.

### Chat background service updates

Treat chat-background changes and similar appearance-only service messages as non-lead events. They must not advance the intake state, reset inactivity timers, create or merge a lead, or copy background metadata into records; ignore duplicate deliveries idempotently and keep routine logs free of chat and message identifiers.

### Pinned-message service events

Treat `pinned_message` service updates as chat administration, not as fresh lead input. Do not recursively ingest the embedded message, advance the current question, revive a closed intake, or copy its sender and content into lead records; ignore duplicate events idempotently and retain no message identifiers in routine diagnostics.

### Chat boost events

Treat chat-boost additions, removals, and boost-source metadata as administrative updates rather than lead input. They must not create or enrich a lead, advance the active question, grant write permission, or infer payer identity; process duplicate deliveries idempotently and exclude user, chat, and boost identifiers from routine logs.

### Suggested-post updates

Treat suggested-post creation, approval, rejection, payment, and refund events as channel workflow metadata rather than lead messages. They must not advance intake, infer consent or payer identity, copy proposed content into CRM records, or reopen a completed lead; handle duplicate and out-of-order lifecycle events idempotently.

### Deleted business-message updates

Treat deleted-business-message notifications as lifecycle signals, not authorization to erase or rewrite CRM data. Match only previously recorded references within the correct business connection, preserve required audit and consent records under the retention policy, and never infer identity, lead withdrawal, or deletion scope from message identifiers alone.

### Write-access service updates

Treat `write_access_allowed` and related access-grant service messages as permission metadata, not as lead consent or contact verification. They must not advance intake, create a CRM record, infer identity, or authorize marketing; acknowledge only within the reviewed flow and process duplicate updates idempotently without retaining service identifiers.

### Connected-website service updates

Treat `connected_website` and similar login-link service messages as account metadata rather than lead input. They must not advance intake, verify identity, grant marketing consent, or copy a domain into CRM fields; show only a neutral safety response when required and process duplicate deliveries idempotently.

### Business-connection lifecycle

Handle business-connection creation, update, and removal as scoped integration state rather than lead content. Revalidate the authorized bot and connection before processing messages, stop intake cleanly after revocation, never merge leads across connections, and exclude connection and user identifiers from routine diagnostics.

### Message-reaction updates

Treat individual and aggregate message-reaction updates as engagement metadata rather than lead answers. They must not advance intake, reopen a lead, infer sentiment or consent, enrich contact records, or reset inactivity timers; process duplicate and reordered updates idempotently and exclude actor and message identifiers from logs.

## Maintenance check — link-preview metadata isolation

Treat Telegram link-preview options and generated web-page preview data as presentation metadata, not as lead answers. Ingestion must not fetch preview URLs, advance the lead flow, infer consent, enrich contact records, or reset inactivity timers from preview metadata; handle absent, changed, duplicate, and delayed previews idempotently and exclude URLs from routine logs.

## Maintenance check — protected-content handling

Treat Telegram protected-content metadata as a forwarding restriction, not as lead consent or a data-classification shortcut. Do not copy, re-host, quote, or forward protected media into owner notifications or exports; preserve the normal retention and authorization checks, make duplicate and edited updates harmless, and keep content flags and identifiers out of routine logs.

## Maintenance check — paid-post metadata isolation

Treat Telegram paid-post flags, star counts, and related commercial metadata as message-delivery context rather than lead answers or payment confirmation. They must not advance intake, change consent, create a transaction, enrich contact records, or reset inactivity timers; process edits, refunds, duplicates, and delayed updates idempotently and exclude monetary and message identifiers from routine logs.

## Maintenance check — automatic-forward isolation

Treat Telegram automatic-forward flags and linked-channel origin metadata as delivery context, not as a new lead message or verified sender identity. They must not advance intake, copy consent, merge contacts, trigger duplicate owner notifications, or reset inactivity timers; process repeated and delayed forwards idempotently and exclude source chat, message, and user identifiers from routine logs.

## Maintenance check — message-effect metadata isolation

Treat Telegram message-effect identifiers and presentation hints as decorative delivery metadata, not as lead answers, sentiment, urgency, or consent. They must not advance intake, rank or enrich a lead, trigger a second owner notification, or reset inactivity timers; process absent, changed, repeated, and unsupported effects idempotently and exclude effect, message, chat, and user identifiers from routine logs.

## Maintenance check — story metadata isolation

Treat Telegram story references, repost details, and story-reply metadata as presentation context rather than lead answers or verified identity. They must not advance intake, copy consent, merge contacts, trigger duplicate owner notifications, or reset inactivity timers; handle expired, unavailable, edited, repeated, and delayed story references idempotently and exclude story, chat, message, and user identifiers from routine logs.

## Maintenance check — offline-message metadata isolation

Treat Telegram Business `is_from_offline` and related delayed-delivery metadata as transport context, not as evidence of sender availability, lead age, consent, or urgency. They must not reorder intake steps, merge contacts, trigger duplicate owner notifications, or reset inactivity timers; process repeated and delayed updates idempotently and exclude timing, connection, message, chat, and user identifiers from routine logs.

## Maintenance check — sender-boost metadata isolation

Treat Telegram `sender_boost_count` and related boost metadata as engagement context, not as lead priority, identity, consent, or payment status. They must not advance intake, enrich contacts, change routing, trigger duplicate owner notifications, or reset inactivity timers; process absent, changed, repeated, and delayed values idempotently and exclude counts, chat, message, and user identifiers from routine logs.

## Maintenance check — business-bot rights validation

Treat Telegram Business bot-rights updates as authorization metadata for explicitly configured business connections, never as lead content or user consent. Validate supported capabilities against the current connection before enabling an action, revoke access promptly when rights narrow, make repeated and delayed updates idempotent, and exclude capability sets, connection, chat, message, and user identifiers from routine logs.

## Maintenance check — sender Business-bot isolation

Treat Telegram `sender_business_bot` and business-connection references as routing metadata, not as verified customer identity, consent, or lead ownership. Accept them only for the currently authorized configured connection, prevent cross-connection contact merges and duplicate owner notifications, make edits and delayed updates idempotent, and exclude bot, connection, chat, message, and user identifiers from routine logs.

## Maintenance check — video-start metadata isolation

Treat Telegram `video_start_timestamp` and related playback-position hints as presentation metadata, not as lead answers, urgency, consent, or evidence that media was viewed. They must not advance intake, enrich contacts, trigger duplicate owner notifications, or reset inactivity timers; process absent, changed, repeated, and unsupported values idempotently and exclude timestamps, media, message, chat, and user identifiers from routine logs.

## Maintenance check — business-connection correlation

Require every Telegram Business message, edit, deletion, and rights update carrying a business-connection identifier to match the currently authorized configured connection before touching lead state. Reject unknown, stale, or cross-tenant identifiers, make repeated and reordered updates idempotent, prevent contact merges and duplicate owner notifications, and exclude connection, bot, chat, message, and user identifiers from routine logs.

## Direct-message topic routing

If Telegram direct-message topics are supported, treat `direct_messages_topic_id` as routing metadata only. Accept it only in configured direct-message contexts, reject missing, stale, or cross-chat topic identifiers, and keep retries idempotent within the same chat and topic. A topic identifier must never merge leads, bypass consent checks, or advance the intake workflow by itself.

## Telegram login URL safeguards

If outbound messages use Telegram `login_url` buttons, allow only reviewed HTTPS origins and construct URLs from server-side configuration. Never place lead details, consent state, chat identifiers, or reusable credentials in the query string, fragment, or button label. Validate returned authorization data independently, enforce a short age limit, and keep retries from creating duplicate lead transitions.

## Telegram copy-text button safeguards

If outbound messages use Telegram `copy_text` buttons, generate their contents from reviewed server-side templates and enforce a short length limit. Never place lead details, consent state, chat identifiers, tokens, or internal URLs on the clipboard, and provide visible nearby text explaining what will be copied. Button retries and duplicate deliveries must not advance lead state or create additional notifications.

## Chosen-chat inline-query safeguards

If Telegram buttons use `switch_inline_query_chosen_chat`, build the query from a reviewed server-side template and restrict eligible chat types to the intended workflow. Never embed lead details, consent state, internal identifiers, or reusable credentials in the query, and treat the chosen destination as user-controlled input. Duplicate selections must not merge leads, advance intake, or create repeated operator notifications.

## Current-chat inline-query safeguards

If Telegram buttons use `switch_inline_query_current_chat`, generate the query from a reviewed server-side template and allow it only in explicitly configured chat contexts. Never embed lead details, consent state, internal identifiers, or reusable credentials in the query, and validate any resulting inline request independently. Repeated button presses must not advance lead state or produce duplicate operator notifications.

## Telegram callback-data safeguards

Generate inline-keyboard `callback_data` from short, versioned server-side tokens rather than lead details or workflow state. Enforce Telegram's size limit, bind each token to the intended action and chat context, expire it promptly, and reject unknown or replayed values idempotently. Button presses must not bypass consent, merge leads, or expose contact information in logs or operator messages.

## Telegram deep-link parameter safeguards

Treat bot `start_parameter` values as untrusted routing hints rather than authorization or lead identity. Use short, opaque, expiring references, validate them against the intended campaign and chat context, and never encode contact details, consent state, internal IDs, or reusable credentials. Replayed, expired, malformed, or cross-campaign links must fail idempotently without merging leads or advancing intake.

## Telegram Web App initialization validation

If a Telegram Web App is introduced, verify `initData` with the bot-token-derived secret before using any field, enforce a short `auth_date` age, and bind one-time query references to the intended workflow. Treat client-decoded user and chat data as untrusted display hints, never authorization. Invalid, stale, or replayed initialization must fail idempotently without creating, merging, or advancing a lead.

## Telegram Web App query-result safeguards

If `answerWebAppQuery` is used, treat each `web_app_query_id` as a short-lived, single-use capability bound to the verified Web App initialization and intended response type. Reject missing, stale, replayed, or cross-workflow identifiers idempotently, and never place lead details or internal state in reusable result payloads. Sending a result must not create or advance a lead unless the normal validated intake step authorizes it.

## Inline-message callback safeguards

When a callback arrives with `inline_message_id` instead of a chat message identifier, resolve the action through a short-lived server-side token and the verified callback sender. Treat the opaque inline identifier only as delivery context, never lead identity or authorization, and keep it out of routine logs. Unknown, stale, or replayed callbacks must fail idempotently without merging leads, advancing intake, or notifying an operator twice.

## Inline-query cache isolation

When answering Telegram inline queries, choose `cache_time` and `is_personal` deliberately. Results derived from user-specific workflow state must be marked personal or use effectively disabled caching, while shared cached results must contain only public, configuration-backed content. Cache keys and result IDs must not expose lead details, consent state, chat identifiers, or reusable credentials, and repeated delivery must not advance intake.

## Reaction-update idempotency

Treat Telegram message-reaction updates as replaceable state keyed by chat, message, actor scope, and update identity rather than as commands to advance lead capture. Duplicate, reordered, or removed reactions must converge to the same stored summary and must never submit consent, reveal lead details, or trigger outbound follow-up. Persist only the minimum reaction metadata required for the workflow, with bounded retention and no reusable credentials.

## Deleted business-message reconciliation

Treat Telegram deleted-business-message updates as idempotent tombstones for known message references, not as instructions to erase an entire lead or consent record. Reordered or repeated deletion notices should converge safely, preserve required audit facts under the configured retention policy, and remove cached message content that is no longer needed. Unknown references must be ignored or recorded minimally without exposing chat identifiers, lead details, or credentials in logs.

## Chat-background update isolation

Treat Telegram chat-background or appearance updates as cosmetic metadata that cannot advance lead capture, alter consent, or trigger notifications. If the interface displays background-aware styling, derive it only from the latest validated update and fall back deterministically when fields are absent or unsupported. Do not retain downloaded artwork, chat identifiers, or user-specific theme data unless the product explicitly needs them and a bounded retention rule exists.

## Message-effect metadata isolation

Treat Telegram message-effect identifiers as presentation-only metadata. They must not alter lead state, consent, routing priority, deduplication keys, or notification eligibility, and unsupported or missing effects should fall back to the same plain-message workflow. Avoid persisting effect identifiers unless needed for rendering diagnostics, and never combine them with lead details, chat identifiers, or reusable credentials in logs.

## Giveaway-completion isolation

Treat Telegram giveaway-completion updates as informational events that cannot create a lead, infer consent, change qualification state, or trigger follow-up. If the product displays giveaway status, reconcile repeated and reordered updates by the referenced message and retain only the minimum public outcome metadata needed for presentation. Do not copy winner identities, chat identifiers, prize details, or credentials into lead records or routine logs.

## Paid-media purchase isolation

Treat Telegram paid-media purchase updates as payment-domain events that cannot create a lead, infer marketing consent, or advance the intake questionnaire. If the product later supports paid content, reconcile purchases through a dedicated idempotent ledger keyed by provider references and keep entitlement state separate from contact details. Do not copy payer identifiers, media payloads, transaction metadata, or credentials into lead records or routine logs.

## Chat-boost removal isolation

Treat Telegram chat-boost removal updates as community-state events that cannot create or disqualify a lead, revoke consent, or trigger follow-up. If boost status is displayed, reconcile repeated and reordered updates by the boost reference and retain only the minimum expiration or source category needed for presentation. Do not copy booster identities, chat identifiers, payment context, or credentials into lead records or routine logs.

## Business-hours snapshot handling

Treat Telegram Business opening-hours data as display configuration, not as evidence that a person consented or that a lead should advance. Normalize timezone and interval boundaries into a versioned snapshot, handle overnight and temporarily unavailable periods deterministically, and fall back to a neutral availability message when data is missing. Do not copy business-account identifiers, private schedules, or credentials into lead records or routine logs.

## Suggested-post approval isolation

Treat Telegram suggested-post approval or rejection updates as publishing-workflow events that cannot create a lead, infer consent, or advance qualification. Reconcile repeated and reordered decisions by the immutable post reference, preserve only the minimum status and timestamp needed for presentation, and keep any payment workflow separate from contact intake. Do not copy draft content, reviewer identity, chat identifiers, or credentials into lead records or routine logs.

## Direct-message price isolation

Treat Telegram direct-message pricing metadata as a messaging-policy input, not as lead qualification, consent, or payment confirmation. Snapshot the validated price and currency context used before sending, handle missing or changed values with a neutral retry path, and keep charging records separate from contact intake. Do not copy recipient identifiers, balances, invoice details, or credentials into lead records or routine logs.

## Gift-upgrade isolation

Treat Telegram gift-upgrade updates as account or commerce events that cannot create a lead, infer consent, change qualification, or trigger follow-up. If upgrade status is displayed, reconcile repeated updates by the immutable gift reference and keep payment or collectible metadata outside contact intake. Do not copy sender identity, recipient identity, value, artwork, chat identifiers, or credentials into lead records or routine logs.

## Gift-transfer isolation

Treat Telegram gift-transfer updates as account or collectible events that cannot create a lead, infer consent, change qualification, or trigger follow-up. If transfer status is displayed, reconcile repeated updates by the immutable gift reference and keep ownership history outside contact intake. Do not copy sender or recipient identity, value, artwork, chat identifiers, payment context, or credentials into lead records or routine logs.

## Gift-conversion isolation

Treat Telegram gift-conversion updates as account or commerce events that cannot create a lead, infer consent, change qualification, or trigger follow-up. If conversion status is displayed, reconcile repeated updates by the immutable gift reference and keep value, settlement, and ownership history outside contact intake. Do not copy identities, balances, collectible metadata, chat identifiers, or credentials into lead records or routine logs.

## Shared user and chat selection handling

Treat Telegram `users_shared` and `chat_shared` service messages as explicit picker results, not as ordinary lead text. Accept them only for a pending, matching request in the configured chat, make repeated or delayed deliveries harmless, and do not create or advance a lead or infer consent from a selection. Persist only the reviewed identifier needed by the workflow, expire unmatched state promptly, and exclude user and chat identifiers from routine logs.

## Unknown-update quarantine

Route unrecognized Telegram update types to a bounded quarantine path instead of interpreting them as messages or lead answers. Record only the update category, schema version, and aggregate outcome, leave the active lead step and consent state unchanged, and make retries harmless. Unsupported payloads must expire without owner notifications, CRM writes, or storage of chat, user, business, message, or file identifiers.

## Bot-command entity handling

Recognize Telegram commands from validated `bot_command` entities and offsets rather than from an unrestricted text prefix alone. Accept only the reviewed command set for the active chat and bot username, treat repeated or delayed commands idempotently, and keep ordinary lead text that merely resembles a command unchanged. Unknown commands must not advance intake, alter consent, or create CRM records, and routine logs should omit message text and identifiers.

## Telegram file-identifier boundary

Treat `file_id` as a scoped retrieval handle and `file_unique_id` as media metadata, never as proof of a sender's identity, consent, ownership, or lead uniqueness. Validate the expected media type and active intake step before retrieval, expire unused handles, and make repeated deliveries idempotent without correlating people across chats. Routine logs and CRM records should omit both identifiers unless a reviewed workflow requires a short-lived reference.

## Link-preview metadata boundary

Treat Telegram link-preview metadata as presentation context, not as verified lead content, identity, consent, or contact information. Do not fetch preview targets automatically, copy titles or descriptions into CRM fields, or let preview changes advance the active intake step; process only the user-submitted text and explicitly requested URL field. Repeated, missing, delayed, or malformed previews must remain idempotent, and routine logs should omit URLs, domains, message identifiers, and preview payloads.

## Dice-result isolation

Treat Telegram dice messages and their numeric outcomes as non-lead content unless a reviewed intake step explicitly requests that interaction. Validate the expected emoji and value range, keep repeated or delayed results idempotent, and do not infer identity, consent, qualification, or purchase intent from a roll. Unsupported dice updates must leave the active lead step unchanged and routine logs should omit chat, user, message, emoji, and result identifiers.

## Contact-request button boundary

Accept a Telegram contact shared through a `request_contact` button only when the active intake step explicitly requested it in the same configured chat. Show the user how the value will be used, validate the expected fields, and do not treat a matching `user_id` or phone number alone as identity proof, marketing consent, or permission to enrich other records. Repeated, delayed, forwarded, or manually entered contacts must remain idempotent, and routine logs should omit contact data and identifiers.
