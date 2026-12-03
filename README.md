# Instrument Issues Dashboard

Dashboard summarising APIX dQ instrument issues, breakdown frequency and types, and spare-parts inventory monitoring.

Source data: Google Drive > Gen AI Class Project — `Service 2014–2017.xlsx`, `Service 2018–2021.xlsx`, `Spares Inventory.xlsx`. Snapshot of the data as read on 2 December 2026.

## Headline findings

- 307 service records with a job type (200 dated 2014–17 + 3 undated job rows + 104 in 2018–21).
- 37 breakdowns in 2018–21: 6 in 2018, 10 in 2019, 10 in 2020, 11 in 2021 — 55% of 2021 jobs (data to 2 Nov 2021 only).
- Worst serials: 2236646 (10 breakdowns) and 278977 (9).
- Lead breakdown group: APIX–Gasworks communication failures.
- Breakdown downtime: 118 days out of 680 total downtime days — the rest is preventive maintenance and application support, so 680 is not breakdown downtime.
- Most-replaced part: NG APIMS Source Supply PCB, ×12 across both periods.
- Spares inventory: 21 lines / 98 units, all Status OK, but Min Stock, Lead Time and Unit Cost are blank on all 21 lines, so no reorder alert can fire and inventory value is $0 in the file. Only 1 transaction is recorded.
- MFCs and APIX dQ ion sources are not stocked despite ~90-day and 60-day lead times.
- The recommendation sheet's $48,510.54 total is the sum of unit costs only — quantity-adjusted it is $58,521.84.

## Viewing

Open `index.html` in a browser. The dashboard is a static page; no sign-in or server is needed.
