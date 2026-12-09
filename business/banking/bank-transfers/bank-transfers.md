# Systems

## Domestic Transfers

- **Standard/batch** (follow bank working hours and cutoff times)
  - SEPA Credit Transfer (SCT) 🇪🇺
  - Sepa Direct Debit (SDD) 🇪🇺
  - ACH (Automated Clearing House) 🇺🇸
  - Clearing houses

- **Instant**
  - Sepa Instant 🇪🇺
  - Pix 🇧🇷
  - Faster Payments 🇬🇧
  - UPI 🇮🇳
  - PayNow 🇸🇬

- **Alternative/P2P** (built on top of existing bank rails, but it's wrapped in a consumer-friendly interface)
  - Zelle 🇺🇸
  - Venmo 🇺🇸

## International Transfers

- **Standard**
  - Swift 🌎

- **Instant**
  - Visa Direct (OCT)
  - Mastercard Send
  - Project Nexus (BIS) - links different local transfers from different countries

- **Alternative**
  - Wise (holds local bank accounts in dozen of countries, so it settles transfers domestically on both ends, avoiding the international transfer leg entirely)
  - Revolut
  - Paypal

## Actors

- **Debtor** (Payer, Sender)
- **Creditor** (Payee, Recipient)

- **Payment Service Provider (PSP)**: the institution that holds an account (e.g., the bank)
  - Can be a 1. credit institution (bank), 2. payment institution or 3. e-money institution

- **Clearing and Settlement Mechanism (CSM)**
  - The hub through which PSPs exchange money
  - Smaller PSP often reach to CSM through a partner bank (e.g., Arkea?)
  - When Debtor and Creditor are in same PSP, the CSM part is skipped and money is moved in the PSPs own books (`book transfer`)
  - Examples
    - `STEP2` 🇪🇺
    - `STET` 🇫🇷

- **Settlement system**
  - Where PSPs pay each other in central-bank money
  - Examples
    - `T2` (TARGET2) 🇪🇺 (run by ECB)
