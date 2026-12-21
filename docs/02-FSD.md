# 02 · Functional Specification: Phase 1 (Sales and Dashboard)

| | |
|---|---|
| **Version** | 0.1, draft for review |
| **Date** | 21 December 2026 |
| **Covers** | F1, 4 January – 14 February 2027 |
| **Inputs** | [BRD](01-BRD.md) v0.2, [process models](03-process.md) |

This document turns the F1 business rules into user stories with testable acceptance criteria. Later phases get their own specification at the start of the phase. Problem IDs (P), objectives (O) and rules (BR) refer to the BRD. Each story has one matching test case in the test plan, numbered the same way (US-10 → TC-10).

---

## 1. Users in Phase 1

| Role | Count | What they do in F1 |
|---|---|---|
| Salesman | 12 | Enter orders on a phone during visits; request discounts |
| Admin Order | 3 | Enter phone and WhatsApp orders; confirm stock by hand; print documents; record returns |
| Supervisor Sales | 2 | Approve discounts above 5%; release or reject held orders |
| Manajer Penjualan | 1 | Approve discounts above 10%; manage price lists and HoReCa contract prices |
| Manajer Operasional | 1 | Approve new SKUs |
| Staf Piutang | 3 | Record payments and deliveries; follow up overdue invoices; set credit limits |
| Staf Akuntansi | 2 | Record Coretax tax invoice numbers |
| Manajer Keuangan | 1 | Approve credit-limit changes |
| Direktur Utama | 1 | View the dashboard |
| Staf IT | 1 | Manage users and roles; run backups |

## 2. User stories

Priority uses MoSCoW. Points are relative effort for sprint planning (1, 2, 3, 5, 8).

### E1 · Access

| ID | Story | Priority | Points |
|---|---|---|---|
| US-01 | As a user, I want to log in with my own account so that every action is recorded under my name. | Must | 2 |
| US-02 | As Staf IT, I want to create users and assign one role each so that people see only the screens for their job. | Must | 3 |
| US-03 | As Manajer Keuangan, I want every approval, release and limit change logged with user and time so that decisions can be traced. | Must | 3 |

**US-01 acceptance criteria**
- Passwords are stored hashed. Five failed attempts lock the account for 15 minutes.
- A session ends after 8 hours, or 30 minutes without activity.
- A deactivated user cannot log in. The error message does not say whether the account exists.

**US-02 acceptance criteria**
- Staf IT can create, edit and deactivate users. Users are never deleted.
- Each user has exactly one role from section 4. Staf IT cannot change their own role.

**US-03 acceptance criteria**
- The log stores user, time, record, action, old value and new value.
- Log entries cannot be edited or deleted from the application.

### E2 · Product master

| ID | Story | Priority | Points |
|---|---|---|---|
| US-04 | As Admin Order, I want to register a new SKU with ingredients, nutrition values, halal and BPOM numbers so that it can be reviewed. | Must | 5 |
| US-05 | As Manajer Operasional, I want the system to check a new SKU against NPD's limits before I approve it so that non-compliant products never enter the catalogue. | Must | 5 |
| US-06 | As Manajer Penjualan, I want to keep retail, wholesale and HoReCa contract prices per SKU so that every order is priced the same way. | Must | 3 |

**US-05 acceptance criteria**

```gherkin
Feature: New SKU approval (BR-01, BR-02, BR-03)

  Scenario: Drink within the sugar limit
    Given a draft SKU "Teh Melati 350 ml" in category "Ready-to-drink beverage"
    And its sugar is 5.5 g per 100 ml and it uses no artificial sweetener
    And it has a halal certificate number and a BPOM number
    When Manajer Operasional opens the SKU for approval
    Then the compliance check shows "Pass" for ingredients, sugar and certificates
    And the "Approve" button is enabled

  Scenario: Drink over the sugar limit
    Given a draft SKU in category "Ready-to-drink beverage" with 6.2 g sugar per 100 ml
    When Manajer Operasional opens the SKU for approval
    Then the compliance check shows "Fail: sugar 6.2 g/100 ml, limit under 6 g/100 ml"
    And the "Approve" button is disabled

  Scenario: Missing halal certificate
    Given a draft SKU with no halal certificate number
    When Manajer Operasional opens the SKU for approval
    Then the compliance check shows "Fail: halal certificate number missing"
    And the "Approve" button is disabled
```

- Category limits are stored as settings, not in code (BR-02).
- Plain UHT milk is saved as VAT-exempt; all other SKUs as VAT normal (BR-05).

**US-06 acceptance criteria**
- Wholesale price defaults to retail price minus 5% and can be overridden by Manajer Penjualan.
- A HoReCa contract price has a customer, SKU, price, start date and end date. Outside those dates the customer pays the wholesale price.

### E3 · Customer master

| ID | Story | Priority | Points |
|---|---|---|---|
| US-07 | As Admin Order, I want to register a customer with type, address, route and tax identity so that orders and invoices have correct data. | Must | 3 |
| US-08 | As Staf Piutang, I want credit limits and payment terms to default from the customer type so that every customer starts with the standard policy. | Must | 3 |
| US-09 | As Staf IT, I want to import the existing 850 customers and 120 SKUs from Excel so that we do not retype them. | Must | 5 |

**US-07 acceptance criteria**
- Type is one of: shop/warung, wholesaler, minimarket, HoReCa (BR-07).
- NPWP (15 or 16 digits) or NIK (16 digits) is required before the first invoice (BR-12). The customer can be saved without it, but invoicing is blocked.
- Each customer belongs to one of the 6 delivery routes and one salesman.

**US-08 acceptance criteria**

```gherkin
Feature: Default terms and credit limit (BR-08, BR-09)

  Scenario: New wholesaler
    Given a new customer of type "wholesaler"
    When the customer is saved
    Then payment terms are 14 days
    And the credit limit is Rp 4,500,000, which is 50% of Rp 9,000,000
    And the limit returns to Rp 9,000,000 three months after the first invoice

  Scenario: Shop customer
    Given a new customer of type "shop/warung"
    When the customer is saved
    Then payment terms are "cash on delivery"
    And no credit limit is set
```

- A limit above the standard for the type needs Manajer Keuangan's approval.

**US-09 acceptance criteria**
- The import validates every row and produces an error report; no row is saved half-way.
- Imported SKUs start as "draft" and go through US-05 before they can be sold.

### E4 · Orders

| ID | Story | Priority | Points |
|---|---|---|---|
| US-10 | As a salesman, I want to enter an order on my phone during a visit so that the office gets it without retyping. | Must | 8 |
| US-11 | As Admin Order, I want to enter orders received by phone and WhatsApp so that every order is in one place. | Must | 3 |
| US-12 | As the business, I want orders below the minimum to wait for the outlet's next order so that delivery cost stays within limits. | Must | 3 |
| US-13 | As a salesman, I want to request a discount above my limit and see the approval status so that I can answer the customer. | Must | 5 |
| US-14 | As Manajer Keuangan, I want every credit order checked against live receivables so that customers over their limit or overdue do not receive more goods on credit. | Must | 5 |
| US-15 | As Supervisor Sales, I want to release or reject a held order with a reason so that exceptions are deliberate and recorded. | Must | 3 |
| US-16 | As Admin Order, I want to confirm an order after checking stock so that the system sets the ship date and issues the invoice. | Must | 5 |

**US-10 acceptance criteria**
- The order screen works on a 360 px wide phone browser.
- The salesman sees only their own customers, searchable by name or code.
- Price fills in from the customer's price list (BR-13). Quantity is in cartons (BR-06).
- An order with 10 lines can be entered in under 2 minutes by a trained user.
- A saved order shows status "Submitted" and appears in Admin Order's list immediately.

**US-12 acceptance criteria**

```gherkin
Feature: Minimum order (BR-16)

  Scenario: Wholesaler below minimum
    Given customer "UD Sumber Rezeki" of type "wholesaler" with a minimum of 20 cartons
    When an order for 12 cartons is submitted
    Then the order status is "Waiting to combine"
    And it is not sent for confirmation

  Scenario: Next order brings the total over the minimum
    Given "UD Sumber Rezeki" has an order of 12 cartons "Waiting to combine"
    When a new order for 10 cartons is submitted
    Then the system offers to combine both orders into one of 22 cartons
    And the combined order goes through discount and credit checks again
```

**US-13 acceptance criteria**

```gherkin
Feature: Discount approval (BR-14)

  Scenario: Discount within the salesman's limit
    Given an order line with a 4% discount
    When the salesman submits the order
    Then no approval is needed

  Scenario: Discount needs Supervisor Sales
    Given an order line with a 7% discount
    When the salesman submits the order
    Then the order status is "Waiting for discount approval"
    And the request goes to Supervisor Sales

  Scenario: Discount needs Manajer Penjualan
    Given an order line with a 12% discount
    When the salesman submits the order
    Then the request goes to Manajer Penjualan, not Supervisor Sales

  Scenario: HoReCa contract price
    Given a HoReCa customer with an active contract price for the SKU
    When the salesman tries to enter a discount on that line
    Then the discount field is locked
    And the message says "Contract price: no further discount"
```

- The approval level follows the highest discount on any line.
- A rejected discount returns the order to the salesman with the approver's note.

**US-14 acceptance criteria**

```gherkin
Feature: Credit check (BR-10)

  Background:
    Given customer "Minimarket Amanah" has a credit limit of Rp 12,500,000

  Scenario: Within limit
    Given open receivables of Rp 8,000,000 and no overdue invoices
    When an order of Rp 3,000,000 including VAT is checked
    Then the order passes the credit check

  Scenario: Over the limit
    Given open receivables of Rp 11,000,000
    When an order of Rp 2,000,000 including VAT is checked
    Then the order status is "Held: credit limit"
    And the hold shows "Exposure Rp 13,000,000, limit Rp 12,500,000"

  Scenario: Overdue more than 7 days
    Given an invoice that is 9 days past due
    When any order is checked
    Then the order status is "Held: overdue invoice"
```

- Open receivables = unpaid invoice balances + confirmed orders not yet invoiced.
- Cash-on-delivery customers skip the credit check.

**US-15 acceptance criteria**
- Only Supervisor Sales can release or reject a held order (BR-11).
- A reason of at least 10 characters is required for both actions.
- A rejected order is closed and the salesman is notified in the system.

**US-16 acceptance criteria**

```gherkin
Feature: Ship date from cut-off (BR-15)

  Scenario: Confirmed before cut-off
    Given today is Tuesday
    When Admin Order confirms an order at 14:30
    Then the ship date is Wednesday

  Scenario: Confirmed after cut-off
    Given today is Tuesday
    When Admin Order confirms an order at 15:10
    Then the ship date is Thursday

  Scenario: Confirmed on Saturday after cut-off
    Given today is Saturday
    When Admin Order confirms an order at 16:00
    Then the ship date is Tuesday, because Sunday is not a working day
```

- Before confirming, Admin Order ticks "Stock checked" (interim until F3).
- Confirming creates the invoice (US-17).

### E5 · Invoices

| ID | Story | Priority | Points |
|---|---|---|---|
| US-17 | As Admin Order, I want the invoice generated from the confirmed order with VAT calculated so that no one computes tax by hand. | Must | 5 |
| US-18 | As Staf Akuntansi, I want a list of invoices without a tax invoice number so that I can create them in Coretax and record the numbers. | Must | 3 |
| US-19 | As Admin Order, I want to print the invoice and delivery note per route so that drivers take them on delivery. | Must | 3 |

**US-17 acceptance criteria**

```gherkin
Feature: VAT on invoices (BR-05, BR-18)

  Scenario: Taxable goods
    Given an invoice line of Rp 1,200,000 for a VAT-normal SKU
    When the invoice is generated
    Then the tax base (DPP) is Rp 1,100,000, which is 11/12 of the price
    And VAT is Rp 132,000, which is 12% of the tax base
    And the line total is Rp 1,332,000

  Scenario: VAT-exempt plain UHT milk
    Given an invoice line of Rp 600,000 for plain UHT milk
    When the invoice is generated
    Then VAT is Rp 0
    And the line is marked "VAT exempt, PP 49/2022"
```

- VAT rates and the 11/12 factor are settings (risk R5).
- Amounts are rounded to whole rupiah per invoice.
- Invoice due date = delivery date + payment terms.

**US-18 acceptance criteria**
- The tax invoice number is stored on the invoice (BR-19). Once saved, only Staf Akuntansi can change it, and the change is logged.

### E6 · Payments and receivables

| ID | Story | Priority | Points |
|---|---|---|---|
| US-20 | As Staf Piutang, I want to record a payment by cash deposit or bank transfer and apply it to invoices so that receivables are current on the same day. | Must | 5 |
| US-21 | As Staf Piutang, I want to mark an invoice as delivered from the signed slip so that due dates start on the real delivery date. | Must | 2 |
| US-22 | As Staf Piutang, I want an aging report by customer and salesman so that I can chase overdue invoices. | Must | 3 |
| US-23 | As Staf Piutang, I want the payment receipt to show when stamp duty is required so that receipts above the threshold are stamped. | Should | 1 |

**US-20 acceptance criteria**

```gherkin
Feature: Payment allocation (BR-21)

  Scenario: Payment without an invoice reference
    Given a customer with open invoices INV-001 (Rp 3,000,000, oldest) and INV-002 (Rp 2,000,000)
    When a transfer of Rp 4,000,000 is recorded with no invoice named
    Then INV-001 is paid in full
    And INV-002 has Rp 1,000,000 remaining

  Scenario: Overpayment
    Given a customer whose only open invoice is Rp 1,500,000
    When a payment of Rp 2,000,000 is recorded
    Then the invoice is paid in full
    And Rp 500,000 is kept as customer credit for the next invoice
```

- A driver's cash deposit is recorded per route per day and must equal the sum of that day's cash invoices on the route; a difference is flagged (BR-22).

**US-23 acceptance criteria**
- Receipts above Rp 5,000,000 print "Bea meterai Rp 10.000 required" (BR-20).

### E7 · Returns

| ID | Story | Priority | Points |
|---|---|---|---|
| US-24 | As Admin Order, I want to record a return request within 3 days of delivery so that only eligible returns are accepted. | Must | 3 |
| US-25 | As Admin Order, I want to record the inspection result and the customer's choice of settlement so that the customer gets replacement goods or a credit note. | Must | 5 |

**US-24 acceptance criteria**

```gherkin
Feature: Return window (BR-23)

  Scenario: Within 3 days
    Given an invoice delivered on 4 March
    When a return is requested on 7 March for damaged goods
    Then the request is accepted with status "Waiting for inspection"

  Scenario: After 3 days
    Given an invoice delivered on 4 March
    When a return is requested on 8 March
    Then the request is refused with "Return window ended on 7 March"
```

- Reason is "damaged on receipt" or "expired on receipt". Quantity is in pieces and cannot exceed the delivered quantity.

**US-25 acceptance criteria**
- Inspection result is "accepted" or "rejected" with a note. Only accepted returns can be settled (BR-24).
- Replacement adds a zero-price line to the customer's next order.
- Credit note reduces the open invoice, including its VAT, and records the return document (nota retur) number for the VAT adjustment.

### E8 · Dashboard

| ID | Story | Priority | Points |
|---|---|---|---|
| US-26 | As Direktur Utama, I want a sales dashboard so that I can see sales, receivables and held orders without asking for reports. | Should | 5 |

**US-26 acceptance criteria**
- Power BI connects to read-only database views; it cannot change data.
- Pages: sales by day, salesman, customer type and route; top 20 SKUs; receivables aging; held orders by reason; discount approvals by level.
- Figures match the system's own reports for the same period.

## 3. Non-functional requirements

| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Usability | Order screens work on a 360 px phone browser; an order with 10 lines takes under 2 minutes |
| NFR-02 | Performance | Pages load in under 2 seconds on a 4G connection for lists up to 500 rows |
| NFR-03 | Availability | Available Monday to Saturday, 06:30 to 17:30 |
| NFR-04 | Security | Passwords hashed; role check on every page and action; sessions expire per US-01 |
| NFR-05 | Auditability | Approvals, releases, limit changes, price changes and tax invoice numbers are logged (US-03) |
| NFR-06 | Data safety | Daily database backup kept for 30 days; restore tested once per phase |
| NFR-07 | Configurability | Tax rates, credit-limit factors, discount thresholds, cut-off time and nutrition limits are settings |
| NFR-08 | Language | Interface in Indonesian; documents in Indonesian; amounts in rupiah |
| NFR-09 | Integrity | An order, invoice or payment with lines saves completely or not at all |

## 4. Role and permission matrix

C = create, R = read, U = update, A = approve. A dash means no access.

| Function | Salesman | Admin Order | Spv Sales | Mgr Penjualan | Mgr Operasional | Staf Piutang | Staf Akuntansi | Mgr Keuangan | Direktur | Staf IT |
|---|---|---|---|---|---|---|---|---|---|---|
| Users and roles | – | – | – | – | – | – | – | – | – | CRU |
| SKU register | R | CRU | R | R | R | R | R | R | R | – |
| SKU approval | – | – | – | – | A | – | – | – | – | – |
| Price lists, contract prices | R | R | R | CRU | – | R | – | R | R | – |
| Customers | R (own) | CRU | R | R | – | RU | R | R | R | – |
| Credit limits | – | – | – | – | – | CRU | – | A | R | – |
| Orders | CR (own) | CRU | R | R | – | R | – | R | R | – |
| Discount approval 5–10% | – | – | A | A | – | – | – | – | – | – |
| Discount approval above 10% | – | – | – | A | – | – | – | – | – | – |
| Release held order | – | – | A | – | – | – | – | – | – | – |
| Invoices | R (own) | CR | R | R | – | R | R | R | R | – |
| Tax invoice number | – | – | – | – | – | – | CU | R | – | – |
| Payments, deliveries | – | – | – | – | – | CRU | R | R | R | – |
| Returns | R (own) | CRU | R | R | – | R | – | R | – | – |
| Dashboard | Own sales | – | R | R | R | R | R | R | R | – |
| Audit log | – | – | – | – | – | – | – | R | R | R |

## 5. Requirements traceability matrix

| Problem | Objective | Business rule | User stories | Test cases |
|---|---|---|---|---|
| P1 orders retyped | O1 | BR-06, BR-13, BR-16 | US-10, US-11, US-12 | TC-10, TC-11, TC-12 |
| P2 stale credit data | O2 | BR-08, BR-09, BR-10, BR-11 | US-08, US-14, US-15, US-20, US-21, US-22 | TC-08, TC-14, TC-15, TC-20, TC-21, TC-22 |
| P2 discounts not recorded | O2 | BR-14 | US-13, US-03 | TC-13, TC-03 |
| P3 non-compliant SKUs | O3 | BR-01 to BR-05 | US-04, US-05 | TC-04, TC-05 |
| Pricing consistency | O1 | BR-13, BR-14 | US-06 | TC-06 |
| Tax compliance | – | BR-05, BR-12, BR-18, BR-19, BR-20 | US-07, US-17, US-18, US-23 | TC-07, TC-17, TC-18, TC-23 |
| Delivery timing | – | BR-15 | US-16, US-19 | TC-16, TC-19 |
| Returns | – | BR-23, BR-24 | US-24, US-25 | TC-24, TC-25 |
| Management visibility | O1, O2 | – | US-26 | TC-26 |
| Access and accountability | – | – | US-01, US-02, US-03 | TC-01, TC-02, TC-03 |
| Data migration | – | BR-03, BR-12 | US-09 | TC-09 |
| Cash handling (interim) | O6 | BR-22 | US-20 | TC-20 |

Every F1 business rule (BR-01 to BR-16, BR-18 to BR-24) maps to at least one story. BR-17 (minimarket shelf life) needs batch data and moves to F3.

## 6. Sprint plan

F1 runs 6 weeks in three 2-week sprints. Total: 99 points, about 33 per sprint.

| Sprint | Dates | Stories | Points | Goal |
|---|---|---|---|---|
| 1 | 4 – 17 Jan | US-01, 02, 03, 04, 05, 06, 07, 08, 09 | 32 | Users, product and customer master, data imported |
| 2 | 18 – 31 Jan | US-10, 11, 12, 13, 14, 15, 16 | 32 | Orders from entry to confirmation |
| 3 | 1 – 14 Feb | US-17 to US-26 | 35 | Invoices, payments, returns, dashboard, UAT |
