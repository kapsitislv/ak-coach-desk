# AK Coach Desk

A single-page dashboard for a fitness coach: weekly client check-ins, consultations, tasks and billing in one place. It reads the billing data that the business's n8n automations already maintain, so the coach never has to open a spreadsheet to see who has paid.

Built for **AK Fitness**, an online coaching business in Riga, Latvia, for the coach who runs it day to day. The interface is in Latvian.

## The problem

The coaching business already had automated billing ([n8n-billing-automation](https://github.com/kapsitislv/n8n-billing-automation)), but the coach's own week was still spread across places:

- weekly check-ins tracked in her head or in notes: whose workouts are programmed, who has had feedback
- consultations and follow-up tasks in a separate calendar or list
- billing status only visible by opening the shared Google Sheet and reading Latvian column names
- one-off payments (a consultation, a single training plan) added to the sheet by hand, in the right format, without breaking the automations that read it

## What it does

| Area | What the coach sees and does |
|---|---|
| **Overview** | This month's paid vs invoiced total, upcoming consultations, open tasks, weekly check-in progress |
| **Weekly check-ins** | One card per active client per week: "workouts ready" and "feedback given" toggles, plus a note. A note can be turned into a task or carried over so it shows on the client's row next week. Each client has their own check-in day. Browse back and forward by week |
| **Consultations** | Read from the coach's Google Calendar, upcoming and past, with Meet and calendar links. New ones are booked straight into the calendar, with a Meet link for online sessions and an optional invite to the client |
| **Tasks** | Other to-dos and reminders, optionally tied to a client and a date |
| **Billing** | Bar chart of paid vs outstanding per month; click a month for its invoices. Add a one-off payment, which goes into the billing sheet through n8n |
| **Clients** | The client list straight from the billing sheet (service, rate, payment day, current invoice), with per-client check-in settings |

Light and dark themes, works on a phone.

## Architecture

```mermaid
flowchart LR
  subgraph CA[Claude artifact · index.html]
    UI[Dashboard UI<br/>vanilla JS]
    DB[(Artifact storage<br/>check-ins, notes,<br/>tasks, invoice history)]
  end
  GS[(Google Sheet<br/>Klienti<br/>billing source of truth)]
  N8N[n8n workflow<br/>one-off payment]
  CAL[(Google Calendar<br/>coach's calendar)]
  BILL[Billing workflows<br/>invoices, reconciliation]

  UI <-->|window.claude db| DB
  UI -->|Google Drive connector<br/>CSV export, every 5 min| GS
  UI -->|n8n connector<br/>execute_workflow + get_execution| N8N
  N8N -->|append ONE_OFF row| GS
  UI <-->|Google Calendar connector<br/>list_events + create_event| CAL
  BILL <--> GS
```

The page runs as a [Claude](https://claude.ai) artifact and uses two runtime capabilities:

- **Storage** (`window.claude.use("db")`): its own collections for `feedback`, `tasks`, `clientPrefs` and `payments`, with live `onSnapshot` updates.
- **Connectors** (`window.claude.use("mcp")`): the Google Drive connector reads the billing sheet as CSV, the Google Calendar connector reads and creates consultations, and the n8n connector runs the one-off payment workflow.

There is no backend of its own and no API keys in the page. Access goes through the signed-in user's own connectors.

## Design decisions

- **The billing sheet stays the single source of truth, and the dashboard doesn't edit it directly.** The billing automations depend on its exact columns and formats. The dashboard only reads it; the one write it needs (a one-off payment) goes through an n8n workflow that validates the input and appends a correctly shaped row with status `ONE_OFF`, which the invoice and reminder workflows know to skip. Invoices that come from the sheet can't be marked paid in the dashboard: it tells the coach to change it in the sheet, and the dashboard follows.
- **The calendar is the source of truth for consultations.** The coach already books sessions in Google Calendar, so the dashboard reads them from there instead of keeping a second list that drifts. Only events that look like consultations (title or description mentions nutrition, consultation, meal plan or measurements, or that were added from the dashboard) are shown, so private appointments stay out. Bookings made in the dashboard notify no one unless the coach enters the client's email.
- **Dashboard-only data lives in the dashboard's own storage.** Check-in days, weekly toggles and notes have nothing to do with billing, so they never touch the sheet. That removes any chance of write conflicts with the automations.
- **Invoice history is copied, not re-read.** Each sheet row holds only a client's *current* invoice and is reused every cycle. The dashboard copies every invoice it sees into `payments/inv-<number>`, writing only when something changed, so monthly and year-to-date totals survive after the row moves on.
- **Columns are matched by header name**, not position, so moving a column in the sheet doesn't break the dashboard.
- **Errors say what to do, in plain language.** Each connector error code (expired sign-in, missing connector, permission needed, blocked by policy) maps to a specific Latvian message. When n8n doesn't answer, the message says the row *may* have been added and to check the sheet before retrying, rather than retrying blindly and risking a duplicate.
- **Running the workflow is asynchronous.** `execute_workflow` only starts a run, so the page polls `get_execution` for the result and reports the validation error if the workflow rejected the input.

## What's in this repo

```
index.html              the whole dashboard: markup, styles and script in one file
CHANGELOG.md            what changed between versions
n8n/one-off-payment.json  the n8n workflow behind "add one-off payment", importable
```

Identifiers have been replaced with placeholders: `YOUR_GOOGLE_SHEET_ID` (in the script and two "open sheet" links), `YOUR_N8N_WORKFLOW_ID`, `YOUR_CALENDAR_ID` (the coach's calendar, usually her Google account email), and `YOUR_RANDOM_WEBHOOK_PATH` in the workflow. No client data is stored in the page; it all loads at runtime.

## Running it

The dashboard needs Claude's artifact runtime for storage and connectors, so it is published as a Claude artifact, not hosted on its own. Opened as a plain file, it shows its layout and a notice that saved data can't load outside claude.ai.

To use it with your own data: publish `index.html` as a Claude artifact, connect the Google Drive, Google Calendar and n8n connectors, set the sheet, calendar and workflow IDs, and import `n8n/one-off-payment.json` into n8n.

## Stack

Vanilla JavaScript, HTML and CSS (no framework, no build step) · Claude artifact runtime (storage + MCP connectors) · Google Drive / Google Sheets · n8n

## What I'd do next

- Use the stable client IDs from onboarding as the key everywhere, instead of names.
- Pull check-in completion from CoachRx automatically, once there is a reliable way to read it.
- A weekly summary email to the coach: who still needs feedback, which payments are overdue.
