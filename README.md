# ViRit Field Service Demo

A field-service dispatch console running live on a [ViRit](https://virit.wesolvdit.com)
backend stack. The frontend is one static HTML file; every button calls a real flow on
the server. All data is fake and the stack is in test mode.

**Live demo:** https://jumbledconceptsllc.github.io/virit-field-service-demo/

## Run the journey

Open the demo and click **Run the full journey**, or run each step yourself in any
order — out-of-order steps are refused by the state guards (HTTP 409), which is part
of the demo:

1. **Intake** (`fsIntake`) — validates the customer email, creates the work order as
   `requested`, writes an audit row, logs a notification, indexes it for search.
2. **Schedule** (`fsSchedule`) — only from `requested`; date check, calendar (.ics)
   invite, technician assignment, appointment row.
3. **Start** (`fsStart`) — only from `scheduled`.
4. **Complete** (`fsComplete`) — only from `in_progress`.
5. **Invoice** (`fsInvoice`) — only from `completed`; money component computes
   labor + parts + tax, a template renders the invoice text, a PDF is generated.
   With the prefilled numbers (2 h × $95 + $99.98 parts + 10% tax) the total is
   **$318.98**, and the invoice row, work-order total, rendered text, and PDF input
   all agree to the cent.
6. **Pay** (`fsPay`) — only while the invoice is `issued`; paying twice is refused.
7. **Search** (`fsSearch`) — finds the work order by the unique tag in its title.

Each step shows its live result and latency. Warm, the whole journey takes about
2.5 seconds of flow time. A first call after idle can be slow if a component is cold —
the per-step timer shows that honestly.

## Architecture

The backend is ViRit stack `agent-access-test` (`stk_fraye7hoxvbz`), assembled from
the ViRit component shelf with no custom server code:

- **21 components** — password hashing (Argon2id), JWT auth tokens, Casbin access
  control, calendar files, dates, money arithmetic, PDF builder, templates, search
  engine, cache/counters, feature flags (Flagsmith), QR generator, file storage,
  push notifications (ntfy), inventory (InvenTree), input validation, humanize,
  geo, cron schedule calculator, ID generation, slugify.
- **9 tables** — `fs_customers`, `fs_technicians`, `fs_work_orders`,
  `fs_appointments`, `fs_parts`, `fs_invoices`, `fs_payments`, `fs_notifications`,
  `fs_audit`.
- **7 flows** — `fsIntake`, `fsSchedule`, `fsStart`, `fsComplete`, `fsInvoice`,
  `fsPay`, `fsSearch`, each with state guards that fail with a clear conflict error
  on illegal transitions.

This page calls `POST https://virit.wesolvdit.com/api/x/stack.runFlow` with a
**client key** scoped to exactly those seven flows. Client keys are designed for
public page code: they can run the listed flows and nothing else — no table access,
no stack changes, no other stacks.

Seed data: customer `CUST-1` (Fake Bakery), technician `TECH-1`, dispatcher
`DISP-1`, part `PART-1` (filter, stock tracked in InvenTree with a table mirror).

## Testing notes

Built and stress-tested Dec 17, 2026, as the flagship "cohesive program" test:
does a complicated combination of shelf components work together as a real program,
not just coexist? Money, stock, and state-machine consistency passed. Known cracks
found the same day include cold-start failures after ~75 s on first component use,
search not auto-indexing table inserts, and a Feb 30 date being accepted and
silently shifted in the calendar output.

Full findings summary: [findings.md](findings.md)

## Run it yourself

Any static file server works:

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

The page talks to the live ViRit stack, so the journey works from localhost too.
