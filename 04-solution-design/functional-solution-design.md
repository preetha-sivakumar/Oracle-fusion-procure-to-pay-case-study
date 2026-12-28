# Functional Solution Design – Oracle Fusion Cloud P2P

## 1. Solution Overview

This document describes the proposed Oracle Fusion Cloud functional solution for ABC Manufacturing Ltd.'s Procure-to-Pay process.

The proposed solution uses Oracle Fusion Procurement and Financials to standardize purchasing activities, improve approval controls and support supplier invoice validation.

## 2. Requirement-to-Solution Mapping

| Requirement ID | Business Requirement | Oracle Functional Area | Proposed Solution |
|---|---|---|---|
| FR01 | Purchase requisition submission | Self Service Procurement | Enable employees to submit purchase requisitions. |
| FR02 | Automated approval routing | Procurement Approvals | Define approval rules based on organizational hierarchy and purchasing thresholds. |
| FR03 | Purchase order management | Purchasing | Enable authorized buyers to create and manage purchase orders. |
| FR04 | Goods receipt recording | Receiving | Record delivered quantities against purchase orders. |
| FR05 | Invoice matching | Payables | Support invoice matching against purchase orders and receipts. |
| FR06 | Procurement reporting | Procurement Reporting | Provide authorized users with purchasing and transaction visibility. |

## 3. Proposed Approval Workflow

### Business Scenario

ABC Manufacturing requires purchase requisitions to be reviewed according to defined spending authority.

### Proposed Approval Rules

| Purchase Amount | Required Approver |
|---|---|
| Up to $5,000 | Department Manager |
| Above $5,000 and up to $10,000 | Department Manager and Procurement Manager |
| Above $10,000 | Department Manager and Finance Director |

### Workflow Process

1. Employee submits a purchase requisition.
2. The approval process evaluates the requisition amount.
3. The request is routed to the designated approver or approvers.
4. Approvers review and approve or reject the request.
5. Approved requisitions proceed to purchasing.
6. Rejected requests are returned for review or correction according to the business process.

*These thresholds are illustrative business rules and would require stakeholder approval.*

## 4. Invoice Matching Design

The proposed solution uses three-way matching to strengthen invoice validation.

### Matching Components

- Purchase Order: Quantity and price agreed with the supplier.
- Goods Receipt: Actual quantity received by the warehouse.
- Supplier Invoice: Amount and quantity billed by the supplier.

### Example

| Document | Quantity |
|---|---:|
| Purchase Order | 100 |
| Goods Receipt | 80 |
| Supplier Invoice | 100 |

**Identified Issue:** The supplier invoiced 100 units, but only 80 units were recorded as received.

**Proposed Handling:**
1. Identify the quantity discrepancy.
2. Review receiving records.
3. Coordinate with procurement and the supplier.
4. Investigate whether the remaining goods are pending or incorrectly recorded.
5. Resolve the exception according to configured matching tolerances and approval procedures.

## 5. Key Functional Design Decisions

| Area | Proposed Design Decision |
|---|---|
| Requisition approvals | Approval routing based on spending authority |
| Purchase orders | Restricted to authorized procurement users |
| Supplier management | Maintain controlled supplier records |
| Receiving | Record actual quantities delivered |
| Invoice matching | Use three-way matching |
| Invoice exceptions | Review discrepancies before payment eligibility |
| Security | Assign access according to user responsibilities |

## 6. Security and User Roles

| User Role | Proposed Responsibility |
|---|---|
| Employee / Requester | Submit purchase requisitions |
| Department Manager | Review and approve requisitions |
| Procurement Specialist | Manage purchase orders |
| Warehouse User | Record goods receipts |
| Accounts Payable Specialist | Process and validate invoices |
| Finance Director | Approve purchases within delegated authority |

Actual Oracle job roles, duty roles and data access would need to be reviewed during implementation.

## 7. Assumptions and Dependencies

- Approval thresholds are subject to business approval.
- Supplier records are maintained accurately.
- Receiving users record actual delivered quantities.
- Invoice matching tolerances are agreed with Finance.
- User access is reviewed and approved before deployment.
- Proposed functionality is validated against the organization's Oracle Fusion release and configuration.

## 8. Implementation Considerations

The functional design would be reviewed with business stakeholders before configuration.

The implementation team would then:
1. Validate the business requirements.
2. Confirm the solution design.
3. Configure applicable Oracle Fusion functionality.
4. Perform functional and integration testing.
5. Conduct user acceptance testing.
6. Train end users and prepare for go-live.

*This is a simulated functional solution design. No live Oracle Fusion configuration was performed.*
