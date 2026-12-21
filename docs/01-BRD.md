# 01 · Business Requirements Document (BRD)

| | |
|---|---|
| **Project** | Nusa ERP |
| **Organisation** | PT Nusa Pangan Distribusi (NPD), a fictional company |
| **Version** | 0.2, Q1–Q3 resolved |
| **Date** | 21 December 2026 |
| **Author** | Devina Dewi Faustina Basam, Business / System Analyst |
| **Phase** | Fase 0, Blueprint |

NPD, its customers, products and partner factories are fictional. All figures are illustrations for a portfolio project. Tax and food rules follow Indonesian regulations as of 2026 but are simplified; this document is not legal or tax advice.

---

## 1. Background

NPD distributes packaged halal food and drinks made from real ingredients, with limited sugar and salt, to about 850 outlets in Jabodetabek. It buys 120 SKUs from 8 local partner factories, stores them in one warehouse in Cikarang, and delivers with 6 vehicles on 6 daily routes. It has 58 employees and turns over about Rp 4 billion a month (about Rp 48 billion a year).

Every process runs on notebooks, WhatsApp, paper and separate Excel files:

- Salesmen take orders on visits or receive them by phone and WhatsApp. Admin Order retypes them into Excel.
- Credit limits are checked against a receivables file that is updated once a week.
- Product specifications, halal certificates and BPOM numbers sit in paper folders.
- Stock is kept in Excel without batch numbers or expiry dates.
- Routes are planned by hand each morning. Proof of delivery is a paper slip.
- Purchase orders are based on the warehouse head's estimate.
- Journals are typed from piles of invoices. The monthly close takes 10 days.
- Sales commission is calculated by hand in Excel.

Nusa ERP replaces these with one system, delivered module by module over 8 phases.

![Context diagram](context-diagram.png)

## 2. Business problems

| # | Problem | Impact | Root cause | Solved in |
|---|---|---|---|---|
| P1 | Orders are written in notebooks and WhatsApp, then retyped into Excel | Wrong quantities and missed orders | Technological: no single place to enter an order | Sales [F1] |
| P2 | Credit limits are checked against a receivables file updated weekly | Customers with overdue invoices keep getting goods; bad debt grows | Technological: receivables data is up to 7 days old | Sales [F1] |
| P3 | Ingredients, sugar and salt per product exist only on factory spec sheets | A product that breaks NPD's ingredient rules can enter the catalogue | Procedural: no approval step for new SKUs | Sales, product master [F1] |
| P4 | Inquiries and quotations are answered on WhatsApp with no archive; visits and complaints sit in each salesman's notebook | Quotations are not followed up, prices differ between salesmen, taste complaints are ignored | Procedural: no shared record of the sales pipeline | CRM [F2] |
| P5 | Stock is recorded without batch or expiry date | Expired goods pile up; orders are promised for stock that is gone | Technological: stock records lack the fields needed | Warehouse & Stock [F3] |
| P6 | Halal certificates are paper files in a folder | Staff cannot confirm that goods received or sold are certified | Procedural: certification is not checked at the point of use | Warehouse & Stock [F3], Purchasing [F5] |
| P7 | Routes are planned by hand each morning; proof of delivery is paper | Late deliveries, lost delivery slips, disputed invoices | Structural: delivery data never returns to the office in a usable form | Delivery [F4] |
| P8 | Purchase orders are based on the warehouse head's estimate | Fast movers run out while slow movers pile up | Structural: purchasing has no view of stock or sales | Purchasing [F5] |
| P9 | Journals are typed from invoices; the monthly close takes 10 days | Monthly financial statements are always late | Technological: every transaction is entered twice | Accounting [F6] |
| P10 | Sales commission is calculated by hand in Excel | Salesmen dispute their commission | Procedural: commission uses data the salesmen cannot verify | HR & Payroll [F7] |

## 3. Business objectives

Baselines come from the company profile. Targets are proposed for review with management.

| # | Objective | Success measure | Baseline | Target |
|---|---|---|---|---|
| O1 | Enter every order once, at the source | Share of orders entered directly in Nusa ERP | 0%; all retyped | 100% from the end of F1 |
| O2 | Stop selling on credit to customers over their limit or overdue | Share of orders checked against live receivables before release | Weekly check from Excel | 100%; held orders released only by Supervisor Sales |
| O3 | Keep only compliant products in the catalogue | Share of active SKUs with halal number, BPOM number and sugar and salt within NPD limits | Not tracked | 100% |
| O4 | Follow up every inquiry and learn why deals are lost | Share of closed opportunities with a recorded loss reason | No record | 100% of lost deals |
| O5 | Ship the oldest stock first and stop expiry losses | Value of stock written off as expired per month | Not measured | Measured from F3; target set after 3 months of data |
| O6 | Prove every delivery and reconcile driver cash daily | Share of deliveries with recorded proof; days to reconcile cash | Paper slips; reconciled by hand | 100%; same day |
| O7 | Buy based on stock and sales, not estimates | Number of stock-outs of the top 20 SKUs per month | Not measured | Measured from F5; target set after 3 months |
| O8 | Close the books faster | Working days from month end to financial statements | 10 days | 5 days or fewer |
| O9 | Pay commission from data salesmen can check | Commission disputes per month | Frequent, not counted | Commission statement per salesman generated from sales data |

## 4. Stakeholders

| Stakeholder | Count | Interest | Uses Nusa ERP from |
|---|---|---|---|
| Direktur Utama | 1 | Sponsor. Growth, cash flow, on-time financial statements | F1 (dashboard) |
| Manajer Penjualan | 1 | Sales targets, margin; approves discounts above 10% | F1 |
| Supervisor Sales | 2 | Approves discounts from 5% to 10%; releases held orders; watches the pipeline | F1 |
| Salesman | 12 | Takes orders on visits; wants fast entry and a fair commission | F1 |
| Admin Order | 3 | Records orders and inquiries before the 15.00 cut-off | F1 |
| Staf Piutang (AR) | 3 | Records payments; chases overdue invoices | F1 |
| Manajer Keuangan | 1 | Credit policy, cash position | F1 |
| Manajer Operasional | 1 | Approves new SKUs; owns warehouse and delivery | F1 |
| Kepala Gudang and Staf Gudang | 1 + 10 | Receiving, storage, picking by FEFO, stock counts | F3 |
| Koordinator Pengiriman | 1 | Plans the 6 routes | F4 |
| Sopir and Helper | 6 + 6 | Deliver goods, collect cash, get proof of delivery | F4 |
| Staf Utang dan Kas | 2 | Receives driver cash deposits; pays factories and vendors | F4 |
| Staf Pembelian | 2 | Raises purchase orders to factories | F5 |
| Staf Akuntansi | 2 | Journals, tax recap, entry into Coretax | F6 |
| Staf HR dan GA | 3 | Employee data, attendance, payroll | F7 |
| Staf IT | 1 | Users, roles, backups | F1 |
| Customer outlets | ~850 | Correct deliveries, clear invoices, fair terms | Not system users |
| Partner factories | 8 | Clear purchase orders, on-time payment | Not system users |
| DJP Coretax | – | Correct and timely tax data | External; entered by hand |

## 5. Scope

### In scope

| Phase | Period | Module | Main capabilities |
|---|---|---|---|
| F0 | 21 Dec 2026 – 3 Jan 2027 | Blueprint | This document set, process models, data model, backlog. No code. |
| F1 | 4 Jan – 14 Feb 2027 | Sales and dashboard | Customer and product master, orders, credit-limit check, discount approval, invoices with VAT, payments, receivables, returns, login and roles, Power BI sales dashboard |
| F2 | 15 Feb – 7 Mar 2027 | CRM | Inquiries, pipeline with mandatory loss reasons, quotations that convert to orders, visit plans and notes, sampling, complaints, customer segments |
| F3 | 8 Mar – 4 Apr 2027 | Warehouse & Stock | Receiving with batch and expiry, FEFO picking, halal block, stock counts, recall tracing |
| F4 | 5 – 25 Apr 2027 | Delivery | Routes, delivery notes, proof of delivery, driver cash deposits, batch per outlet |
| F5 | 26 Apr – 16 May 2027 | Purchasing | Purchase orders, receipt matching, supplier payments, PPh 23 and PPh 4(2) withholding |
| F6 | 17 May – 13 Jun 2027 | Accounting | Automatic journals, ledger, balance sheet, profit and loss, monthly tax recap, corporate income tax |
| F7 | 14 Jun – 11 Jul 2027 | HR & Payroll | Employees, attendance, salaries, sales commission, PPh 21 |
| Plan | After F7 | Export | Foreign-currency invoices, exchange rates, HS codes, PEB data, 0% export VAT |

![Module map](module-map.png)

### Out of scope

- Online shop or self-service ordering portal for customers
- Mobile app (salesmen use the web app on a phone browser)
- Automatic integration with DJP Coretax; Staf Akuntansi enters tax data by hand
- Automatic bank feeds; payments are entered by staff
- Cloud deployment; the system runs with Docker Compose on a local server

### Interim processes in F1

Sales goes live before Warehouse (F3) and Delivery (F4). Until those modules exist:

| Process | During F1 | Moves to |
|---|---|---|
| Stock check before confirming an order | Admin Order checks the current stock file by hand | Warehouse & Stock [F3] |
| Cash collected by drivers | Staf Piutang records the payment against the invoice in Sales, from the driver's deposit slip | Delivery [F4] |
| Proof of delivery | Paper slip; Staf Piutang marks the invoice as delivered | Delivery [F4] |
| Return inspection | Warehouse inspects on paper; Admin Order records the result in Sales | Warehouse & Stock [F3] |

## 6. Business rules

Rules for F1 are complete. Rules for later phases cover the main policies and are refined in each phase's specification.

### Products and compliance

| # | Rule | Phase |
|---|---|---|
| BR-01 | A product's main ingredients must be recognisable (for example cassava, banana, wheat, soybean, milk, spices). Artificial sweeteners, artificial colourings and hydrogenated oils are not allowed. | F1 |
| BR-02 | Sugar and sodium per SKU are taken from the nutrition label and must be within the limit for its category: ready-to-drink beverages under 6 g sugar per 100 ml; plain UHT milk no added sugar; instant noodles at most 900 mg sodium and 20 g total fat per 100 g; snacks at most 5 g sugar and 200 mg sodium per serving; seasonings at most 5 g sugar and 400 mg sodium per serving. | F1 |
| BR-03 | A new SKU enters the catalogue only after it passes BR-01 and BR-02, has a BPJPH halal certificate number and a BPOM distribution number, and Manajer Operasional approves it. | F1 |
| BR-04 | An SKU without a halal certificate number is blocked: it cannot be ordered from a factory, received, or sold. | F1 (sale), F3 (receipt), F5 (purchase) |
| BR-05 | Each SKU stores its VAT status: normal, or exempt as a basic necessity under PP 49/2022. Plain UHT milk (no added sugar or other ingredients) is exempt; every other SKU, including flavoured UHT milk, carries VAT. | F1 |
| BR-06 | Goods are bought and sold in cartons. Returns are counted in pieces, converted from cartons. | F1 |

### Customers and credit

| # | Rule | Phase |
|---|---|---|
| BR-07 | Every customer has one type: shop/warung, wholesaler, minimarket, or HoReCa. The type sets the price list, payment terms, credit limit and minimum order. | F1 |
| BR-08 | Payment terms and standard credit limits: shop/warung cash on delivery, no credit; wholesaler 14 days, Rp 9 million; minimarket 30 days, Rp 12.5 million; HoReCa 30 days, Rp 12.5 million. | F1 |
| BR-09 | A new credit customer gets 50% of the standard limit for the first 3 months. Limits are reviewed every 3 months: average monthly purchases × (term in days ÷ 30) × 1.25, rounded. Example: a wholesaler buying Rp 15 million a month on 14-day terms gets Rp 8.75 million, rounded to Rp 9 million. | F1 |
| BR-10 | An order is held when open receivables plus the new order exceed the credit limit, or when the customer has an invoice more than 7 days past due. | F1 |
| BR-11 | Only Supervisor Sales can release a held order, with a recorded reason. | F1 |
| BR-12 | A customer record must store an NPWP or NIK, because the tax invoice needs the buyer's identity. | F1 |

### Orders and pricing

| # | Rule | Phase |
|---|---|---|
| BR-13 | Prices: shops pay the retail price; wholesalers and minimarkets pay the wholesale price (5% below retail); HoReCa customers pay their contract price. | F1 |
| BR-14 | A salesman may give up to 5% discount off the price list. Above 5% needs Supervisor Sales; above 10% needs Manajer Penjualan. HoReCa contract prices take no further discount; a price change needs a contract revision. | F1 |
| BR-15 | Orders confirmed before 15.00 ship the next working day; after 15.00, the day after. Working days are Monday to Saturday. | F1 |
| BR-16 | Minimum order: shop/warung 5 cartons, wholesaler 20, minimarket 10, HoReCa 5. A smaller order is not shipped alone; it waits and ships with the same outlet's next order. | F1 |
| BR-17 | Minimarkets accept only goods with at least 60% of shelf life remaining. | F3 |

### Invoicing, payment and tax

| # | Rule | Phase |
|---|---|---|
| BR-18 | VAT on sales is 12% × tax base, where the tax base is 11/12 of the selling price, giving an effective 11%. Exempt SKUs (BR-05) carry no VAT. | F1 |
| BR-19 | Each invoice stores the tax base, VAT, and the tax invoice number issued in Coretax. | F1 |
| BR-20 | A payment receipt above Rp 5 million carries a Rp 10,000 stamp duty. | F1 |
| BR-21 | A payment is applied to the customer's oldest open invoice unless the customer names an invoice. | F1 |
| BR-22 | Cash customers pay the driver on delivery. Drivers deposit cash with Staf Utang dan Kas every afternoon; the deposit must match the day's cash invoices on that route. | F1 interim, F4 |

### Returns

| # | Rule | Phase |
|---|---|---|
| BR-23 | Returns are accepted only for goods damaged or expired on receipt, within 3 days of the delivery date. | F1 |
| BR-24 | A return request is recorded in Sales; the goods are inspected in Warehouse before settlement. The customer chooses the settlement: replacement goods on the next delivery, or a credit note that reduces the open invoice. | F1 interim, F3 |

### CRM

| # | Rule | Phase |
|---|---|---|
| BR-25 | Every inquiry from phone, WhatsApp or a salesman is recorded by Admin Order or the salesman. | F2 |
| BR-26 | A quotation has a validity date. An accepted quotation converts to an order without retyping. | F2 |
| BR-27 | An opportunity cannot be closed as lost without choosing a loss reason from a fixed list. | F2 |

### Warehouse, delivery and purchasing

| # | Rule | Phase |
|---|---|---|
| BR-28 | Every receipt records batch number, expiry date and halal certificate number. | F3 |
| BR-29 | Goods leave the warehouse first-expiry-first-out (FEFO). | F3 |
| BR-30 | The system records which batch went to which outlet, so a recall can list every affected outlet. | F3, F4 |
| BR-31 | Every delivery needs a signed proof of delivery recorded in the system. | F4 |
| BR-32 | Payments for services and equipment rental withhold PPh 23 at 2% of the gross amount, or 4% if the vendor has no NPWP. Warehouse rent withholds final PPh 4(2) at 10%. | F5 |

### Accounting and payroll

| # | Rule | Phase |
|---|---|---|
| BR-33 | Every sales invoice, payment, stock movement, purchase and payroll run creates its journal entry automatically. | F6 |
| BR-34 | The monthly tax recap lists VAT out, VAT in, PPh 21, PPh 23 and PPh 4(2) for entry into Coretax. | F6 |
| BR-35 | Corporate income tax is 22%, with the Pasal 31E reduction (11% on the share of taxable income from the first Rp 4.8 billion of turnover). | F6 |
| BR-36 | PPh 21 uses the monthly effective rates (TER, PP 58/2023) from January to November; December is recalculated with Pasal 17 rates. | F7 |
| BR-37 | Commission is calculated from paid invoices per salesman, using data the salesman can view. | F7 |

## 7. Assumptions, constraints and dependencies

| Type | Item |
|---|---|
| Assumption | Master data for 850 customers and 120 SKUs can be cleaned and imported from current Excel files before F1 go-live. |
| Assumption | Salesmen have phones with a browser and mobile data. |
| Assumption | The Cikarang warehouse is rented, so PPh 4(2) applies to rent. |
| Constraint | One stack for all modules: Python FastAPI, PostgreSQL, Jinja2 with HTMX, Docker Compose. |
| Constraint | Each phase ends with a working module before the next phase starts. |
| Constraint | No paid cloud services. |
| Dependency | The F1 dashboard needs Power BI Desktop and a read-only database connection. |
| Dependency | F3 Warehouse depends on the product master from F1. F6 Accounting depends on transactions from F1 to F5. |

## 8. Risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Salesmen keep taking orders on WhatsApp instead of entering them | Medium | High | Order entry that takes under 2 minutes on a phone; Admin Order enters phone orders on their behalf |
| R2 | Customer data has missing NPWP/NIK or wrong types | High | Medium | Clean-up sprint before go-live; block invoicing for customers without tax identity |
| R3 | Product sugar and salt data is incomplete | Medium | High | Collect nutrition labels from the 8 factories during F0 and F1 |
| R4 | Interim manual stock check in F1 lets orders through without stock | Medium | Medium | Daily stock file shared with Admin Order; F3 replaces it |
| R5 | Tax rules change during the project | Low | Medium | Tax rates stored as settings, not in code |

## 9. Open questions

Resolved on 21 December 2026: Q1 VAT-exempt SKUs (now in BR-05), Q2 return settlement (BR-24), Q3 HoReCa discounts (BR-14).

| # | Question | Owner | Needed by |
|---|---|---|---|
| Q4 | Which loss reasons go on the fixed list for BR-27? | Supervisor Sales | F2 |
| Q5 | Commission rate and basis (paid invoices, margin, or volume)? | Direktur Utama | F7 |
| Q6 | How do salesmen reach the office server from outside: fixed public IP or a free tunnel service? (raised in [system design](04-system-design.md)) | Staf IT, Manajer Keuangan | F1 sprint 1 |
