# Functional Testing and User Acceptance Testing (UAT)

## 1. Testing Objective

The objective is to validate whether the proposed Procure-to-Pay solution meets ABC Manufacturing Ltd.'s documented business and functional requirements.

Testing will cover purchase requisition submission, approval routing, purchase order creation, goods receiving and supplier invoice matching.

## 2. Testing Scope

- Purchase requisition submission
- Approval workflow
- Purchase order creation
- Goods receipt recording
- Supplier invoice matching
- Exception handling

## 3. UAT Test Cases

| Test Case ID | Scenario | Test Steps | Expected Result | Related Requirement |
|---|---|---|---|---|
| TC01 | Submit purchase requisition | Employee enters required purchase details and submits the request. | Requisition is successfully submitted. | FR01 |
| TC02 | Approval routing | Submit a requisition requiring manager approval. | Request is routed to the designated approver. | FR02 |
| TC03 | Purchase order creation | Buyer processes an approved requisition. | Authorized buyer can create a purchase order. | FR03 |
| TC04 | Partial goods receipt | Record receipt of 80 units against a PO for 100 units. | Actual received quantity is accurately recorded. | FR04 |
| TC05 | Invoice mismatch | Compare an invoice for 100 units against a receipt of 80 units. | Matching discrepancy is identified for investigation. | FR05 |

## 4. Sample Detailed Test Case

### TC05 – Invoice Quantity Mismatch

**Objective:** Validate that an invoice discrepancy can be identified during three-way matching.

**Preconditions:**
- A purchase order exists for 100 units.
- A goods receipt has been recorded for 80 units.
- A supplier invoice has been entered for 100 units.

**Test Steps:**
1. Open the supplier invoice for processing.
2. Review the associated purchase order.
3. Review the goods receipt quantity.
4. Perform invoice matching according to the configured rules.
5. Review any resulting exception or validation message.

**Expected Result:**

The quantity discrepancy is identified and handled according to the configured matching tolerances and business exception procedures.

**Actual Result:** To be recorded during execution.

**Status:** Not Executed.

## 5. Defect Management

When a test fails, the tester should document the issue with sufficient detail for investigation.

| Field | Description |
|---|---|
| Defect ID | Unique issue reference |
| Test Case ID | Related failed test |
| Description | Explanation of the issue |
| Expected Result | Intended application behaviour |
| Actual Result | Observed application behaviour |
| Severity | Business impact of the issue |
| Status | Open, In Progress, Fixed, Retest or Closed |
| Assigned To | Responsible team member |

- Severity: How seriously the defect affects the system or business.
- Priority: How urgently the defect should be fixed.

## 6. Defect Resolution Process

1. Tester identifies and documents the defect.
2. Defect is reviewed and assigned to the responsible team.
3. Functional or technical team investigates the root cause.
4. Required correction is implemented.
5. Tester performs retesting.
6. Regression testing is performed where applicable.
7. Defect is closed after successful validation.

## 7. UAT Sign-Off Criteria

- All critical business scenarios have been tested.
- Critical and high-priority defects are resolved or formally accepted through the agreed process.
- Business users confirm that the solution meets agreed requirements.
- Outstanding issues are documented and assigned.
- Authorized business stakeholders provide UAT sign-off.

## 8. Requirements Traceability
An RTM links business requirements to functional requirements and test cases. It helps ensure that all agreed requirements are covered by testing.

| Business Requirement | Functional Requirement | Test Case |
|---|---|---|
| BR01 | FR01 | TC01 |
| BR02 | FR02 | TC02 |
| BR03 | FR03 | TC03 |
| BR04 | FR04 | TC04 |
| BR05 | FR05 | TC05 |

## 9. Testing Limitations

These test cases represent proposed scenarios for a simulated Oracle Fusion functional implementation. They have not been executed in a live Oracle Fusion environment. Actual results and UAT sign-off would be documented during a real implementation.
