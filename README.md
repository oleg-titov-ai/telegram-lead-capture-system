# 🚀 Telegram Lead Capture System

A simple **n8n + PostgreSQL + Telegram** automation for capturing website leads and sending them directly to a manager or Telegram group.

> Repository status: the schema, SQL functions, website widget and connected but inactive [n8n demo workflow](n8n/workflow-placeholder.json) are checked in. The features below describe the intended integration, not a verified production deployment. Use the [setup checklist](docs/setup-checklist.md) and [architecture notes](docs/architecture.md) before activating any public webhook.

## 🇬🇧 Short Description

**Telegram Lead Capture System** is an automation template for capturing leads from a website form and Telegram bot.

The system can:

- receive leads from a website form;
- start a Telegram bot from a website button;
- ask the customer several short questions;
- save the lead into PostgreSQL;
- notify the owner or a Telegram manager group;
- scale one system across multiple clients and websites.

This project is useful for **B2B, services, manufacturing, supply companies, construction businesses, local services**, and any business that needs fast lead handling.

---

## 🇷🇺 Краткое описание

**Telegram Lead Capture System** — это шаблон автоматизации для приёма заявок с сайта и Telegram-бота.

В репозитории есть демонстрационные SQL-функции, виджет и неактивный workflow n8n. Перед запуском требуется локальная настройка и проверка на синтетических заявках.

Предусмотренные возможности:

- принимать заявки через форму на сайте;
- запускать Telegram-бота по кнопке на сайте;
- задавать клиенту короткие вопросы;
- сохранять заявку в PostgreSQL;
- отправлять уведомление собственнику или в Telegram-группу менеджеров;
- масштабировать одну систему на несколько клиентов / сайтов.

Проект подходит для **B2B, услуг, производства, поставок, строительных компаний, локального бизнеса** и любых ниш, где важно быстро не потерять заявку.

---

## 🖼️ Demo Screenshots

### Website button

![Website button](docs/screenshots/01-website-button.png)

### Website lead form

![Website lead form](docs/screenshots/02-website-form.png)

### Telegram bot flow

![Telegram bot flow](docs/screenshots/03-telegram-bot-flow.png)

### Manager notification

![Manager notification](docs/screenshots/04-manager-notification.png)

### n8n workflow

![n8n workflow](docs/screenshots/05-n8n-workflow.png)

### PostgreSQL lead storage

![PostgreSQL lead storage](docs/screenshots/06-postgresql-leads.png)

More details: [`docs/demo-screenshots.md`](docs/demo-screenshots.md)

---

## 🧩 Architecture

### Website form flow

```text
Website lead form
        ↓
n8n Webhook
        ↓
Normalize website form data
        ↓
PostgreSQL function crm_process_web_lead()
        ↓
Save lead in PostgreSQL
        ↓
Return response to website
        ↓
Send Telegram notification to owner / manager group
```

### Telegram bot flow

```text
Website Telegram button
        ↓
Telegram bot /start client_slug
        ↓
n8n Telegram Trigger
        ↓
Normalize Telegram message
        ↓
PostgreSQL function crm_process_tg_message()
        ↓
Save dialog state / save lead
        ↓
Send reply to customer
        ↓
Send Telegram notification to owner / manager group
```

---

## 🛠️ Tech Stack

- **n8n** — automation workflows
- **PostgreSQL** — lead storage and dialog state
- **Telegram Bot API** — customer communication and manager notifications
- **HTML / CSS / JavaScript** — website widget

---

## 📁 Repository Structure

```text
telegram-lead-capture-system/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── sql/
│   ├── 001_schema.sql
│   ├── 002_functions.sql
│   └── 003_demo_data.sql
├── website/
│   └── lead-widget.html
├── n8n/
│   ├── workflow-notes.md
│   └── workflow-placeholder.json
└── docs/
    ├── architecture.md
    ├── setup-checklist.md
    ├── security.md
    ├── demo-screenshots.md
    └── screenshots/
        ├── 01-website-button.png
        ├── 02-website-form.png
        ├── 03-telegram-bot-flow.png
        ├── 04-manager-notification.png
        ├── 05-n8n-workflow.png
        └── 06-postgresql-leads.png
```

---

## ⚙️ Setup Outline

1. Create a Telegram bot using BotFather.
2. Create a Telegram manager group.
3. Add the bot to the manager group.
4. Create a PostgreSQL database.
5. Run [`sql/001_schema.sql`](sql/001_schema.sql) in the intended database.
6. Run [`sql/002_functions.sql`](sql/002_functions.sql) in the same database.
7. For an isolated demo database, load [`sql/003_demo_data.sql`](sql/003_demo_data.sql) and confirm the demo client exists.
8. Import or recreate n8n workflow.
9. Add PostgreSQL credentials in n8n.
10. Add Telegram credentials in n8n.
11. Replace webhook URL in website widget.
12. Replace Telegram bot username in website widget.
13. Test website form.
14. Test Telegram bot with `/start demo-client`.
15. Check that leads are saved in PostgreSQL.
16. Check that notifications are sent to Telegram group.

See: [`docs/setup-checklist.md`](docs/setup-checklist.md)

---

## 🔐 Security Notes

Never commit:

- Telegram bot token
- PostgreSQL password
- n8n credentials
- real chat ID values
- private webhook URLs
- real customer data
- real leads
- `.env` files with secrets

Use `.env.example` with demo placeholders instead.

See: [`docs/security.md`](docs/security.md)

---

## 🧪 Demo Placeholders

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
```

---

## 📌 Project Tagline

**English:**  
A simple n8n + PostgreSQL + Telegram automation for capturing website leads and sending them directly to a manager group.

**Russian:**  
Простая автоматизация на n8n, PostgreSQL и Telegram для приёма заявок с сайта и отправки их менеджерам в Telegram-группу.

Maintenance note: verify malformed optional form fields are rejected or normalized without creating partial lead records.

Maintenance note: verify repeated webhook deliveries do not create duplicate manager notifications.

Maintenance note: confirm demo webhook responses do not expose internal database IDs or workflow details.

Maintenance note: verify notification retries stop after success and do not resend the same lead to managers.

Maintenance note: confirm portfolio notification examples use synthetic names and contact details only.

Maintenance note: verify demo form validation examples match the current required fields before portfolio review.

Maintenance note: verify duplicate demo submissions resolve to one lead record when the same idempotency key is reused.

Maintenance note: keep demo notification examples traceable to synthetic test submissions without exposing internal identifiers.

Maintenance note: confirm the documented demo webhook request and response fields still match the current form contract.

Maintenance note: verify demo success and validation responses use the documented HTTP status codes.

Maintenance note: keep documented demo payload field names synchronized with the current website form and webhook contract.

Maintenance note: verify webhook timeout handling returns a safe generic response without exposing internal workflow details.

Maintenance note: confirm documented field-length limits match both website validation and backend normalization rules.

Maintenance note: rerun the demo seed after schema migrations and confirm sample leads still satisfy current constraints.

Maintenance note: verify demo reset procedures clear pending notification retries before recording a new end-to-end portfolio run.

Maintenance note: confirm a fresh demo reset leaves no stale dialog state before testing the Telegram `/start` flow.

Maintenance note: confirm demo reset also clears synthetic lead records that could otherwise appear in the next portfolio walkthrough.

Maintenance note: verify a demo reset can be followed by one clean website submission and one clean Telegram flow without carrying over prior state.

Maintenance note: confirm demo reset preserves the required seeded demo client so the documented `/start demo-client` flow remains reproducible.

Maintenance note: after an end-to-end demo, verify the website response, stored lead, and Telegram notification all reference the same synthetic submission.

Maintenance note: verify a completed demo reset leaves zero pending retries before the next portfolio walkthrough begins.

Maintenance note: verify a rejected synthetic webhook does not increment demo lead or notification counters.

Maintenance note: verify an aborted or partial request-body upload creates no lead, retry, deduplication, or notification state.

Maintenance note: verify request-body limits and decode failures release transport resources before any lead or retry state is allocated.

Maintenance note: verify transport-boundary rejections do not increment accepted-lead, retry, or notification metrics and return only a generic client-safe error.

Maintenance note: verify a successful replay of the same synthetic submission preserves one lead and one manager notification.

Maintenance note: verify a compressed request that exceeds the decoded-size limit is rejected before parsing and before any retry or notification state is created.

Maintenance note: verify malformed compressed input returns only a generic client-safe error without incrementing lead or notification metrics.

Maintenance note: verify request-body limits reject oversized input before allocating lead, retry, or notification state.
