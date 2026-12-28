# Business Process Analysis – Procure-to-Pay

## 1. Current-State Process (As-Is)

The company currently manages purchasing through emails, spreadsheets and disconnected accounting records.

### Process Flow

1. Employee emails a purchase request to their manager.
2. Manager reviews and approves the request through email.
3. Procurement creates a purchase order using Excel.
4. Supplier delivers the requested goods.
5. Warehouse records delivered quantities in a spreadsheet.
6. Supplier emails the invoice to Finance.
7. Finance manually compares the invoice against the purchase order and delivery records.
8. Finance processes the supplier payment.

### Identified Pain Points

| ID | Process Area | Identified Problem | Business Impact |
|---|---|---|---|
| P01 | Requisition | Requests submitted through email | Incomplete information and poor tracking |
| P02 | Approval | Manual approval process | Delayed purchasing decisions |
| P03 | Purchasing | POs maintained in spreadsheets | Duplicate records and limited visibility |
| P04 | Receiving | Manual receipt tracking | Inaccurate delivery records |
| P05 | Invoice Processing | Manual invoice comparison | Reconciliation errors and delays |
| P06 | Reporting | Disconnected records | Limited management visibility |

## 2. Proposed Future-State Process (To-Be)

The proposed solution uses Oracle Fusion Cloud Procurement and Payables to standardize purchasing activities and improve transaction visibility.

### Process Flow

1. Employee submits a purchase requisition through Self Service Procurement.
2. The system routes the requisition for approval based on configured business rules.
3. The procurement team processes the approved request and creates a purchase order using Purchasing.
4. Supplier receives the purchase order and delivers the goods.
5. Warehouse records received quantities through Receiving.
6. Finance enters or imports the supplier invoice into Payables.
7. Invoice matching validates the invoice against the purchase order and receipt, according to configured rules.
8. Exceptions are investigated and resolved by the appropriate team.
9. Finance processes eligible supplier payments.

## 3. Oracle Functional Area Mapping

| Business Activity | Oracle Fusion Functional Area |
|---|---|
| Purchase requisitions | Self Service Procurement |
| Purchase order management | Purchasing |
| Supplier records | Supplier Management |
| Goods receipt | Receiving |
| Invoice processing | Payables |
| Invoice matching | Payables |
| Supplier payment | Payables |

## 4. Proposed Business Controls

- Purchase requisitions should follow defined approval rules.
- Approval requirements should reflect organizational authority and purchasing limits.
- Purchase orders should be traceable to approved purchasing requests.
- Goods received should be recorded accurately.
- Three-way matching should compare the purchase order, goods receipt and supplier invoice.
- Invoice discrepancies should be investigated according to configured tolerance and exception rules.

## 5. Expected Benefits

- More consistent purchasing procedures.
- Improved approval visibility and accountability.
- Better purchase order and receiving traceability.
- Reduced reliance on disconnected spreadsheets.
- Improved invoice validation and financial controls.
- Better visibility into procurement activities.

## 6. Assumptions and Limitations

This future-state process is a proposed functional design for a fictional manufacturing company. Specific approval hierarchies, invoice tolerances, security roles and configuration settings would need to be validated with business stakeholders during an actual implementation.

No live Oracle Fusion environment was configured or deployed as part of this case study.
