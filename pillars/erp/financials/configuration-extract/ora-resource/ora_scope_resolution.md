# Financials Configuration Extract — Scope Resolution

## Default scope

The default scope is **all 18** Financials functional areas listed below. Each
area is swept once via `shared.setup-export.functional-area-export` using its
`functional_area_code`.

| Functional area (folder) | Functional area | functional_area_code |
|---|---|---|
| budgetary-control-and-encumbrance-accounting | Budgetary Control and Encumbrance Accounting | ORA_XCC_PUBLICSECTOR |
| cash-management | Cash Management | ORA_CE_CASH_MGMT_BANK |
| collections | Collections | FIN_COLLECTIONS_DEPLOYED |
| customer-billing | Customer Billing | ORA_FIN_CUST_BILL |
| customer-payments | Customer Payments | ORA_FIN_CUSTOMER_PAYMENTS |
| customers | Customers | ORA_EGP_CUSTOMER |
| expenses | Expenses | FIN_EXPENSES_DEPLOYED |
| financial-reporting-structures | Financial Reporting Structures | ORA_ASK_FIN_REPORTING_STRUCT |
| fixed-assets | Fixed Assets | FIN_FIXED_ASSETS_DEPLOYED |
| general-ledger | General Ledger | ORA_FIN_GENERAL_LEDGER |
| intercompany | Intercompany | FIN_INTERCOMPANY_DEPLOYED |
| legal-structures | Legal Structures | ORA_ASK_LEGAL_STRUCTURES |
| organization-structures | Organization Structures | ORA_ASK_ORGANIZATION_STRUCTURE |
| payables | Payables | FIN_PAYABLES_DEPLOYED |
| payments | Payments | ORA_FIN_PAYMENTS |
| receivables | Receivables | FIN_RECEIVABLES_DEPLOYED |
| revenue-management | Revenue Management | ORA_VRM_REVENUE_MANAGEMENT |
| users-and-security | Users and Security | ORA_ASK_USERS_AND_SECURITY |

## Override

The `extract_scope` input overrides the default. It accepts a list of folder
names or `functional_area_code` values. An entry that matches neither column is
**reject**ed before any export runs, and the valid list above is returned to the
caller. An empty or omitted `extract_scope` resolves to the default (all 18).
