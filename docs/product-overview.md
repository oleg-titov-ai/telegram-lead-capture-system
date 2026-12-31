# Product Overview

## Business Problem

Many small and medium-sized businesses lose leads because website forms, messengers, and manager notifications are disconnected.

A customer leaves a request, but the manager sees it too late, the data is copied manually, or the lead is never saved in a central database.

## Product Idea

Telegram Lead Capture System connects a website form and Telegram bot to one PostgreSQL-based lead workflow orchestrated by n8n.

The same architecture can support several clients or websites through a `client_slug` and client configuration table. The repository provides a website widget, demo SQL, and an inactive [n8n workflow export](../n8n/workflow-placeholder.json) with connected example branches; it is not evidence that a production instance is configured or running.

## Customer Journey

### Website Form

```text
Customer submits website form
        ↓
n8n receives webhook
        ↓
data is normalized and validated
        ↓
valid lead is saved in PostgreSQL
        ↓
website receives public response
        ↓
if requested: owner and configured manager group receive alerts
```

### Telegram Bot

```text
Customer opens bot from website
        ↓
/start contains client identifier
        ↓
private-chat filter
        ↓
bot asks several short questions
        ↓
dialog state is stored in PostgreSQL
        ↓
completed lead is saved
        ↓
if requested: owner and configured manager group receive alerts
```

## Core Product Modules

- website lead widget;
- Telegram bot dialog;
- multi-client configuration;
- n8n orchestration;
- PostgreSQL lead storage;
- dialog state management;
- manager notifications;
- demo placeholders and secure configuration.

Complete server-side field and consent validation and duplicate detection are planned extensions, not implemented guarantees of the current demo. See the [architecture](architecture.md) and [workflow notes](../n8n/workflow-notes.md) for the current validation boundaries.

## Suitable Industries

- B2B suppliers;
- manufacturing;
- construction;
- professional services;
- local services;
- distributors;
- repair companies;
- agencies;
- companies with several websites or branches.

## Intended Business Value

- faster response to new requests;
- fewer lost leads;
- one database for website and Telegram sources;
- easier manager notifications;
- reusable deployment for several clients;
- clear foundation for later CRM integration.

These are design goals, not measured outcomes. Evaluate response time, missed requests and deployment cost in a configured pilot before making comparative claims.

## Recommended Production Extensions

1. lead status pipeline;
2. manager assignment;
3. SLA timers and reminders;
4. duplicate detection by phone and email;
5. CRM synchronization;
6. analytics dashboard;
7. retry queue for failed notifications;
8. audit log for important workflow events;
9. consent and privacy-policy tracking.

## Portfolio Value

The project demonstrates business-process automation, webhook design, Telegram integration, PostgreSQL functions, multi-client architecture, stateful bot dialogs, and secure public documentation.
