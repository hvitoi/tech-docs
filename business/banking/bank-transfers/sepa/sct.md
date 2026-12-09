# SEPA Credit Transfer (SCT)

- Types
  - SEPA Credit Transfer
  - SEPA Credit Transfer Instant Payment

- It's a `push payment`, the debtor sends the instruction

## Flow

1. **Sender** -> **Sender Bank**:
2. **Sender Bank** -> **SEPA Infrastructure**
    - `pain.001` (payment initiation)
    - Clearing: `EBA` for standard, `EBA RT1` for instant
    - ECB Settlement system: `T2` for standard, `TIPS` for instant
3. **SEPA Infrastructure** -> **Recipient Bank**
    - `pacs.008` (payment forwarded)
    - Then credits funds to the recipient's account
    - `camt.054` (funds credited)
