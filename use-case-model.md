# Use Case Model
## OCR Cheque Deposit Feature — Bank of America Mobile Banking

---

## Use Case Properties Reference

Every use case is documented using the following standard properties:

| Property | Purpose |
|---|---|
| **Scope** | Which system this use case belongs to |
| **Stakeholders** | All parties who have an interest in the outcome |
| **Primary Actor** | The person or system that initiates the use case |
| **Brief Description** | The goal this use case delivers |
| **Level** | User Goal / Sub-function / Summary |
| **Preconditions** | What must be true BEFORE the use case can start |
| **Trigger** | The event that starts the use case |
| **Postconditions** | What must be true AFTER the use case ends (success + minimal guarantee) |
| **Main Flow** | The happy path — step-by-step normal execution |
| **Alternate Flows** | Variations that still achieve the goal |
| **Exception Flows** | Errors, failures, fallout scenarios |

---

## UC-01 — Deposit Cheque via Mobile OCR

### Overview

| Property | Detail |
|---|---|
| **Use Case ID** | UC-01 |
| **Use Case Name** | Deposit Cheque via Mobile OCR |
| **Scope** | Bank of America Mobile Banking Application |
| **Level** | User Goal |
| **Version** | 1.0 |

---

### Stakeholders

| Stakeholder | Interest |
|---|---|
| Bank Customer | Wants a fast, accurate, and convenient way to deposit cheques without branch visits |
| Bank Operations Team | Wants to reduce manual processing workload and error rates |
| Compliance / Risk Team | Wants to ensure regulatory compliance and prevent fraudulent deposits |
| IT / Technology Team | Wants a reliable, scalable OCR integration with the core banking system |
| Customer Support Team | Wants to minimize escalations and deposit-related complaints |

---

### Primary Actor

**Bank Customer** — the registered account holder who initiates the cheque deposit through the mobile app.

---

### Brief Description

This use case allows a registered Bank of America customer to deposit a cheque by capturing its image using the mobile banking app. The OCR system automatically reads the cheque details, the customer confirms, and the deposit is processed digitally.

---

### Preconditions

> All of the following must be true before this use case can begin:

1. The customer has an active, verified Bank of America account
2. The customer is successfully logged into the BOA mobile banking app
3. The customer's account KYC verification is complete
4. The customer has a valid cheque drawn on a US bank account
5. The customer's mobile device has a functioning camera

---

### Trigger

> The event that starts this use case:

**The customer selects "Deposit Cheque" from the mobile banking app menu.**

---

### Postconditions

**Success Postcondition (Goal Achieved):**
- The cheque amount is successfully deposited into the customer's account
- A transaction reference number is generated
- The customer receives an SMS and in-app confirmation
- The transaction is recorded in the audit log

**Minimal Guarantee (Even if the goal is NOT achieved):**
- The deposit attempt is recorded in the system with timestamp and status
- The customer is informed of the outcome (success or failure)
- The system remains in a consistent and stable state
- No duplicate transactions are created

---

### Main Flow (Happy Path)

> Normal execution — everything works as expected

```
Step 1.  Customer selects "Deposit Cheque" from the mobile app menu
Step 2.  System displays instructions for cheque image capture
Step 3.  Customer captures the FRONT image of the cheque
Step 4.  Customer captures the BACK image of the cheque
Step 5.  System sends both images to the OCR engine for processing
Step 6.  OCR engine extracts: cheque number, account number, deposit amount
Step 7.  System displays extracted details to the customer for review
Step 8.  Customer confirms the details are correct and taps "Submit"
Step 9.  System validates customer's account status and deposit limit
Step 10. System processes the deposit and generates a reference number
Step 11. System sends confirmation via SMS and in-app notification
Step 12. Transaction is recorded in account history and audit log
Step 13. Use case ends successfully
```

---

### Alternate Flows

**AF-01: Customer corrects extracted OCR details**

```
At Step 8 — Customer notices the OCR extracted the wrong amount
  AF-01.1  Customer edits the deposit amount manually
  AF-01.2  System flags the transaction for manual review
  AF-01.3  Customer submits the corrected details
  AF-01.4  Flow continues from Step 9
```

**AF-02: Customer retakes the cheque photo**

```
At Step 4 — Customer is not satisfied with the image quality
  AF-02.1  Customer taps "Retake Photo"
  AF-02.2  Camera reopens
  AF-02.3  Customer captures a new image
  AF-02.4  Flow continues from Step 5
```

---

### Exception Flows (Fallout Requirements)

**EF-01: OCR fails to read cheque details**

```
At Step 6 — OCR engine cannot extract data (confidence below threshold)
  EF-01.1  System displays: "We couldn't read your cheque. Please retake in good lighting."
  EF-01.2  Customer is given options: Retry | Enter Details Manually
  EF-01.3a If Retry → return to Step 3
  EF-01.3b If Enter Manually → customer enters details, case flagged for manual review
  EF-01.4  Use case continues with manual review path (see UC-02)
```

**EF-02: Account validation fails — account inactive**

```
At Step 9 — Account is inactive, frozen, or restricted
  EF-02.1  System rejects the deposit
  EF-02.2  System displays: "Deposit cannot be processed. Please contact customer support."
  EF-02.3  Use case ends — no transaction recorded
```

**EF-03: Deposit amount exceeds daily limit**

```
At Step 9 — Deposit amount exceeds customer's mobile deposit limit
  EF-03.1  System rejects the deposit
  EF-03.2  System displays: "Amount exceeds your daily mobile deposit limit of $[X]."
  EF-03.3  Customer is shown their remaining limit for the day
  EF-03.4  Use case ends — no transaction recorded
```

**EF-04: Poor image quality — blur or shadow detected**

```
At Step 5 — System detects low image quality
  EF-04.1  System warns: "Image quality is low. This may affect processing accuracy."
  EF-04.2  Customer chooses: Continue Anyway | Retake Photo
  EF-04.3a If Continue → system proceeds with low-confidence OCR, flags for manual review
  EF-04.3b If Retake → return to Step 3
```

---

## UC-02 — Manual Review of Flagged Cheque Deposit

### Overview

| Property | Detail |
|---|---|
| **Use Case ID** | UC-02 |
| **Use Case Name** | Manual Review of Flagged Cheque Deposit |
| **Scope** | Bank of America Operations Portal |
| **Level** | Sub-function (extends UC-01) |

---

### Primary Actor
**Bank Operations Team Member**

### Preconditions
1. A cheque deposit has been flagged due to low OCR confidence or customer-edited amount
2. The Operations team member is logged into the Operations Portal

### Trigger
A flagged deposit appears in the **Manual Review Queue**

### Main Flow

```
Step 1.  Operations team member opens the Manual Review Queue
Step 2.  Selects a flagged deposit case
Step 3.  Reviews the cheque images and extracted / customer-entered data
Step 4.  Verifies cheque details against the images
Step 5a. If approved → deposit is processed, customer notified of success
Step 5b. If rejected → deposit is declined, customer notified with reason
Step 6.  Case is closed and recorded in the audit log
```

---

## Use Case Diagram (Text Representation)

```
+----------------------------------------------------------+
|          Bank of America Mobile Banking System           |
+----------------------------------------------------------+
|                                                          |
|   [Bank Customer] ──────► (Capture Cheque Image)        |
|                                                          |
|   [Bank Customer] ──────► (OCR Data Extraction)         |
|                               │                          |
|                               ▼                          |
|                        (Account Validation)              |
|                               │                          |
|                               ▼                          |
|                        (Process Deposit)                 |
|                               │                          |
|                    ┌──────────┴──────────┐               |
|                    ▼                     ▼               |
|            (Send Confirmation)   (Flag for Manual Review)|
|                                          │               |
|                                          ▼               |
|                              [Bank Operations Team]      |
|                                   (Manual Review)        |
|                                                          |
+----------------------------------------------------------+

Actors:
  [Bank Customer]         — Primary Actor (initiates deposit)
  [Bank Operations Team]  — Secondary Actor (handles exceptions)
  [OCR Engine]            — System Actor (processes images)
  [Core Banking System]   — System Actor (validates account, processes transaction)
```

---

*Use Case Model prepared as part of BA Portfolio — OCR Cheque Deposit Case Study*  
*Prepared by: Ankit Prakash Srivastava*
