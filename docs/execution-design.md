# Execution design

How the [project plan](project-plan.md) turns into working software. Prepared 30 December 2026.

## Starting line

**Show the owner the demo before building the real system.** The demo is `demo/index.html`: one file, in Spanish, that opens in any browser. It needs no server or account.

The goal of the first meeting is one decision: *will the owner hand over a list of real customers and scales for a pilot?* If not, stop there. Little has been spent.

## What the demo shows

| Screen | What to do in the meeting | What it proves |
|---|---|---|
| Public page | Ask for a quote; a WhatsApp message is prepared | Customers can ask with the right details |
| Register | Open "Vencidas", prepare a reminder, record a visit | Past sales become this month's work |
| QR page | Show what a customer sees after scanning the plate | Every installed scale brings customers back |

The register already follows the rule in the plan: a verification lasts one year, and a repair or conversion means the scale must be verified again.

**What is not real:** customers, scales and dates are invented. Prices are market references. Messages are prepared but never sent. Data stays in the browser of whoever is using it, so two phones do not share it.

### Ten-minute script for the owner

1. "How many scales have you sold that you could call today?" Let them answer.
2. Open the register. "These are the ones to call this month." Prepare one reminder.
3. Record a repair and show the scale change to "Falta verificar".
4. Scan or open the QR page. "This plate goes on every scale you visit."
5. Ask for the first 20 real records, and the RUC and phone number to use.

## From demo to product

| Stage | Dates | What exists at the end | Go on if |
|---|---|---|---|
| 0. Demo | Done | Clickable demo and script | A meeting is set |
| 1. Owner meeting | 4 to 8 January | Decision, 20 real records, answers to the plan's seven questions | The owner agrees to a pilot |
| 2. Pilot | 11 January to 5 February | Private register with login, real data, QR pages online | It is used every week |
| 3. Public launch | 8 to 26 February | Public page on the company's own domain, first QR plates printed | Quotes arrive through the page |
| 4. Review | 1 to 31 March | 100 scales recorded, 10 paid jobs | The Phase 1 target in the plan is met |

Dates assume the owner is available in the first week of January. If the meeting moves, everything moves with it.

## Design of the real system

One Django application with a PostgreSQL database.

| Part | Who uses it | Access |
|---|---|---|
| Public page | Anyone | Open |
| QR page | Customer with the plate | Open, through a random code; no name or location |
| Register | Office and technicians | Login |
| Administration | Owner | Login |

### Data

| Record | Main fields |
|---|---|
| Customer | Name, phone, RUC (optional), agreed to be contacted |
| Scale | Plate code, random public code, customer, place, type, capacity, commercial or internal use |
| Visit | Scale, date, work done, technician, price charged, notes, photos |
| Care plan | Scale, start, end, price, status |
| Reminder | Scale, date prepared, who sent it, result |
| Quote | Need, department, capacity, date, result |

The verification date is **calculated from visits**, never typed in by hand, so the two cannot disagree.

### Decisions made now

- **WhatsApp:** open the app with a prepared message and let a person send it. Automatic sending can wait until volume justifies its cost.
- **Phones first:** technicians record visits in the field. Working without signal comes after the pilot, if they need it.
- **QR codes:** the demo uses `BP-0003` in the address, which anyone could guess. The real system must use a random code.
- **Backups:** daily, with one restore tested before real data goes in.

### Build order for the pilot

1. Login, customers and scales, with import from a spreadsheet.
2. Visits and the calculated status.
3. Work list and prepared reminders.
4. QR pages and printable plates.
5. Backup, restore test and handover.

## Who does what

| Role | Responsibility |
|---|---|
| Project lead | Meeting, scope, decisions, weekly check |
| Owner | Company details, prices, permission to contact customers |
| Office | Real records, reminders, quotes |
| Technician | Visits, photos, plates |
| Development | Demo, pilot, launch |

Hold one 20-minute check each week: scales recorded, reminders sent, jobs paid, and what is blocking.

## Needed before real data goes in

- The owner confirms the company behind RUC 80092756-7 and the right to use the name.
- INTN confirms the one-year rule is current and how it treats internal-use scales.
- The company sets its own prices.
- A domain and hosting account are opened **in the company's name**.
- It is agreed in writing who owns the data and the software.
- Someone checks what Paraguay's personal data rules require for the customer list.

## Not now

Weighing app, connection to scale indicators, online payments, invoicing and automatic WhatsApp. Each waits until the pilot shows a need.
