# Process Flow Documentation
## AS-IS vs TO-BE — OCR Cheque Deposit
### Bank of America Mobile Banking

---

## AS-IS Process — Current State (Manual Cheque Deposit)

### Overview
Currently, Bank of America customers must physically visit a branch or ATM to deposit cheques. This process is manual, time-consuming, and operationally expensive.

### Pain Points Identified

| # | Pain Point | Impact |
|---|---|---|
| P-01 | Customer must visit branch during business hours only | Poor customer experience, limits accessibility |
| P-02 | Manual data entry by teller — prone to human error | Inaccurate deposit records |
| P-03 | Cheque processing takes 1–2 business days | Delayed fund availability |
| P-04 | High operational cost — teller time, physical storage | Increases bank's cost per transaction |
| P-05 | No real-time status updates for the customer | Poor transparency |
| P-06 | Physical cheque must be stored and managed | Storage, compliance, and retrieval overhead |

---

### AS-IS Process Flow

```
CUSTOMER                    BRANCH / ATM              BACK OFFICE
    │                           │                          │
    ▼                           │                          │
[1. Customer travels            │                          │
   to branch/ATM]               │                          │
    │                           │                          │
    ▼                           │                          │
[2. Customer fills out          │                          │
   deposit slip manually]       │                          │
    │                           │                          │
    ▼                           │                          │
[3. Customer hands cheque  ─────►                          │
   + slip to teller]            │                          │
                            [4. Teller manually            │
                               enters cheque details]      │
                                │                          │
                            [5. Teller validates           │
                               account details]            │
                                │                          │
                            [6. Teller stamps and     ─────►
                               forwards cheque to          │
                               back office]           [7. Back office
                                │                       processes and
                                │                       clears cheque]
                                │                          │
                                │                     [8. Funds posted
                                │                       to account
                                │                       (1-2 days)]
                                │                          │
    ◄───────────────────────────┼──────────────────────────┘
[9. Customer receives
   paper receipt only]

Total Time: 1–2 Business Days
Customer Touchpoints: 3 (travel, queue, teller)
Manual Steps: 5
Error Risk: High (manual data entry)
```

---

## TO-BE Process — Future State (OCR Mobile Deposit)

### Overview
After implementing the OCR mobile deposit feature, customers can deposit cheques from anywhere, at any time, using their smartphone camera. The OCR engine automates data extraction, eliminating manual entry and dramatically reducing processing time.

### Improvements Over AS-IS

| # | Improvement | Benefit |
|---|---|---|
| I-01 | No branch visit required | 24/7 availability from any location |
| I-02 | OCR replaces manual data entry | Reduces errors, speeds up processing |
| I-03 | Same-day processing (vs 1–2 days) | Faster fund availability |
| I-04 | Digital audit trail automatically generated | Compliance and traceability |
| I-05 | Real-time notifications sent to customer | Full transparency |
| I-06 | Physical cheque not stored at bank | Reduced storage overhead |

---

### TO-BE Process Flow

```
CUSTOMER (Mobile App)         OCR ENGINE          CORE BANKING SYSTEM
    │                              │                       │
    ▼                              │                       │
[1. Customer logs into             │                       │
   BOA Mobile App]                 │                       │
    │                              │                       │
    ▼                              │                       │
[2. Selects                        │                       │
   "Deposit Cheque"]               │                       │
    │                              │                       │
    ▼                              │                       │
[3. Captures FRONT image           │                       │
   of cheque]                      │                       │
    │                              │                       │
    ▼                              │                       │
[4. Captures BACK image            │                       │
   of cheque]                      │                       │
    │                              │                       │
    ▼                              │                       │
[5. Submits images] ───────────────►                       │
                              [6. OCR extracts:            │
                                cheque number,             │
                                account number,            │
                                deposit amount]            │
                                   │                       │
    ◄──────────────────────────────┘                       │
[7. Reviews extracted              │                       │
   details on screen]              │                       │
    │                              │                       │
    ▼                              │                       │
[8. Confirms and taps ─────────────────────────────────────►
   "Submit"]                                          [9. Validates account
                                                        status + limits]
                                                           │
                                                      [10. Processes deposit
                                                        generates reference
                                                        number]
                                                           │
    ◄──────────────────────────────────────────────────────┘
[11. Receives SMS +
   in-app confirmation
   with reference number]
    │
    ▼
[12. Deposit visible in
   account history]

Total Time: Same day (minutes to hours)
Customer Touchpoints: 1 (mobile app only)
Manual Steps: 1 (image capture only)
Error Risk: Low (OCR + human review for exceptions)
```

---

## Exception Path — OCR Failure

```
CUSTOMER                    OCR ENGINE          OPERATIONS TEAM
    │                           │                     │
    ▼                           │                     │
[Submits cheque images] ────────►                     │
                           [OCR confidence            │
                            below threshold]          │
                                │                     │
    ◄───────────────────────────┘                     │
[Sees error /                                         │
 manual entry prompt]                                 │
    │                                                 │
    ▼                                                 │
[Enters details ──────────────────────────────────────►
 manually / retries]                            [Manual Review
                                                 Queue triggered]
                                                      │
                                                [Reviews cheque
                                                 images + data]
                                                      │
                                            ┌─────────┴──────────┐
                                            ▼                    ▼
                                       [Approves]           [Rejects]
                                            │                    │
    ◄───────────────────────────────────────┴────────────────────┘
[Customer notified
 of outcome]
```

---

## Gap Analysis Summary

| # | Gap Identified | AS-IS State | TO-BE State |
|---|---|---|---|
| G-01 | Deposit channel | Branch / ATM only | Mobile app, 24/7 |
| G-02 | Data entry | Manual by teller | Automated via OCR |
| G-03 | Processing time | 1–2 business days | Same day |
| G-04 | Customer notification | Paper receipt only | Real-time SMS + in-app |
| G-05 | Error handling | No structured fallback | Manual review queue |
| G-06 | Audit trail | Manual records | Automated digital log |
| G-07 | Accessibility | Limited to branch hours | 24/7 from anywhere |

---

*Process Flow Documentation prepared as part of BA Portfolio — OCR Cheque Deposit Case Study*  
*Prepared by: Ankit Prakash Srivastava*
