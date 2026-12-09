# SEPA (Single Euro Payments Area)

- <https://en.wikipedia.org/wiki/Single_Euro_Payments_Area>

- SEPA gave every account in Europe
  - One account format (the `IBAN`)
  - One message language (`ISO 20022`)
  - One `rulebook` per scheme written by the European Payments Council (EPC)

- A transfer to another country within EU now works exactly like a domestic one
- SEPA covers the `EU` and `EEA` countries plus a few neighbors such as Switzerland, the UK and Monaco (36 European countries)

## SEPA Payment Identifiers

- **IBAN (International Bank Account Number)**
  - Example DE44 1001 0010 1234 5678 95
    - DE: country code
    - 44: check digits
    - 1001 0010: bank identifier
    - 1234 5678 95: account number

- **BIC (Bank Identification Code)**
  - Also known as the SWITCH code
  - Required for transfers outside of the SEPA zone
  - Example DEUTDEFF500
    - DEUT: bank Code
    - DE: country code (germany)
    - FF: location code (frankfurt)
    - 500: branch code

## Three layers

> A payment is an `instruction` plus a `settlement`, governed by a `scheme` (three layers)

- `Scheme`: The rulebook: message formats, deadlines, who is liable for what
- `Clearing`: Exchanging, checking and netting payment instructions between PSPs
- `Settlement`: The final, irrevocable transfer of money between PSPs

## SEPA schemes

- `SCT (SEPA Credit Transfer)`
  - Push
  - At most 1 business day
  - Common Usage: Paying suppliers and salaries

- `SCT Inst (Instant Credit Transfer)`
  - Push
  - Under 10 seconds, 24/7
  - Urgent payments

- `SDD Core (Direct Debit)`
  - Pull
  - Settles on the due date
  - Subscriptions, utilities

- `SDD B2B (Direct Debit, business to business)`
  - Pull
  - Settles on the due date
  - Supplier invoices between businesses

## STEP2

- Pan-European Automated Clearing House (PEACH)

## STET CORE

- Automated Clearing House (ACH)

## T2

- Realtime Gross Settlement System (RTGS)
