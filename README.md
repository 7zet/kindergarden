# Bog'cha OS

**Multi-tenant kindergarten management in Django 5 and PostgreSQL: children, groups, attendance,
check-in/out, billing, cash desk, staff, Telegram and the kitchen and stock workflow in one system.**

> **Status: pilot-ready.** 106 automated tests on CI against PostgreSQL 16, Redis 7 and Python 3.13.
> Django system check clean. Payme and Click webhooks wait on the merchant contract.

---

## Highlights

| | |
|---|---|
| **Balances are never stored** | An invoice balance is computed by `Invoice.objects.with_balance()`. Two sources of the same number eventually disagree, so there is only one. |
| **Tariffs are versioned, not edited** | A price change appends a row, and the amount is copied onto the invoice, so reports for past months never move. |
| **Stock is a ledger** | There is no stock-level column: the balance is receipts minus issues over `StockMove`. Movements are never deleted — a mistake is reversed with a counter-entry. |
| **Idempotent by construction** | Invoice generation can run any number of times without producing a duplicate. Payments are unique on `method + external_id`, so a provider that sends the same webhook twice writes once. |
| **Allocation is a rule, not a setting** | Money always goes to the oldest debt. Anything left over stays as credit and closes the next invoice automatically. |
| **The money engine does not import Django** | `apps/billing/engine.py` is plain Python with its own tests. When a figure is wrong, there is exactly one file to read. |
| **One super role, permissions everywhere else** | A user with `is_owner=True` creates roles and grants permissions. No code anywhere checks a role *name* — only a permission. |
| **Outbox for Telegram** | If Redis drops, messages are held in a PostgreSQL outbox table and resent once the connection is back. |

## Architecture

```
apps/
  accounts/    User, Role, AuditLog
  school/      Kindergarten, BillingPolicy, WorkingCalendar, Tariff, Discount,
               Group, Child, Person, ContactChild, Enrollment
  attendance/  Attendance, MonthLock
  billing/     Invoice, InvoiceLine, Payment, Allocation
               engine.py    <- all arithmetic, Django-free, unit-tested
               services.py  <- the operations that touch the database
  operations/  cross-cutting operational tasks
  kitchen/     menu, recipes, ingredients, stock, plan vs actual
  web/         views, forms, urls
templates/
```

**Contact identity is not keyed on a phone number.** `Person` is a real human being; `ContactChild`
holds that person's relationship to one specific child, together with the per-child permissions
`can_pickup`, `is_payer` and `has_app_access`. One person links to several children and opens all of
them with a single rotating QR code. Records that share a phone number are never merged automatically —
an administrator confirms the merge under Settings → Contacts.

**Stack:** Django 5 · PostgreSQL · Celery + Redis · Telegram Bot API and Mini App (HMAC-verified) ·
Python 3.13

## Modules

- **Dashboard** — billed, collected and outstanding for the month, oldest debtors first
- **Groups** — group card plus the daily attendance screen
- **Children** — register, contract, full financial history
- **Payments** — invoices (with an issue button) and payments received
- **Debts** — open balances with days overdue
- **Reports** — collection rate by month, broken down by group
- **Settings** — billing policy, tariffs, discounts, roles
- **Kitchen** — daily menu, portion norms, ingredients, stock in and out, the frozen plan, actual
  consumption, reversals and a monthly Excel report

### Configurable policy

Mid-month join and leave (pro-rata by day / half month / full month), full-month absence (charged in
full / by percentage / not charged), invoice issue day, payment due date, rounding step, and the
overpayment mode.

**Attendance does not change a billed amount directly.** Only the full-month-absence policy feeds
billing. In the kitchen module, the number of children present at the moment of confirmation is
frozen onto the menu plan.

## Tests

```bash
python -m pytest
```

106 tests on CI against PostgreSQL 16, Redis 7 and Python 3.13. `apps/billing/engine.py` carries its
own unit tests and runs without Django.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a PostgreSQL database with a strong password, fill in `.env`, then:

```bash
python manage.py migrate
python manage.py seed
python manage.py runserver
```

Open http://127.0.0.1:8000. `seed` creates demo data: 18 children, 3 groups, 3 tariffs, 3 monthly
invoices, attendance and payments. For a clean environment, create a fresh database and run `migrate`
only.

| Login | Phone | Password |
|---|---|---|
| Owner | +998901112233 | admin123 |
| Teacher | +998901112244 | admin123 |

### Opening a new kindergarten

One command creates a tenant with no demo data, the default billing policy, the Director / Accountant /
Teacher roles and the owner account:

```bash
python manage.py onboard_kindergarten --name "New kindergarten" --owner-name "Owner name" \
  --owner-phone "+998901234567" --password "strong-password"
```

In production, `.env.example` requires `DJANGO_DEBUG=False`, explicit domains, a strong `SECRET_KEY`,
PostgreSQL and HTTPS. See [DEPLOY.md](DEPLOY.md).

### Telegram bot and check-in/out

Put `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME`, a long random `TELEGRAM_WEBHOOK_SECRET`,
`PUBLIC_BASE_URL` and `TELEGRAM_MINI_APP_URL` in `.env`. Once the HTTPS domain is live:

```bash
python manage.py set_telegram_webhook
```

Telegram messages, automatic invoices, debt reminders, announcements and the director's end-of-day
summary need Redis and two background processes:

```bash
celery -A config worker --loglevel=INFO     # Windows: add --pool=solo
celery -A config beat --loglevel=INFO
```

Give a staff member the `Reception` role, or grant check-in/check-out permissions to a role of your
own. Parents are linked from the child's card with the `Telegram` button next to the contact, which
issues a one-time link valid for 15 minutes.

Not committed: `.env`, backups and dumps, logs, media, the virtualenv, the Celery schedule and
collected static files.

## Next steps

1. Test the kitchen norms and the real stock workflow in a pilot kindergarten
2. Payme / Click webhooks, once the merchant contract is in place
3. Restore-from-backup drill and a load test at 500 children

## Docs

[Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Deployment](DEPLOY.md) ·
[Product roadmap](PRODUCT_ROADMAP.md) · [Project documentation](PROJECT_DOCUMENTATION.md)

License: proprietary, all rights reserved.

---

Built by [Ahror](https://github.com/7zet). Uzbek version: [README.uz.md](README.uz.md)
