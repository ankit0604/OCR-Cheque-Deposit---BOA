# Sprint Backlog & MVP Scope
## OCR Cheque Deposit Feature — Bank of America Mobile Banking
### Agile Delivery Plan | Version 1.0

---

## MVP Definition

The **Minimum Viable Product (MVP)** for the OCR Cheque Deposit feature includes all **Must Have** requirements from the MoSCoW analysis. This delivers the core deposit capability to customers with the minimum set of features required to function correctly and safely.

**MVP Goal:** Allow a verified Bank of America customer to deposit a cheque using their mobile phone camera — with OCR extraction, account validation, and deposit confirmation — by end of Sprint 2.

---

## Release Plan Overview

| Release | Sprints | Scope |
|---|---|---|
| **Phase 1 — MVP** | Sprint 1–2 | All Must Have items |
| **Phase 1.1 — Enhanced** | Sprint 3 | Should Have items |
| **Phase 2 — Delighters** | Sprint 4+ | Could Have items |

---

## Sprint 1 — Core OCR & Capture (2 Weeks)

**Sprint Goal:** Build and validate the image capture and OCR extraction pipeline

| Story ID | User Story | Story Points | Priority |
|---|---|---|---|
| US-01 | Capture front and back cheque image via camera | 3 | Must Have |
| US-02 | OCR extraction of cheque number, amount, account number | 5 | Must Have |
| US-03 | Display extracted details for customer review | 3 | Must Have |
| — | OCR engine integration and API setup | 5 | Technical |
| — | Image quality baseline testing | 2 | Technical |

**Sprint 1 Total Points: 18**

**Sprint 1 Definition of Done:**
- [ ] Customer can capture front and back cheque image via mobile app
- [ ] OCR successfully extracts cheque details from a clear image
- [ ] Extracted details displayed to customer for review
- [ ] OCR integration tested in UAT environment
- [ ] Image capture works on iOS 14+ and Android 10+

---

## Sprint 2 — Validation, Processing & Confirmation (2 Weeks)

**Sprint Goal:** Complete end-to-end deposit flow — from customer confirmation to fund posting and notification

| Story ID | User Story | Story Points | Priority |
|---|---|---|---|
| US-03 | Account status and deposit limit validation | 3 | Must Have |
| — | Deposit processing and reference number generation | 5 | Must Have |
| US-04 (partial) | In-app deposit success/failure status | 2 | Must Have |
| — | Audit trail and transaction logging | 3 | Must Have |
| — | End-to-end integration testing | 3 | Technical |

**Sprint 2 Total Points: 16**

**Sprint 2 Definition of Done:**
- [ ] Account validation working — inactive accounts rejected
- [ ] Deposit limit enforcement working — excess amounts rejected
- [ ] Successful deposits posted to account same day
- [ ] Customer sees clear success or failure status in app
- [ ] All deposit attempts logged in audit trail
- [ ] End-to-end test completed in staging environment

---

## Sprint 3 — Error Handling & Notifications (2 Weeks)

**Sprint Goal:** Add reliability and trust — error handling, manual review, and full notification suite

| Story ID | User Story | Story Points | Priority |
|---|---|---|---|
| US-02 (EF-01) | OCR failure error message and retry option | 3 | Should Have |
| US-05 | Manual review escalation for low-confidence OCR | 5 | Should Have |
| US-04 | SMS + in-app confirmation notification | 2 | Should Have |
| — | Operations portal — Manual Review Queue | 5 | Should Have |
| — | Fallout requirements — alternate flow handling | 3 | Should Have |

**Sprint 3 Total Points: 18**

**Sprint 3 Definition of Done:**
- [ ] OCR failure triggers error message with retry option
- [ ] Low-confidence cases automatically routed to manual review
- [ ] Operations team can approve or reject flagged deposits
- [ ] Customers receive SMS and in-app confirmation on success
- [ ] Customers notified of manual review outcome

---

## Sprint 4 — Enhancements (Phase 2 Planning)

**Sprint Goal:** UX improvements and customer-facing enhancements based on Phase 1 feedback

| Story ID | User Story | Story Points | Priority |
|---|---|---|---|
| US-01 (C-01) | Auto image quality check (blur detection) | 3 | Could Have |
| US-06 | Cheque deposit history view | 3 | Could Have |
| — | Push notification updates on processing status | 2 | Could Have |
| — | Performance optimisation (OCR speed < 3 sec) | 3 | Enhancement |

**Sprint 4 Total Points: 11**

---

## Full Backlog Summary

| Story ID | Title | Sprint | Points | Priority |
|---|---|---|---|---|
| US-01 | Capture cheque image | Sprint 1 | 3 | Must Have |
| US-02 | OCR extraction + review | Sprint 1–2 | 5+2 | Must Have |
| US-03 | Account validation | Sprint 2 | 3 | Must Have |
| — | Deposit processing | Sprint 2 | 5 | Must Have |
| — | Audit trail | Sprint 2 | 3 | Must Have |
| US-04 | Confirmation notification | Sprint 2–3 | 2+2 | Should Have |
| US-05 | Manual review escalation | Sprint 3 | 5 | Should Have |
| — | Operations portal queue | Sprint 3 | 5 | Should Have |
| US-06 | Cheque deposit history | Sprint 4 | 3 | Could Have |
| C-01 | Blur detection | Sprint 4 | 3 | Could Have |
| **Total** | | | **41 points** | |

---

## Out of Scope (Won't Have — All Phases)

| Item | Reason |
|---|---|
| AI fraud prediction dashboard | Separate product team — not in BA/PM scope |
| Multi-language OCR | Phase 3+ consideration |
| Voice-based cheque deposit | Niche use case, insufficient demand |
| External / third-party bank cheques | Requires inter-bank integration |
| Web browser cheque deposit | Mobile-first Phase 1 strategy |

---

*Sprint Backlog prepared as part of BA Portfolio — OCR Cheque Deposit Case Study*  
*Prepared by: Ankit Prakash Srivastava*
