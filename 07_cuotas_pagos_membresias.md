# Cuotas, Pagos y Membresías
## [Fees, Payments & Memberships]

**Module Status:** Existing DDBB interpretation

## Purpose
This module manages membership fees, quotas, pending payments, payment status, and membership-related financial reporting.

## Why This Module Matters
Membership fees and payments are important for financial control, member status, revenue tracking, and follow-up.

## Related Original DDBB Tables / Queries

| Original Name | English Meaning | Type | Source Status |
|---|---|---|---|
| `Asociacion Cuotas` | Association Fees / Membership Dues | Query | Original from DDBB |
| `Empresas Cuotas` | Company Fees / Company Dues | Query | Original from DDBB |
| `Pendiente pago_Definir cuota` | Pending Payment / Define Fee | Query | Original from DDBB |

## Proposed Menus and Submenus

### Cuotas de Socios [Member Fees]
Membership fees assigned to member companies.

### Empresas con Cuotas [Companies with Fees]
List of companies with assigned membership fees or payment obligations.

### Pagos Pendientes [Pending Payments]
Pending, overdue, or unpaid membership fees.

### Definir Cuota [Define Fee]
Set or update the membership fee amount for a company or membership category.

### Recordatorios de Pago [Payment Reminders]
Automated or manual reminders for pending payments.

### Informes de Pagos [Payment Reports]
Payment summaries, pending fees, paid members, overdue members, and revenue reports.

## Suggested Frontend Screens

- Fees dashboard
- Company fees list
- Pending payments list
- Define fee form
- Payment status detail page
- Payment reports

## Suggested Data Fields for Prototype

- Company name
- Membership category
- Fee amount
- Payment status
- Due date
- Payment date
- Invoice/reference
- Notes
- Reminder sent
- Responsible person

## Automation Opportunities

- Payment reminder emails
- Overdue alerts
- Payment status dashboard
- Revenue summary reports
- Member fee history
- Exportable finance reports
