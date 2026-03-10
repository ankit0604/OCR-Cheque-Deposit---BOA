# MoSCoW Prioritization Analysis
## OCR Cheque Deposit Feature — Bank of America Mobile Banking

---

## What is MoSCoW?

MoSCoW is a requirement prioritization technique used by Business Analysts to classify requirements into four categories based on business value and delivery urgency:

| Category | Meaning |
|---|---|
| **M — Must Have** | Non-negotiable. Feature cannot go live without these. |
| **S — Should Have** | Important but not critical. App works without them but experience suffers. |
| **C — Could Have** | Nice to have. Small impact if excluded from initial release. |
| **W — Won't Have (this release)** | Out of scope for Phase 1. Planned for future. |

---

## Scenario Context

A Bank of America mobile banking customer wants to deposit a cheque by photographing it with their smartphone. The OCR system reads the cheque details and processes the deposit digitally — eliminating the need for a branch visit.

**Key Rule:** If removing a requirement breaks the feature entirely → **Must Have**  
**Key Rule:** If removing it hurts experience but app still works → **Should / Could**  
**Key Rule:** If removing it changes nothing for this release → **Won't Have**

---

## 🔴 M — Must Have
> *Without these, the feature cannot function at all*

| # | Requirement | Reason |
|---|---|---|
| M-01 | Customer must be an existing, logged-in BOA account holder | Cannot process deposit for unknown/unverified user |
| M-02 | Customer must be able to capture front and back image of the cheque | Core input mechanism — no image = no OCR |
| M-03 | OCR must extract cheque number, amount, and account number from image | Core feature function — without this, nothing works |
| M-04 | System must validate customer's account status and deposit limit | Cannot process without confirming the account is valid |
| M-05 | System must display extracted details for customer confirmation before submission | Prevents incorrect deposits — regulatory and UX requirement |
| M-06 | System must show deposit success or failure status clearly | Customer must know outcome — basic transactional requirement |

**Verdict:** If ANY of these are missing → the feature is useless and cannot be released.

---

## 🟡 S — Should Have
> *Very important — poor experience without them, but feature technically works*

| # | Requirement | Reason |
|---|---|---|
| S-01 | Clear error message with retry option if OCR fails to read cheque | Without this, customer is stuck with no guidance |
| S-02 | Manual review escalation when OCR confidence score is low | Prevents incorrect deposits reaching operations team silently |
| S-03 | SMS and in-app confirmation upon successful deposit | Customer needs reassurance — builds trust in the feature |
| S-04 | Fallout handling for poor handwriting / unclear cheque fields | Common real-world scenario — must be handled gracefully |

**Example fallout scenario:** Customer writes an amount in unclear handwriting. OCR reads $150 instead of $750. Without S-02, this goes through unchecked. With S-02, it gets flagged for manual review.

---

## 🔵 C — Could Have
> *Nice to have — good for experience, not required for first release*

| # | Requirement | Reason |
|---|---|---|
| C-01 | Auto image quality check — detect blur, shadow, poor lighting before submission | Improves first-attempt OCR success rate |
| C-02 | Cheque deposit history view within the app | Useful for customer reference but not core to deposit function |
| C-03 | Push notification updates on deposit processing status | Enhances experience but not blocking |
| C-04 | Real-time deposit amount preview as customer fills in amount field | UX enhancement only |

---

## ⚪ W — Won't Have (Phase 1)
> *Out of scope — not a priority for this release*

| # | Requirement | Reason |
|---|---|---|
| W-01 | AI-based fraud prediction dashboard | Separate system owned by a different team — not BA/PM scope |
| W-02 | Multi-language OCR support | Requires additional vendor capability — planned for Phase 2 |
| W-03 | Voice-based cheque deposit | Niche use case — insufficient business case for Phase 1 |
| W-04 | Third-party / external bank cheque deposits | Requires inter-bank integration — Phase 2 |
| W-05 | Web browser-based cheque deposit | Mobile-first strategy for Phase 1 |

**Note on W-01:** Security patches, fraud AI, and similar infrastructure items are managed by a separate engineering and security team. The BA and PM are not responsible for these — they sit permanently in Won't Have for this feature scope.

---

## Priority Summary

```
Total Requirements Identified: 15

Must Have  : 6  (40%) — Core feature viability
Should Have: 4  (27%) — Experience and reliability  
Could Have : 4  (27%) — Enhancement and delight
Won't Have : 5  (33%) — Future phases / out of scope
```

---

## Key Takeaway for Stakeholders

Phase 1 release requires all **6 Must Have** items to be complete.  
The **4 Should Have** items are strongly recommended for the same release to ensure customer trust and operational reliability.  
**Could Have** items can be considered for a Phase 1.1 or Phase 2 release.

---

*MoSCoW Analysis prepared as part of BA Portfolio — OCR Cheque Deposit Case Study*  
*Prepared by: Ankit Prakash Srivastava*
