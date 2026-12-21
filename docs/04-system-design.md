# 04 · System Design

| | |
|---|---|
| **Version** | 0.1, draft for review |
| **Date** | 21 December 2026 |
| **Covers** | Whole ERP at concept level; Phase 1 in detail |

Story IDs (US) refer to the [FSD](02-FSD.md); rule IDs (BR) to the [BRD](01-BRD.md).

## 1. Use cases, Phase 1

![Phase 1 use cases](usecase-f1.png)

Grey use cases are never started by an actor directly; they run inside another use case («include») or add an optional path («extend»).

### UC-01 · Enter and confirm an order

| | |
|---|---|
| **Actors** | Salesman or Admin Order (primary); Supervisor Sales, Manajer Penjualan (approvers) |
| **Stories** | US-10 to US-17 |
| **Rules** | BR-06, BR-10, BR-11, BR-13 to BR-16, BR-18 |
| **Precondition** | User logged in; customer active; every SKU on the order approved |
| **Trigger** | An outlet places an order during a visit, by phone or by WhatsApp |

**Main flow**
1. User picks the customer. The system shows the customer's type, terms, credit status and open orders.
2. User adds products and quantities in cartons. The system fills the price from the customer's price list or contract.
3. User submits. The system checks the minimum order for the customer type.
4. The system checks discounts. All lines are within 5%.
5. The system runs the credit check against live receivables. The order passes.
6. Admin Order checks stock in the daily stock file and ticks "Stock checked".
7. Admin Order confirms. The system sets the ship date from the 15.00 cut-off and creates the invoice with VAT.

**Alternative flows**
- **3a. Below minimum:** status becomes "Waiting to combine". When the same outlet's next order arrives, the system offers to combine them; the combined order restarts at step 3.
- **4a. Discount above 5%:** status becomes "Waiting for discount approval". Supervisor Sales (up to 10%) or Manajer Penjualan (above 10%) approves and the flow continues at step 5, or rejects and the order returns to the salesman with a note.
- **4b. HoReCa contract line:** the discount field is locked.
- **5a. Over limit or overdue more than 7 days:** status becomes "Held". Supervisor Sales releases it with a reason (continue at step 6) or rejects it (order closed).
- **6a. Not enough stock:** Admin Order edits quantities with the customer's agreement and resubmits, which restarts at step 3.

**Postcondition:** order confirmed, ship date set, invoice open, receivables updated.

### UC-02 · Record a payment

| | |
|---|---|
| **Actor** | Staf Piutang |
| **Stories** | US-20, US-21, US-23 |
| **Rules** | BR-20, BR-21, BR-22 |
| **Precondition** | Customer has at least one open invoice, or the payment is a driver's cash deposit |
| **Trigger** | A bank transfer appears on the statement, or a driver hands in cash |

**Main flow**
1. Staf Piutang picks the method: transfer or cash deposit.
2. For a transfer, Staf Piutang picks the customer, amount, date and bank reference.
3. The system allocates the amount to the oldest open invoice first, unless an invoice is named.
4. The system updates each invoice's paid amount and status, and the customer's receivables.
5. If the receipt is above Rp 5 million, the receipt is marked for stamp duty.

**Alternative flows**
- **1a. Cash deposit:** Staf Piutang picks the route and date. The system lists that day's cash invoices on the route and the expected total. Staf Piutang enters the amount received; a difference is flagged for Manajer Keuangan.
- **3a. Overpayment:** the extra amount is stored as customer credit and offered on the next invoice.

**Postcondition:** receivables current; the next credit check uses the new balance.

### UC-03 · Handle a return

| | |
|---|---|
| **Actor** | Admin Order |
| **Stories** | US-24, US-25 |
| **Rules** | BR-23, BR-24 |
| **Precondition** | The invoice has a delivery date |
| **Trigger** | An outlet reports damaged or expired goods |

**Main flow**
1. Admin Order opens the invoice and starts a return.
2. The system checks that today is within 3 days of the delivery date.
3. Admin Order enters products, quantities in pieces, and the reason.
4. After the warehouse inspects the goods, Admin Order records "accepted" with a note.
5. Admin Order records the customer's choice: replacement or credit note.
6. Replacement adds a zero-price line to the customer's next order. A credit note reduces the invoice balance and its VAT, with a nota retur number.

**Alternative flows**
- **2a. Window closed:** the system refuses the return and shows the last valid date.
- **4a. Inspection rejects the claim:** the return closes as "rejected" with the note; nothing is settled.

## 2. Status models

### Sales order

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> WaitingToCombine: below minimum order
    WaitingToCombine --> Combined: merged with next order
    Combined --> [*]
    Submitted --> WaitingDiscountApproval: discount above 5%
    WaitingDiscountApproval --> ReturnedToSalesman: rejected
    ReturnedToSalesman --> Submitted: edited and resubmitted
    WaitingDiscountApproval --> CreditCheck: approved
    Submitted --> CreditCheck: no approval needed
    CreditCheck --> Held: over limit or overdue
    Held --> Rejected: Supervisor rejects
    Held --> ReadyToConfirm: Supervisor releases
    CreditCheck --> ReadyToConfirm: passed
    ReadyToConfirm --> Confirmed: stock checked, invoice created
    ReadyToConfirm --> Cancelled: customer cancels
    Rejected --> [*]
    Confirmed --> [*]
    Cancelled --> [*]
```

### Invoice

```mermaid
stateDiagram-v2
    [*] --> Open: order confirmed
    Open --> PartlyPaid: payment below balance
    PartlyPaid --> Paid: balance reaches 0
    Open --> Paid: full payment or credit note
    Open --> Cancelled: cancelled before delivery
    Paid --> [*]
    Cancelled --> [*]
```

An invoice is **overdue** when today is after its due date and it is not paid. Overdue is calculated, not stored, so it can never be out of date.

### Return

```mermaid
stateDiagram-v2
    [*] --> WaitingInspection: requested within 3 days
    WaitingInspection --> Accepted: inspection passes
    WaitingInspection --> Rejected: inspection fails
    Accepted --> Settled: replacement or credit note
    Rejected --> [*]
    Settled --> [*]
```

## 3. Interaction: submitting an order

```mermaid
sequenceDiagram
    actor S as Salesman
    participant UI as Order screen (HTMX)
    participant O as OrderService
    participant P as PricingService
    participant C as CreditService
    participant DB as PostgreSQL
    S->>UI: Submit order
    UI->>O: submit(order)
    O->>P: price lines(customer, products)
    P->>DB: read price list or contract price
    P-->>O: prices, highest discount
    O->>O: check minimum order (BR-16)
    alt discount above 5%
        O->>DB: save order, status WaitingDiscountApproval
        O->>DB: create discount approval for level
        O-->>UI: "Waiting for approval"
    else no approval needed
        O->>C: check(customer, order total)
        C->>DB: sum open invoices and confirmed orders
        C->>DB: find invoices overdue more than 7 days
        alt over limit or overdue
            C-->>O: hold(reason, exposure)
            O->>DB: save order Held and credit hold
            O-->>UI: "Held: credit"
        else passed
            O->>DB: save order ReadyToConfirm
            O-->>UI: "Sent to Admin Order"
        end
    end
    Note over O,DB: Each branch saves in one transaction (NFR-09)
```

## 4. Architecture

![Architecture](architecture.png)

| Layer | Choice | Reason |
|---|---|---|
| Interface | Server-rendered Jinja2 pages with HTMX | Works on low-end phone browsers; no separate front-end build; partial page updates for order lines |
| Application | FastAPI, one Python package per module | Same stack for all 8 phases; module boundaries match the module map |
| Data | PostgreSQL 16, SQLAlchemy 2, Alembic | Transactions for order, invoice and payment writes; migrations per phase |
| Reporting | Power BI Desktop on read-only views | The dashboard cannot change data; views hide internal columns |
| Hosting | Docker Compose on an office server; Caddy for HTTPS inside the office | No paid cloud (constraint); one command to start or restore |
| Remote access | Cloudflare Tunnel with Cloudflare Access login, free plan | Salesmen reach the server from 4G without opening router ports or paying for a static IP (D8) |

Salesmen reach the server from outside the office through Cloudflare Tunnel. A small `cloudflared` container opens an outbound connection to Cloudflare, so no router port is opened and no static IP is needed. Cloudflare Access adds a login before the app for remote users. Office PCs use the LAN address and do not pass through Cloudflare.

## 5. Data model

### Conceptual, all phases

![Conceptual data model](erd-conceptual.png)

Two links tie the phases together: **Batch** connects products to stock, delivery and recall (F3–F4), and **Journal entry** receives postings from every module (F6).

### Physical, Phase 1

![Phase 1 physical data model](erd-f1-physical.png)

To keep the diagram readable, foreign keys to `users` that only record who did something (`approved_by`, `decided_by`, `recorded_by`) are listed in the tables but not drawn as lines.

### Data dictionary, Phase 1

All amounts are `numeric(14,2)` in rupiah. Every table also has `created_at` and `updated_at`.

**Access**

| Table | Purpose | Key columns |
|---|---|---|
| `roles` | Role per user (10 roles in F1) | `code` (salesman, admin_order, spv_sales, ...) |
| `users` | System accounts | `email`; `role_id` → roles; `is_active` (deactivate, never delete); `failed_logins` (lock after 5) |
| `audit_log` | Who changed what, before and after | `user_id` → users; `entity` (table name); `action` (create, update, approve, release, ...) |
| `settings` | Rates and thresholds kept out of code | `key` (vat_rate, dpp_factor, cutoff_time, ...); `updated_by` → users |

**Product**

| Table | Purpose | Key columns |
|---|---|---|
| `product_categories` | Five categories with nutrition limits | `pcs_basis` (per_100ml, per_100g, per_serving); `sugar_max_g` (null = no added sugar); `fat_max_g` (noodles only) |
| `products` | SKU master with compliance data | `sku_code`; `category_id` → product_categories; `sugar_g` (from nutrition label); `artificial_additive` (sweetener, colour or hydrogenated oil); `halal_cert_no` (BPJPH); `vat_status` (normal, exempt); `status` (draft, approved, rejected, inactive); `approved_by` → users |
| `price_lists` | Retail and wholesale price per SKU | `product_id` → products; `price_type` (retail, wholesale); `price` (per carton, before VAT) |
| `contract_prices` | HoReCa contract price per customer and SKU | `customer_id` → customers; `product_id` → products |

**Customer**

| Table | Purpose | Key columns |
|---|---|---|
| `routes` | Six delivery routes | `code` |
| `customers` | Outlets with type, terms and tax identity | `code`; `type` (shop, wholesaler, minimarket, horeca); `route_id` → routes; `salesman_id` → users; `npwp` (one of npwp or nik needed to invoice); `payment_terms_days` (0 = cash on delivery); `intro_limit_until` (50% limit until this date); `status` (active, inactive) |
| `credit_limit_changes` | Requested and approved limit changes | `customer_id` → customers; `requested_by` → users; `approved_by` → users; `status` (pending, approved, rejected) |

**Order**

| Table | Purpose | Key columns |
|---|---|---|
| `sales_orders` | Order header and its status | `order_no` (SO-YYMMDD-NNNN); `customer_id` → customers; `salesman_id` → users; `entered_by` → users; `channel` (visit, phone, whatsapp); `status` (see state diagram); `combined_into_id` → sales_orders (when merged for minimum order); `stock_checked` (interim until F3); `ship_date` (from cut-off); `total_amount` (incl. VAT) |
| `sales_order_lines` | Products on an order | `order_id` → sales_orders; `product_id` → products; `price_source` (retail, wholesale, contract); `line_amount` (before VAT) |
| `discount_approvals` | Discount requests above 5% | `order_id` → sales_orders; `level` (supervisor, manager); `status` (pending, approved, rejected); `decided_by` → users |
| `credit_holds` | Orders held by the credit check | `order_id` → sales_orders; `hold_type` (limit, overdue); `exposure` (receivables + this order); `credit_limit` (at time of check); `status` (held, released, rejected); `decided_by` → users; `reason` (min. 10 characters) |

**Invoice**

| Table | Purpose | Key columns |
|---|---|---|
| `invoices` | Invoice header with tax amounts | `invoice_no` (INV-YYMMDD-NNNN); `order_id` → sales_orders (one invoice per order); `customer_id` → customers; `delivered_on` (set from signed slip); `due_date` (delivered_on + terms); `dpp` (11/12 of taxable amount); `exempt_amount` (PP 49/2022 lines); `status` (open, partly paid, paid, cancelled); `tax_invoice_no` (from Coretax) |
| `invoice_lines` | Invoice lines with VAT per line | `invoice_id` → invoices; `product_id` → products; `vat_status` (normal, exempt) |

**Payment**

| Table | Purpose | Key columns |
|---|---|---|
| `payments` | Money received | `payment_no`; `customer_id` → customers; `method` (cash, transfer); `cash_deposit_id` → cash_deposits (cash only); `bank_reference` (transfer only); `stamp_duty_required` (receipt above Rp 5 million); `recorded_by` → users |
| `payment_allocations` | How a payment is spread over invoices | `payment_id` → payments; `invoice_id` → invoices |
| `customer_credits` | Overpayments and credit notes waiting to be used | `customer_id` → customers; `source_type` (overpayment, credit_note) |
| `cash_deposits` | Driver cash per route per day | `route_id` → routes; `expected_amount` (sum of cash invoices); `difference` (flagged if not 0); `received_by` → users |

**Return**

| Table | Purpose | Key columns |
|---|---|---|
| `returns` | Return request, inspection and settlement | `return_no`; `invoice_id` → invoices; `requested_on` (within 3 days of delivered_on); `reason` (damaged, expired); `status` (see state diagram); `settlement` (replacement, credit_note); `nota_retur_no` (for the VAT adjustment) |
| `return_lines` | Products returned, in pieces | `return_id` → returns; `product_id` → products; `qty_pcs` (not above delivered pieces) |
| `credit_notes` | Credit given for an accepted return | `credit_note_no`; `return_id` → returns; `invoice_id` → invoices |

## 6. Interface outline

The pages call these endpoints with HTMX. FastAPI publishes the full schema at `/docs`; the draft is in [`source/openapi-f1.yaml`](source/openapi-f1.yaml).

| Method | Path | Story | Role |
|---|---|---|---|
| POST | `/orders` | US-10, US-11 | Salesman, Admin Order |
| POST | `/orders/{id}/combine` | US-12 | Admin Order |
| POST | `/discount-approvals/{id}/decision` | US-13 | Supervisor Sales, Manajer Penjualan |
| POST | `/credit-holds/{id}/decision` | US-15 | Supervisor Sales |
| POST | `/orders/{id}/confirm` | US-16, US-17 | Admin Order |
| PUT | `/invoices/{id}/tax-invoice-number` | US-18 | Staf Akuntansi |
| POST | `/payments` | US-20 | Staf Piutang |
| POST | `/cash-deposits` | US-20 | Staf Piutang |
| PUT | `/invoices/{id}/delivered` | US-21 | Staf Piutang |
| POST | `/returns` | US-24 | Admin Order |
| POST | `/returns/{id}/settlement` | US-25 | Admin Order |
| POST | `/products/{id}/approval` | US-05 | Manajer Operasional |

## 7. Design decisions

| # | Decision | Reason | Alternative not chosen |
|---|---|---|---|
| D1 | Store order status and credit hold as separate records | A hold has its own reason, exposure and decision maker, and an order can be held more than once after edits | One status field with a free-text note |
| D2 | Calculate "overdue" from the due date instead of storing it | A stored flag goes stale overnight | Nightly job that sets an overdue flag |
| D3 | Copy price, discount and VAT onto invoice lines | Invoices must not change when price lists or tax rates change later | Look up current prices when printing |
| D4 | Keep tax rates, thresholds and nutrition limits in `settings` and `product_categories` | Rules change (risk R5) without a code release | Constants in code |
| D5 | Credit check counts confirmed but uninvoiced orders | Two orders confirmed on the same day must not both pass against the same limit | Count invoices only |
| D6 | Payments link to invoices through an allocation table | One transfer can pay several invoices, and one invoice can be paid in parts | One invoice per payment |
| D7 | Power BI reads views, not tables | Table changes in later phases do not break the dashboard | Direct table access |
| D8 | Remote access through Cloudflare Tunnel, Access only for users outside the office | Free; no open ports; HTTPS handled by Cloudflare. The free plan covers 50 Access users, and only remote roles (about 20 people) need it, so the 58-person company stays within the limit after F7 | Static IP with port forwarding (monthly ISP cost, server exposed); VPN app on each phone (extra step that pushes salesmen back to WhatsApp, risk R1) |
