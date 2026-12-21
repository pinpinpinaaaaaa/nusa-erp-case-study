# 03 · Business Process: Order to Cash

Order to cash is the first process Nusa ERP changes, because Phase 1 delivers the Sales module. Other processes (procure to pay, receive to ship, record to report, hire to pay) are modelled at the start of the phase that changes them.

The diagrams use BPMN 2.0. Editable sources are in [`source/`](source/) and open in [bpmn.io](https://demo.bpmn.io) or Camunda Modeler. Problem IDs (P1–P10) and rule IDs (BR-xx) refer to the [BRD](01-BRD.md).

## 1. As-is

![Order to cash, as-is](order-to-cash-as-is.png)

1. An outlet orders by phone or WhatsApp, or a salesman writes the order in a notebook during a visit and sends a photo to the office.
2. Admin Order retypes every order into Excel. **(P1)**
3. Admin Order checks credit against a receivables file that Staf Piutang updates once a week. **(P2)** If the customer looks over the limit, Admin Order asks Supervisor Sales on WhatsApp, and the answer is not recorded.
4. Admin Order prints the invoice and delivery note.
5. Warehouse picks per route from a stock file with no batch numbers or expiry dates. **(P5)**
6. The driver delivers and gets a signature on a paper slip. **(P7)**
7. Cash customers pay the driver, who deposits the cash at the office in the afternoon. Staff match the cash to invoices by hand.
8. Credit customers pay by bank transfer. Staf Piutang updates the receivables file once a week, so the credit check in step 3 always uses old data. **(P2)**

## 2. To-be at the end of Phase 1

![Order to cash, to-be at end of Phase 1](order-to-cash-to-be-f1.png)

Green tasks run in Nusa ERP. Amber tasks are interim manual steps that later phases replace.

1. The salesman enters the order on a phone during the visit, or Admin Order enters phone and WhatsApp orders. Each order is typed once.
2. Nusa ERP applies the customer's price list and checks the minimum order. **(BR-13, BR-16)**
3. A discount above 5% goes to Supervisor Sales; above 10% to Manajer Penjualan. **(BR-14)**
4. Nusa ERP checks the credit limit against live receivables and looks for invoices more than 7 days overdue. **(BR-10)**
5. A held order waits for Supervisor Sales, who releases it with a reason or rejects it. **(BR-11)**
6. Admin Order checks the daily stock file by hand. *Interim until F3.*
7. Nusa ERP confirms the order, sets the ship date from the 15.00 cut-off, and issues the invoice with VAT. **(BR-15, BR-18)**
8. Warehouse picks and packs from the printed order list. *Interim until F3.*
9. The driver delivers, gets the signed slip, and collects cash from cash customers. *Interim until F4.*
10. Staf Piutang records the payment (cash deposit or bank transfer) and the delivery against the invoice. **(BR-21, BR-22)**
11. Receivables and the sales dashboard update immediately, so the next credit check uses current data.

## 3. Gap analysis

| Step | As-is | To-be (end of F1) | Solves |
|---|---|---|---|
| Order capture | Notebook, phone, WhatsApp; retyped into Excel | Entered once in Nusa ERP by the salesman or Admin Order | P1 |
| Pricing | Salesman quotes from memory | Price list per customer type; contract price for HoReCa | P1, P4 (partly) |
| Discount approval | Verbal or on WhatsApp, not recorded | Approval by threshold, stored with approver and time | P2 |
| Credit check | Weekly receivables file | Live receivables and overdue check on every order | P2 |
| Held orders | Supervisor answers on WhatsApp | Release with mandatory reason, or reject | P2 |
| Minimum order | Not enforced | Orders below minimum wait for the next order from the same outlet | – |
| Invoice and VAT | Printed from Excel | Generated with tax base, VAT and tax invoice number | – |
| Stock check | Stock file | Same stock file, by hand | Not yet; F3 |
| Picking | Stock file, no batch or expiry | Printed order list | Not yet; F3 (P5) |
| Proof of delivery | Paper slip | Paper slip, recorded on the invoice by Staf Piutang | Partly; F4 (P7) |
| Payments and receivables | Updated weekly | Recorded on the day; receivables always current | P2 |
| Reporting | Compiled by hand | Power BI dashboard from live data | – |

## 4. What changes for each role

| Role | Stops doing | Starts doing |
|---|---|---|
| Salesman | Writing orders in a notebook and sending photos | Entering orders on a phone; requesting discount approval in the system |
| Admin Order | Retyping orders; checking credit in Excel | Entering phone and WhatsApp orders; checking stock by hand until F3 |
| Supervisor Sales | Approving on WhatsApp | Approving discounts and held orders in the system |
| Staf Piutang | Updating the receivables file weekly | Recording each payment and delivery on the day |
| Warehouse, drivers | No change in F1 | New tasks arrive in F3 and F4 |
