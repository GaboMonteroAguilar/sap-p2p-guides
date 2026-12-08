# SAP P2P Guides — MIGO, MIRO, F110

Hands-on guides for the procure-to-pay flow in SAP R3, written from real shared-service-center experience in Mexico, the United States and Canada.

## The flow

Purchase order → **MIGO** (goods receipt) → **MIRO** (invoice verification) → **F110** (automatic payments)

## Guides

- [MIGO — Goods Receipt](guides/migo-goods-receipt.md): receive goods against a purchase order, movement type 101.
- [MIRO — Invoice Verification](guides/miro-invoice-verification.md): verify vendor invoices against the PO and the goods receipt (three-way match).
- [F110 — Automatic Payment Program](guides/f110-automatic-payments.md): run payment proposals and pay open vendor items.
- [SPRO / OBYC / Z01 configuration (ES)](guides/spro-obyc-z01-config-es.md): P2P overview, account determination and a custom movement type, in Spanish.
- [QAS test checklist for Z01/Z02 (ES)](guides/qas-checklist-z01-es.md): test cases before moving the transport to production.
- [Landed cost / landeo (ES)](guides/landed-cost-es.md): planned and unplanned delivery costs in PO and MIRO.

## Who this is for

Accounts payable analysts and SAP users working in P2P: goods receipt, invoice verification, payments, month-end close and bank reconciliation.

## Note

Menu paths and field names follow standard SAP R3. Your company's configuration (tolerance limits, payment methods, approval workflows) may differ — always follow your local process.
