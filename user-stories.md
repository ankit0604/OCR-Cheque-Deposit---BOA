# User Stories — OCR Cheque Deposit Feature
## Bank of America Mobile Banking | Agile Format (INVEST)

---

## What Makes a Good User Story?

User stories follow the **INVEST** principle:
- **I** — Independent (can be developed separately)
- **N** — Negotiable (open to discussion)
- **V** — Valuable (delivers value to user or business)
- **E** — Estimable (team can estimate effort)
- **S** — Small (fits within a sprint)
- **T** — Testable (has clear acceptance criteria)

Format: *"As a [user type], I want [goal] so that [benefit]"*  
Acceptance Criteria: Written in **Gherkin format** (Given / When / Then)

---

## Epic: OCR Cheque Deposit via Mobile Banking App

---

### US-01 — Capture Cheque Image

**User Story:**  
As a **registered Bank of America customer**,  
I want to **capture the front and back image of my cheque using my phone camera**,  
So that **I can deposit the cheque without visiting a branch**.

**Priority:** Must Have  
**Story Points:** 3

**Acceptance Criteria:**

```gherkin
Scenario 1: Successful image capture
  Given I am logged into the BOA mobile app
  And I navigate to "Deposit Cheque"
  When I tap "Capture Front of Cheque"
  Then the camera opens
  And I can capture a clear image of the front of the cheque
  And the system prompts me to capture the back of the cheque

Scenario 2: Both sides captured successfully
  Given I have captured the front image of the cheque
  When I capture the back image
  Then both images are displayed for my review
  And I see a "Submit for Processing" button

Scenario 3: Poor image quality warning (Could Have)
  Given I have captured a blurry or poorly lit cheque image
  When I proceed to the next step
  Then the system warns me that the image quality may cause processing issues
  And I am given the option to retake the photo
```

---

### US-02 — OCR Data Extraction and Review

**User Story:**  
As a **registered Bank of America customer**,  
I want to **see the cheque details automatically extracted and displayed before I confirm**,  
So that **I can verify the information is correct before my deposit is submitted**.

**Priority:** Must Have  
**Story Points:** 5

**Acceptance Criteria:**

```gherkin
Scenario 1: Successful OCR extraction
  Given I have submitted both cheque images
  When the OCR engine processes the images
  Then the system displays the extracted cheque number, account number, and deposit amount
  And I can review the details before confirming

Scenario 2: Customer confirms extracted details
  Given the OCR has extracted the cheque details
  And I verify the information is correct
  When I tap "Confirm and Submit"
  Then the deposit is submitted for processing
  And I see a "Processing" status indicator

Scenario 3: OCR extraction fails
  Given I have submitted both cheque images
  When the OCR engine cannot read the cheque details
  Then I see an error message: "We couldn't read your cheque. Please retake the photo in good lighting."
  And I am given a "Retry" option
  And the option to "Enter Details Manually" is offered (Should Have)
```

---

### US-03 — Account Validation

**User Story:**  
As the **Bank of America banking system**,  
I want to **validate the customer's account status and deposit limit before processing**,  
So that **only eligible customers with valid accounts can complete a deposit**.

**Priority:** Must Have  
**Story Points:** 3

**Acceptance Criteria:**

```gherkin
Scenario 1: Valid account with sufficient limit
  Given the customer has submitted a cheque deposit request
  When the system validates the account
  Then it confirms the account is active
  And the deposit amount is within the customer's daily limit
  And the deposit proceeds to processing

Scenario 2: Account is inactive or restricted
  Given the customer submits a deposit request
  When the system validates the account
  And the account is inactive, frozen, or restricted
  Then the deposit is rejected
  And the customer sees: "This deposit cannot be processed. Please contact customer support."

Scenario 3: Deposit amount exceeds daily limit
  Given the customer submits a cheque for $5,000
  And the customer's daily mobile deposit limit is $2,500
  When the system validates the deposit amount
  Then the deposit is rejected with the message: "This amount exceeds your daily mobile deposit limit of $2,500."
```

---

### US-04 — Deposit Confirmation Notification

**User Story:**  
As a **registered Bank of America customer**,  
I want to **receive a confirmation notification when my cheque deposit is successful**,  
So that **I have proof and peace of mind that my deposit was received**.

**Priority:** Should Have  
**Story Points:** 2

**Acceptance Criteria:**

```gherkin
Scenario 1: Successful deposit confirmation
  Given my cheque deposit has been processed successfully
  When the system confirms the transaction
  Then I receive an in-app notification showing the deposit amount and reference number
  And I receive an SMS to my registered mobile number with the same details
  And the transaction appears in my account activity

Scenario 2: Deposit pending manual review
  Given my cheque deposit has been flagged for manual review
  When the operations team receives the case
  Then I receive an in-app message: "Your cheque deposit is under review. You will be notified within 1 business day."
```

---

### US-05 — Manual Review Escalation (Fallout Requirement)

**User Story:**  
As a **Bank Operations Team member**,  
I want to **receive escalated cases where OCR confidence is below the acceptable threshold**,  
So that **I can manually verify and approve or reject ambiguous deposits**.

**Priority:** Should Have  
**Story Points:** 5

**Acceptance Criteria:**

```gherkin
Scenario 1: Low OCR confidence triggers manual review
  Given a customer submits a cheque deposit
  And the OCR confidence score is below 85%
  When the system processes the submission
  Then the case is automatically flagged and sent to the Manual Review queue
  And the customer is notified that their deposit is under review
  And the operations team receives the cheque images and extracted data for review

Scenario 2: Operations team approves manual review case
  Given an operations team member reviews a flagged deposit
  When they verify the cheque details are correct
  And they approve the deposit
  Then the deposit is processed
  And the customer receives a success notification

Scenario 3: Operations team rejects manual review case
  Given an operations team member reviews a flagged deposit
  When they identify an issue with the cheque
  And they reject the deposit
  Then the customer receives a notification with the rejection reason
  And the transaction is recorded with status "Rejected - Manual Review"
```

---

### US-06 — Cheque Deposit History (Could Have)

**User Story:**  
As a **registered Bank of America customer**,  
I want to **view a history of my mobile cheque deposits**,  
So that **I can track past deposits and their processing status**.

**Priority:** Could Have  
**Story Points:** 3

**Acceptance Criteria:**

```gherkin
Scenario 1: View deposit history
  Given I am logged into the BOA mobile app
  When I navigate to "Cheque Deposit History"
  Then I see a list of my past mobile cheque deposits
  And each entry shows: date, amount, cheque number, and status (Processed / Pending / Rejected)

Scenario 2: No deposit history
  Given I have never made a mobile cheque deposit
  When I navigate to "Cheque Deposit History"
  Then I see the message: "No cheque deposits found."
```

---

## Story Map Summary

| Story | Title | Priority | Points |
|---|---|---|---|
| US-01 | Capture Cheque Image | Must Have | 3 |
| US-02 | OCR Data Extraction and Review | Must Have | 5 |
| US-03 | Account Validation | Must Have | 3 |
| US-04 | Deposit Confirmation Notification | Should Have | 2 |
| US-05 | Manual Review Escalation | Should Have | 5 |
| US-06 | Cheque Deposit History | Could Have | 3 |
| **Total** | | | **21 points** |

---

*User Stories prepared as part of BA Portfolio — OCR Cheque Deposit Case Study*  
*Prepared by: Ankit Prakash Srivastava*
