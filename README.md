# Accounting templates (Excel)

Four Excel workbooks for day-to-day accounting at a transport company, cleaned up as templates: a fleet trip register, a payroll register, a revenue and expense tracker, and a project cost ledger. Each workbook keeps a data-entry sheet separate from a dashboard that recalculates from it.

**All data in these files is invented sample data.** Names, companies, amounts and dates are made up. Nothing in them comes from a real business.

The formulas are written to work on any version of Excel, with no macros or add-ins.

## 01 Fleet Operations Dashboard

`01-Fleet-Operations-Dashboard.xlsx`

One sheet per truck, each holding a 25-column trip register built as an Excel Table. Above the register, a KPI panel calculates revenue, collected and outstanding amounts, profit margin, kilometres from the two odometer readings, trip count with COUNTA, and a collection ratio. Each trip row works out its own fuel value from litres, sums six expense columns, calculates the balance against the contractor's advance, and labels the payment status with a nested IF. Conditional formatting colours the settlement column.

## 02 Payroll Register and Dashboard

`02-Payroll-Register-and-Dashboard.xlsx`

A salary register built as a structured table, with XLOOKUP pulling each person's base salary from the employee list and an IF guard on the remaining balance. The dashboard sums the table columns into borderless KPI cards, breaks the total down per employee with SUMIFS, and shows each share of the total and repayment percentage, alongside a component breakdown of basic salary, extra, advances, custody, deductions and payments. The salary lookup uses INDEX and MATCH, so it works in every Excel version.

## 03 Revenue and Expense Tracker

`03-Revenue-and-Expense-Tracker.xlsx`

Two ledgers, one for revenue and one for expenses, feeding a dashboard that compares any chosen month with the month before it. Month boundaries come from EDATE and totals from SUMIFS, and the tables show variance, percentage change and an up or down status. The type breakdowns are driven from a Data sheet, and the dashboard writes its own summary sentences. A separate sheet reconciles cash against bank with SUMIF.

## 04 Project Cost Ledger

`04-Project-Cost-Ledger.xlsx`

A four-phase project with one sheet per phase, each row tracking spend against a running budget balance. Phase totals roll up into a summary block that feeds the dashboard: budget, actual cost, remaining, share of budget spent, revenue, profit and margin, plus a phase-by-phase comparison and an in-cell spend bar built with REPT. The payment schedule checks itself: instalment shares have to total 100% and the instalments have to equal the contract value.
