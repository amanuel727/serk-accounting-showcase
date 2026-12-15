# Serk Accounting: Full Accounting Suite (Sales to Payroll)

A complete small-business accounting package: the depth of classic desktop accounting with a modern web interface.

**Status:** core modules built and tested on sample books (the screenshot shows a test payroll).

## Screenshot

![Payroll](screenshots/5-accounting-payroll.png)

## What it does

- Customers and sales, vendors and purchases, banking with statement import and reconciliation
- Inventory with costing, ten price levels, work tickets, routings and production plan
- Fixed assets, budgets, departments, 13th period, batch posting
- Payroll with loans, payslips and salary transfer lists
- Several companies in one install; fiscal year on Gregorian or Ethiopian months
- Permissions, period lock-out, before/after audit, backup and restore; spreadsheet import of opening data

## Architecture

```mermaid
flowchart LR
  W[React front end] --> API[Go server]
  API --> PG[(PostgreSQL<br/>one database, many companies)]
```

- 17 end-to-end test suites plus browser checks at desktop and phone sizes

---

This repository is a showcase: it holds the description, screenshots and architecture only. The source code is private. Code walkthroughs are available on request.

Built by Aman G. ([github.com/amanuel727](https://github.com/amanuel727)), Serk Group, Mekelle, Ethiopia.
