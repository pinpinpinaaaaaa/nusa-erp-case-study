# 05 · Test Plan: Phase 1

| | |
|---|---|
| **Version** | 0.1, draft for review |
| **Date** | 21 December 2026 |
| **Covers** | US-01 to US-26 in the [FSD](02-FSD.md) |
| **Status** | Planned. Phase 1 is not built yet, so no test has been run. |

## 1. Approach

| Level | What it covers | Tool | Who |
|---|---|---|---|
| Unit | Rule calculations: price, discount level, credit exposure, VAT, ship date, payment allocation, return window | pytest | Developer, every commit |
| Integration | One request through service and database, including transactions and role checks | pytest with a PostgreSQL test container | Developer, every sprint |
| User acceptance (UAT) | Each story's acceptance criteria, run by the role that owns it, on a phone for salesman stories | Manual, using the scripts below | Business users, sprint 3 |

The Gherkin scenarios in the FSD are the expected results. Unit and integration tests use the same values, so a rule is checked the same way by code and by users.

## 2. Entry and exit criteria

| | Criteria |
|---|---|
| **UAT starts when** | All Must stories are done; master data (850 customers, 120 SKUs) is imported into the test environment; each tester has an account with the right role |
| **F1 goes live when** | Every Must test case passes; no open Critical or High defect; at least 2 salesmen enter 10 real orders each on their phones in under 2 minutes per order (NFR-01); Manajer Keuangan signs off the credit check and Staf Akuntansi signs off VAT |

## 3. Test data

| Item | Values |
|---|---|
| Customers | One of each type: Warung Bu Sari (shop, cash), UD Sumber Rezeki (wholesaler, 14 days, Rp 9 million), Minimarket Amanah (minimarket, 30 days, Rp 12.5 million), Hotel Cempaka (HoReCa, 30 days, Rp 12.5 million, contract prices) |
| Customer states | A new wholesaler in its first 3 months (50% limit); a minimarket with an invoice 9 days overdue; a customer without NPWP or NIK |
| Products | One VAT-normal drink within the sugar limit; one drink at 6.2 g sugar per 100 ml (fails); plain UHT milk (VAT-exempt); chocolate UHT milk (VAT-normal); one SKU without a halal number |
| Dates | A Tuesday at 14:30 and 15:10; a Saturday at 16:00; an invoice delivered on 4 March |

All test data is fictional.

## 4. Test cases

Each test case has the same number as its story. Priority follows the story.

| TC | Story | What is tested | Key expected results | Level | Result |
|---|---|---|---|---|---|
| TC-01 | US-01 | Login and lockout | 5 failed logins lock the account for 15 minutes; inactive user gets the same message as a wrong password | Integration, UAT | Not run |
| TC-02 | US-02 | User and role management | One role per user; users deactivated, not deleted; Staf IT cannot change own role | Integration | Not run |
| TC-03 | US-03 | Audit log | Approval, release, limit change and tax invoice number each create a log entry with old and new value; entries cannot be edited | Integration | Not run |
| TC-04 | US-04 | Register SKU | All compliance fields saved; SKU starts as draft | UAT | Not run |
| TC-05 | US-05 | SKU compliance check | 5.5 g/100 ml passes; 6.2 g/100 ml fails; missing halal number fails; Approve disabled on any fail | Unit, UAT | Not run |
| TC-06 | US-06 | Prices | Wholesale = retail − 5% by default; contract price used only between start and end date | Unit | Not run |
| TC-07 | US-07 | Customer register | Type required; customer without NPWP or NIK can be saved but not invoiced | Integration | Not run |
| TC-08 | US-08 | Default terms and limit | New wholesaler: 14 days, Rp 4.5 million, back to Rp 9 million after 3 months; shop: cash, no limit; limit above standard needs Manajer Keuangan | Unit, UAT | Not run |
| TC-09 | US-09 | Data import | Error report per row; a file with one bad row saves nothing; imported SKUs are drafts | Integration | Not run |
| TC-10 | US-10 | Order on phone | Works at 360 px; salesman sees own customers only; price filled from list; 10 lines in under 2 minutes | UAT on phone | Not run |
| TC-11 | US-11 | Order by Admin Order | Channel phone or WhatsApp recorded; same checks as TC-10 | UAT | Not run |
| TC-12 | US-12 | Minimum order | 12 cartons for a wholesaler waits; adding 10 cartons offers a combined 22-carton order that is checked again | Unit, UAT | Not run |
| TC-13 | US-13 | Discount approval | 4% no approval; 7% to Supervisor; 12% to Manajer; HoReCa contract line locked | Unit, UAT | Not run |
| TC-14 | US-14 | Credit check | Rp 8M + Rp 3M passes against Rp 12.5M; Rp 11M + Rp 2M held with exposure shown; 9 days overdue held; cash customer skips check; confirmed uninvoiced orders count (D5) | Unit, Integration | Not run |
| TC-15 | US-15 | Release held order | Only Supervisor Sales can decide; reason under 10 characters refused; reject closes the order | Integration, UAT | Not run |
| TC-16 | US-16 | Confirm and ship date | Tue 14:30 ships Wed; Tue 15:10 ships Thu; Sat 16:00 ships Tue; confirm refused without "Stock checked" | Unit, UAT | Not run |
| TC-17 | US-17 | VAT on invoice | Rp 1,200,000 gives DPP Rp 1,100,000 and VAT Rp 132,000; plain UHT milk VAT Rp 0 with exemption note; due date = delivery + terms | Unit, UAT | Not run |
| TC-18 | US-18 | Tax invoice number | List shows invoices without number; only Staf Akuntansi can change a saved number; change logged | Integration | Not run |
| TC-19 | US-19 | Print per route | Invoices and delivery notes grouped by route and ship date | UAT | Not run |
| TC-20 | US-20 | Payment allocation and cash deposit | Rp 4M pays INV-001 (Rp 3M) and leaves Rp 1M on INV-002; Rp 2M on a Rp 1.5M invoice leaves Rp 500,000 credit; cash deposit difference flagged | Unit, UAT | Not run |
| TC-21 | US-21 | Mark delivered | Delivery date set; due date recalculated | Integration | Not run |
| TC-22 | US-22 | Aging report | Buckets current, 1–7, 8–30, 31–60, over 60 days; totals equal open receivables | Integration, UAT | Not run |
| TC-23 | US-23 | Stamp duty flag | Receipt of Rp 5,000,001 flagged; Rp 5,000,000 not flagged | Unit | Not run |
| TC-24 | US-24 | Return window | Delivered 4 March: request on 7 March accepted; on 8 March refused with the last valid date; pieces above delivered refused | Unit, UAT | Not run |
| TC-25 | US-25 | Return settlement | Rejected inspection cannot be settled; replacement adds a zero-price line to the next order; credit note reduces balance and VAT and stores the nota retur number | Integration, UAT | Not run |
| TC-26 | US-26 | Dashboard | Power BI login cannot write; totals match system reports for the same month | UAT | Not run |

## 5. Non-functional checks

| NFR | Check |
|---|---|
| NFR-01 | Time 10-line orders on two salesmen's own phones |
| NFR-02 | Load a 500-row list over a 4G hotspot; under 2 seconds |
| NFR-04 | Call every endpoint with each role; only the roles in the permission matrix get through |
| NFR-06 | Restore last night's backup to a spare database and open 5 random invoices |
| NFR-07 | Change the VAT rate in settings on the test server; the next invoice uses the new rate, existing invoices do not change (D3) |
| NFR-09 | Stop the database in the middle of saving an order with 10 lines; no partial order remains |

## 6. Defects

| Severity | Meaning | Example | Blocks go-live? |
|---|---|---|---|
| Critical | Wrong money or tax, or data lost | VAT calculated on the full price instead of DPP | Yes |
| High | A rule is not enforced | Order over the credit limit is not held | Yes |
| Medium | Works, with a workaround | Aging report sorts wrongly | No, fix in next sprint |
| Low | Cosmetic | Label typo | No |

Defects are logged with the test case ID, steps, expected and actual result, and a screenshot.
