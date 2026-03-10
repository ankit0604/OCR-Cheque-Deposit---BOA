# UAT Test Scenarios
## OCR Cheque Deposit Feature — Bank of America Mobile Banking
### User Acceptance Testing | Version 1.0

---

## UAT Overview

| Item | Detail |
|---|---|
| **Feature** | OCR Cheque Deposit via Mobile Banking App |
| **Testing Type** | User Acceptance Testing (UAT) |
| **Environment** | UAT / Staging Environment |
| **Prepared by** | Ankit Prakash Srivastava |
| **Test Approach** | Scenario-based testing covering positive, negative, boundary, and exception flows |

---

## Test Roles

| Role | Responsibility in UAT |
|---|---|
| Bank Customer (End User) | Execute positive and negative deposit scenarios |
| Bank Operations Team | Validate manual review queue and approval/rejection flows |
| QA / BA | Oversee test execution, log defects, validate acceptance criteria |
| Product Owner | Sign off on completed UAT |

---

## UAT Test Scenarios

### Module 1: Image Capture

| Test ID | Scenario | Steps | Expected Result | Pass / Fail |
|---|---|---|---|---|
| UAT-01 | Successful front + back image capture | 1. Login to app 2. Select "Deposit Cheque" 3. Capture front image 4. Capture back image | Both images captured and displayed for review | |
| UAT-02 | Retake front image | 1. Capture front image 2. Tap "Retake" | Camera reopens, previous image discarded | |
| UAT-03 | Capture with poor lighting | 1. Attempt capture in low-light conditions | System warns about image quality, offers retake option | |
| UAT-04 | Capture blurry image | 1. Capture an intentionally blurry image | Warning displayed, option to continue or retake | |

---

### Module 2: OCR Extraction

| Test ID | Scenario | Steps | Expected Result | Pass / Fail |
|---|---|---|---|---|
| UAT-05 | Successful OCR extraction — clear cheque | 1. Submit clear cheque images | Correct cheque number, account number, and amount displayed | |
| UAT-06 | OCR extracts wrong amount | 1. Submit cheque 2. Note incorrect amount on review screen | Customer can edit the amount, case flagged for manual review | |
| UAT-07 | OCR fails — illegible handwriting | 1. Submit cheque with very poor handwriting | Error message displayed with retry and manual entry options | |
| UAT-08 | OCR confidence below threshold | 1. Submit partially obscured cheque | Case automatically routed to manual review queue | |
| UAT-09 | OCR extracts correct amount — verify display format | 1. Submit cheque for $1,250.75 | Amount displayed as "$1,250.75" — correct formatting | |

---

### Module 3: Account Validation

| Test ID | Scenario | Steps | Expected Result | Pass / Fail |
|---|---|---|---|---|
| UAT-10 | Valid account — deposit within limit | 1. Submit deposit within daily limit | Deposit processed successfully | |
| UAT-11 | Deposit exceeds daily limit | 1. Submit cheque for amount above daily limit | Error message: "Amount exceeds your daily mobile deposit limit of $[X]" | |
| UAT-12 | Account is inactive / frozen | 1. Attempt deposit from restricted account | Error message: "Deposit cannot be processed. Please contact customer support." | |
| UAT-13 | Exactly at daily limit (boundary test) | 1. Submit cheque for exact daily limit amount | Deposit accepted — boundary value included | |
| UAT-14 | One dollar above daily limit (boundary test) | 1. Submit cheque for daily limit + $1 | Deposit rejected with limit exceeded message | |

---

### Module 4: Deposit Processing and Confirmation

| Test ID | Scenario | Steps | Expected Result | Pass / Fail |
|---|---|---|---|---|
| UAT-15 | Successful deposit — confirmation received | 1. Complete full deposit flow | In-app + SMS confirmation received with reference number | |
| UAT-16 | Deposit reference number generated | 1. Complete deposit 2. Check confirmation message | Unique reference number present in confirmation | |
| UAT-17 | Transaction visible in account history | 1. Complete deposit 2. Navigate to account history | Deposit entry visible with correct amount and status | |
| UAT-18 | Duplicate deposit prevention | 1. Submit same cheque twice | Second submission rejected — duplicate cheque detected | |

---

### Module 5: Manual Review Flow

| Test ID | Scenario | Steps | Expected Result | Pass / Fail |
|---|---|---|---|---|
| UAT-19 | Flagged deposit appears in Operations queue | 1. Trigger low-confidence OCR case | Case appears in Manual Review Queue with cheque images and extracted data | |
| UAT-20 | Operations approves manual review case | 1. Open flagged case 2. Verify details 3. Approve | Deposit processed, customer notified of success | |
| UAT-21 | Operations rejects manual review case | 1. Open flagged case 2. Reject with reason | Deposit declined, customer notified with rejection reason | |
| UAT-22 | Customer notification on manual review outcome | 1. Trigger manual review 2. Approve or reject | Customer receives appropriate notification in both cases | |

---

### Module 6: Security and Compliance

| Test ID | Scenario | Steps | Expected Result | Pass / Fail |
|---|---|---|---|---|
| UAT-23 | Session timeout during deposit | 1. Begin deposit 2. Leave app idle until timeout | Session expires, deposit not processed, user must re-login | |
| UAT-24 | Audit trail recorded for all deposit attempts | 1. Complete multiple deposit attempts (success + failure) | All attempts recorded in audit log with timestamp, user ID, and status | |
| UAT-25 | Cheque image not accessible post submission | 1. Submit deposit 2. Attempt to retrieve image from app storage | Cheque image not accessible to customer after submission | |
| UAT-26 | Unauthorised user cannot access deposit feature | 1. Attempt to access deposit without login | Redirected to login screen — access denied | |

---

### Module 7: Negative Testing

| Test ID | Scenario | Steps | Expected Result | Pass / Fail |
|---|---|---|---|---|
| UAT-27 | Submit without capturing back of cheque | 1. Capture front only 2. Attempt to submit | System prompts: "Please capture the back of the cheque" | |
| UAT-28 | Submit with no images | 1. Navigate to deposit 2. Tap submit without capturing | Error: "Please capture both sides of the cheque" | |
| UAT-29 | Network loss during OCR processing | 1. Submit cheque images 2. Disconnect network | User sees error: "Network issue. Please try again." — no partial transaction created | |
| UAT-30 | Enter zero or negative amount manually | 1. Manually enter $0 or -$50 | System rejects: "Please enter a valid deposit amount" | |

---

## UAT Sign-Off Criteria

The feature will be considered UAT-ready for production when:

- [ ] All **Must Have** test scenarios pass (UAT-01 to UAT-18)
- [ ] All **Should Have** test scenarios pass (UAT-19 to UAT-26)
- [ ] All **Negative test** scenarios pass (UAT-27 to UAT-30)
- [ ] Zero **Critical** or **High** severity defects open
- [ ] Product Owner has reviewed and signed off
- [ ] Operations Team has validated manual review flow
- [ ] Compliance Team has confirmed audit trail requirements are met

---

## Defect Severity Classification

| Severity | Definition | Example |
|---|---|---|
| Critical | Feature completely broken — cannot proceed | OCR never extracts data |
| High | Major function fails — workaround difficult | Deposit confirmation not sent |
| Medium | Function works but with issues | Wrong amount format displayed |
| Low | Minor cosmetic or UX issue | Button alignment off |

---

*UAT Test Scenarios prepared as part of BA Portfolio — OCR Cheque Deposit Case Study*  
*Prepared by: Ankit Prakash Srivastava*
