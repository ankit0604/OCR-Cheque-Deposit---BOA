# Business Requirements Document (BRD)
## OCR Cheque Deposit Feature — Mobile Banking Application
### Bank of America | Version 1.0

---

## 1. Executive Summary

Bank of America seeks to enhance its mobile banking application by introducing an OCR-based cheque deposit feature. This feature will allow existing customers to deposit cheques by capturing a photograph through their smartphone camera. The OCR engine will automatically extract cheque details — account number, cheque number, and deposit amount — and process the deposit digitally.

This document captures all business requirements for the initial release (Phase 1) of the feature.

---

## 2. Business Objectives

| # | Objective |
|---|---|
| BO-01 | Reduce branch dependency for cheque deposits by 60% within 12 months of launch |
| BO-02 | Decrease average cheque deposit processing time from 2 days to same-day |
| BO-03 | Improve customer satisfaction (CSAT) score for deposit-related transactions |
| BO-04 | Reduce manual data entry errors in cheque processing |
| BO-05 | Comply with all applicable banking data security and regulatory standards |

---

## 3. Scope

### 3.1 In-Scope

- Mobile cheque image capture (front and back of cheque)
- OCR-based extraction of cheque number, account number, and deposit amount
- Customer account validation and deposit limit verification
- Deposit confirmation notification (SMS and in-app)
- Transaction recording and audit trail
- Error handling and manual review escalation for failed OCR reads
- Support for Android and iOS platforms

### 3.2 Out-of-Scope (Phase 1)

- AI-based fraud prediction or anomaly detection
- Multi-language OCR support
- Voice-based cheque deposit
- Third-party cheque deposits (only account holder cheques in Phase 1)
- Web browser-based cheque deposit
- Integration with external bank cheques (same-bank cheques only in Phase 1)

---

## 4. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Customer must be able to capture front and back image of cheque using device camera | Must Have |
| FR-02 | System must extract cheque number, account number, and deposit amount via OCR | Must Have |
| FR-03 | System must validate customer account status before processing deposit | Must Have |
| FR-04 | System must verify deposit amount against customer's daily deposit limit | Must Have |
| FR-05 | System must display extracted cheque details for customer review before submission | Must Have |
| FR-06 | System must show clear success or failure status after deposit attempt | Must Have |
| FR-07 | System must display an error message with retry option if OCR extraction fails | Should Have |
| FR-08 | System must provide a manual review option when OCR confidence score is below threshold | Should Have |
| FR-09 | Customer must receive SMS and in-app confirmation upon successful deposit | Should Have |
| FR-10 | System must detect and warn customer if image quality is poor (blur, shadow) | Could Have |
| FR-11 | Customer must be able to view cheque deposit history within the app | Could Have |
| FR-12 | System must send push notification updates on deposit processing status | Could Have |

---

## 5. Non-Functional Requirements

| ID | Requirement | Category |
|---|---|---|
| NFR-01 | OCR extraction must complete within 5 seconds of image capture | Performance |
| NFR-02 | System must maintain 99.9% uptime during business hours | Availability |
| NFR-03 | All cheque images and data must be encrypted in transit and at rest (AES-256) | Security |
| NFR-04 | Cheque images must not be stored permanently — purged after 7 days per data retention policy | Compliance |
| NFR-05 | Application must be accessible on iOS 14+ and Android 10+ | Compatibility |
| NFR-06 | Feature must comply with bank's Know Your Customer (KYC) and AML policies | Regulatory |
| NFR-07 | System must maintain a complete audit trail for all deposit attempts | Audit |
| NFR-08 | OCR accuracy rate must meet or exceed 95% under normal lighting conditions | Quality |

---

## 6. Assumptions

- Customer is an existing, verified Bank of America account holder
- Customer has completed KYC onboarding and is logged into the mobile app
- The mobile device has a functioning rear camera with minimum 8MP resolution
- Cheques being deposited are drawn on valid US bank accounts
- Daily deposit limits are pre-configured per customer tier in the core banking system
- The OCR engine and its integration with the banking system is handled by the technology team

---

## 7. Constraints

- The solution must comply with the Bank Secrecy Act (BSA) and FinCEN reporting requirements
- Cheque images must not be stored beyond regulatory retention periods
- The feature must not introduce additional latency to the core mobile banking application
- Third-party OCR vendors must be pre-approved by the bank's Information Security team

---

## 8. Stakeholder List

| Stakeholder | Role | Interest |
|---|---|---|
| Bank Customer | Primary User | Fast, easy cheque deposit from mobile |
| Mobile Banking Product Manager | Business Owner | Feature delivery and adoption metrics |
| Bank Operations Team | Internal | Reduced manual processing workload |
| IT / Technology Team | Internal | Technical integration and OCR implementation |
| Compliance / Risk Team | Internal | Regulatory adherence, fraud prevention |
| Information Security Team | Internal | Data protection and encryption standards |
| Customer Support Team | Internal | Handling escalations from OCR failures |

---

## 9. Dependencies

| Dependency | Owner |
|---|---|
| OCR engine API integration | Technology Team |
| Core banking system account validation API | Core Banking Team |
| Push notification service | Mobile Platform Team |
| Deposit limit configuration per customer tier | Operations Team |

---

## 10. Document History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2025 | Ankit Prakash Srivastava | Initial Draft |

---

*BRD prepared as part of BA Portfolio — OCR Cheque Deposit Case Study*
