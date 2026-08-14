# Full-Fledged Property Management System — SRS & Architecture

## 1. Executive Summary

The Property Management System (PMS) is an API-first, multi-tenant platform for residential, commercial, industrial, retail, office, warehouse, apartment, villa, society, and mixed-use property operations. It is designed to evolve from a single-company deployment into a SaaS platform without rewriting core modules.

Primary objectives:

- Manage organizations, branches, users, roles, permissions, settings, and audit trails.
- Manage properties, owners, buildings, floors, units, amenities, tenants, leases, inspections, utilities, vendors, maintenance, documents, and workflows.
- Provide financially correct billing, invoicing, payments, allocations, receipts, deposits, expenses, owner accounting, reconciliation, and optional double-entry accounting.
- Support secure object storage for documents and photos.
- Support web dashboards now and tenant, manager, and vendor mobile apps later using the same backend APIs.

## 2. Technology Stack

### Backend

- ASP.NET Core Web API on the latest stable .NET LTS available at implementation time.
- C#, Entity Framework Core, PostgreSQL, MediatR, CQRS, FluentValidation, AutoMapper where useful, Serilog, JWT authentication, refresh token rotation, OpenAPI/Swagger, API versioning, dependency injection, global exception handling, REST APIs, and Hangfire or equivalent background processing.

### Frontend

- Angular with standalone components, TypeScript, Angular Material, Tailwind CSS, Reactive Forms, RxJS, route guards, HTTP interceptors, lazy-loaded feature routes, reusable server-side table infrastructure, and permission-aware navigation.

### Data and Storage

- PostgreSQL with normalized schemas, foreign keys, check constraints, uniqueness, indexes, transactions, UTC timestamps, and migration-based schema management.
- Object storage such as S3 for private files; PostgreSQL stores metadata only.

## 3. Feature Classification

| Area | MVP | Phase 2 | Advanced | Enterprise/Future |
|---|---|---|---|---|
| Administration | Organizations, branches, users, roles, permissions, settings, audit | Portfolio settings | Delegated administration | SaaS billing, tenant provisioning |
| Property operations | Properties, owners, buildings, floors, units, amenities, documents | Vacancy/listing | Facility/parking | Society/community portals |
| Tenant lifecycle | Tenants, occupants, documents | Leads, applications | Screening | Country-specific verification adapters |
| Leasing | Lease CRUD, approval, active leases | Renewals, termination, deposit settlement | Configurable workflows | Complex shared leasing |
| Billing/payments | Rent schedules, invoices, payments, allocations, receipts | Late fees, refunds, reversals | Reconciliation | Gateway marketplace |
| Maintenance | Requests, assignment, work orders, vendors | Inspections, materials | Vendor SLA scoring | Vendor mobile offline workflows |
| Utilities/expenses | Expenses, utility meters/readings | Tariffs and utility bills | Property tax/government charges | Automated meter integrations |
| Accounting | Basic ledgers and owner statements | Management fees | Double-entry accounting | Accounting package integrations |
| Notifications | In-app/email events | SMS/push | WhatsApp | Omnichannel campaign rules |
| Reporting | Core operational dashboards | Exports | Reporting read models | Warehouse/BI integration |
| Mobile | API-ready contracts | Tenant portal | Manager/vendor apps | Offline-first sync |

## 4. Architecture Principles

The solution separates Presentation, Application, Domain, Infrastructure, and Database responsibilities.

- Angular handles presentation, client validation, user interaction, and API communication only.
- Backend enforces authorization, business rules, workflows, financial calculations, transactions, and auditability.
- PostgreSQL enforces relationships, uniqueness, referential integrity, and critical constraints.
- Modules communicate through application interfaces, MediatR commands/queries, domain events, and integration events where needed.
- Financial operations are transactional and idempotent.
- Historical financial records are never silently deleted.

## 5. Multi-Tenancy and SaaS Strategy

Recommended model for MVP and Phase 2: shared database, shared schema, organization discriminator on every tenant-owned business table.

Alternatives:

1. **Shared database/shared schema**: lowest operational cost and fastest rollout; requires rigorous tenant filtering and optional PostgreSQL row-level security.
2. **Schema per tenant**: stronger logical isolation but more migration complexity.
3. **Database per tenant**: strongest isolation and enterprise fit but highest operational cost.

Recommendation: start with shared database/shared schema plus `organization_id`, global query filters, permission checks, composite indexes including `organization_id`, and optional PostgreSQL row-level security for high-sensitivity tables. Keep repository abstractions tenant-aware so schema-per-tenant or database-per-tenant can be introduced for enterprise customers later.

Tenant isolation controls:

- `organization_id` on business entities.
- User claims include organization, branch, roles, permissions, and accessible property scopes.
- EF Core global query filters for normal tenant-scoped queries.
- Backend authorization policies for each permission.
- Composite unique constraints scoped by organization.
- Audit log captures organization and actor.
- Optional PostgreSQL RLS policies for sensitive documents, tenant records, payments, and accounting tables.

## 6. Module Catalog

Each module below includes purpose, actors, screens, entities, tables, APIs, rules, validation, permissions, workflow, notifications, reports, audit, dependencies, and phase.

### 6.1 Organization Management

- **Phase**: MVP.
- **Purpose**: Manage property management companies, legal identity, branch structure, currency, timezone, fiscal year, branding, and tenant settings.
- **Actors**: Super Admin, Organization Admin.
- **Screens**: Organization list, organization detail, branch list, branch form, portfolio settings, organization settings.
- **Entities/Tables**: `admin.organizations`, `admin.branches`, `admin.portfolios`, `admin.organization_settings`.
- **APIs**: `GET/POST /api/v1/organizations`, `GET/PUT /api/v1/organizations/{id}`, `POST /api/v1/organizations/{id}/activate`, `POST /api/v1/organizations/{id}/deactivate`, branch CRUD under `/api/v1/branches`.
- **Business rules**: organization code unique globally; branch code unique per organization; inactive organizations block normal login except Super Admin support access.
- **Validation**: valid email, phone format, ISO currency, IANA timezone, fiscal year start month/day.
- **Permissions**: `Organization.View`, `Organization.Create`, `Organization.Update`, `Organization.Activate`, `Organization.Deactivate`, `Branch.*`.
- **Workflow**: optional organization approval for SaaS onboarding.
- **Notifications**: organization activated/deactivated, admin invitation.
- **Reports**: organization usage summary, portfolio count.
- **Audit**: create/update/status/settings changes.
- **Dependencies**: identity, settings, audit.

### 6.2 Identity, Users, RBAC, Sessions

- **Phase**: MVP.
- **Purpose**: Authentication, user lifecycle, roles, configurable permissions, login history, refresh token rotation, and session management.
- **Actors**: Super Admin, Organization Admin, all users.
- **Screens**: Login, forgot password, reset password, change password, user list, user detail, role editor, permission matrix, sessions, login history.
- **Entities/Tables**: `identity.users`, `identity.roles`, `identity.permissions`, `identity.user_roles`, `identity.role_permissions`, `identity.refresh_tokens`, `identity.login_history`, `identity.email_verification_tokens`, `identity.password_reset_tokens`.
- **APIs**: `/api/v1/auth/login`, `/refresh`, `/logout`, `/forgot-password`, `/reset-password`, `/change-password`, `/verify-email`, `/users`, `/roles`, `/permissions`.
- **Business rules**: backend authorization is authoritative; Angular only hides UI; refresh tokens rotate and reuse detection revokes token family; inactive users cannot authenticate.
- **Validation**: unique email/username per organization except platform admins; strong passwords; token expiry.
- **Permissions**: `User.*`, `Role.*`, `Permission.View`, `Session.Revoke`.
- **Workflow**: invitation -> email verification -> activation.
- **Notifications**: password reset, email verification, suspicious login.
- **Reports**: user activity, failed login report.
- **Audit**: login, logout, role changes, password changes, activation.
- **Dependencies**: organization, notifications, audit.

### 6.3 Settings, Numbering, Master Data

- **Phase**: MVP.
- **Purpose**: Centralize configurable currency, timezone, numbering, tax, late fee, escalation, reminders, and approval limits.
- **Actors**: Organization Admin, Accountant, Property Manager.
- **Screens**: General settings, numbering schemes, tax rates, reminder rules, approval limits, master data.
- **Entities/Tables**: `admin.settings`, `admin.number_sequences`, `admin.tax_rates`, `admin.reminder_rules`, `workflow.approval_limits`, master lookup tables.
- **APIs**: `/api/v1/settings`, `/api/v1/number-sequences`, `/api/v1/tax-rates`, `/api/v1/reminder-rules`.
- **Business rules**: numbering is concurrency-safe using database row locks or sequences; rules are versioned with effective dates.
- **Validation**: non-overlapping effective dates, valid prefixes, positive counters, valid tax percentages.
- **Permissions**: `Settings.View`, `Settings.Update`, `Numbering.Update`, `TaxRate.*`.
- **Workflow**: optional approval for tax/financial rule changes.
- **Notifications**: settings changed for high-risk financial settings.
- **Reports**: configuration export.
- **Audit**: all setting changes with old/new values.
- **Dependencies**: organization, audit.

### 6.4 Property, Owners, Buildings, Floors, Units, Amenities

- **Phase**: MVP/Phase 2.
- **Purpose**: Model real-world property hierarchy and ownership.
- **Actors**: Organization Admin, Property Owner, Property Manager, Leasing Manager, Accountant.
- **Screens**: Property list/detail/form, owner list/detail, building/floor/unit management, amenity management, ownership editor, vacancy board.
- **Entities/Tables**: `property.properties`, `property.owners`, `property.property_owners`, `property.buildings`, `property.floors`, `property.units`, `property.amenities`, `property.property_amenities`, `property.building_amenities`, `property.unit_amenities`.
- **APIs**: `/api/v1/properties`, `/owners`, `/buildings`, `/floors`, `/units`, `/amenities` plus nested reads for hierarchy.
- **Business rules**: ownership percentages for a property must total 100% when finalized; property cannot be deleted with active dependencies; archive instead; unit status derives from lease and maintenance state unless manually blocked.
- **Validation**: unique property code per organization, unique building code per property, unique floor number per building, unique unit number per building/floor scope, positive area/rent/deposit.
- **Permissions**: `Property.*`, `Owner.*`, `Building.*`, `Floor.*`, `Unit.*`, `Amenity.*`.
- **Workflow**: optional property approval before activation.
- **Notifications**: property archived, unit status changed, ownership updated.
- **Reports**: property list, occupancy, vacancy, property performance, owner statements.
- **Audit**: all mutations, ownership percentage changes.
- **Dependencies**: organization, documents, audit, settings.

### 6.5 Tenant, Leads, Applications, Screening

- **Phase**: MVP for tenants; Phase 2 for leads/applications; Advanced for screening.
- **Purpose**: Manage tenant profiles, occupants, co-tenants, emergency contacts, documents, and prospect-to-lease pipeline.
- **Actors**: Leasing Manager, Property Manager, Tenant, Organization Admin.
- **Screens**: Tenant list/detail/form, occupants, emergency contacts, tenant documents, lead board, application review, screening checklist.
- **Entities/Tables**: `tenant.tenants`, `tenant.tenant_contacts`, `tenant.occupants`, `tenant.leads`, `tenant.tenant_applications`, `tenant.screening_checks`.
- **APIs**: `/api/v1/tenants`, `/tenant-documents`, `/leads`, `/tenant-applications`, `/screening-checks`.
- **Business rules**: sensitive identifiers masked by default; tenant conversion from application preserves audit trail; rejected applications cannot directly create leases without reopening.
- **Validation**: valid contact details, date of birth not in future, required documents based on configurable tenant type.
- **Permissions**: `Tenant.*`, `TenantDocument.*`, `Lead.*`, `TenantApplication.*`, `Screening.*`.
- **Workflow**: lead -> contacted -> property visit -> application -> verification -> approved -> lease.
- **Notifications**: application submitted/approved/rejected, missing document, document expiring.
- **Reports**: tenant list, tenant ledger, payment history, outstanding, lead conversion.
- **Audit**: profile, document, screening, application decisions.
- **Dependencies**: identity for tenant portal users, document, workflow, audit.

### 6.6 Leasing, Rent Schedules, Deposits

- **Phase**: MVP/Phase 2.
- **Purpose**: Manage lease lifecycle, renewals, terminations, rent escalation, immutable rent schedules, and security deposits.
- **Actors**: Leasing Manager, Property Manager, Accountant, Tenant, Organization Admin.
- **Screens**: Lease list/detail/form, lease approval, rent schedule editor, renewal, termination, deposit ledger, settlement.
- **Entities/Tables**: `lease.leases`, `lease.lease_tenants`, `lease.rent_schedules`, `lease.lease_events`, `lease.security_deposits`, `lease.security_deposit_transactions`.
- **APIs**: `/api/v1/leases`, `/submit`, `/approve`, `/activate`, `/renew`, `/terminate`, `/rent-schedules`, `/security-deposits`.
- **Business rules**: no conflicting active leases for same unit unless shared leasing is enabled; end date must be after start date; finalized rent schedule rows are immutable; escalation only updates future schedules; deposit refund cannot exceed available balance.
- **Validation**: valid dates, due day 1-31, non-negative rent/deposit, non-overlapping rent schedules.
- **Permissions**: `Lease.View/Create/Update/Approve/Renew/Terminate`, `RentSchedule.*`, `SecurityDeposit.*`.
- **Workflow**: draft -> pending approval -> approved -> active -> expiring -> renewed/expired; termination request -> notice -> move-out inspection -> final settlement -> deposit settlement -> closed.
- **Notifications**: approval required, lease approved, lease active, lease expiring, termination requested, deposit refunded.
- **Reports**: active/expiring/expired leases, renewals, terminations, deposit ledger.
- **Audit**: every status transition, schedule change, deposit movement.
- **Dependencies**: property, tenants, billing, inspections, workflow, audit.

### 6.7 Billing, Invoices, Payments, Receipts, Reconciliation

- **Phase**: MVP/Phase 2/Advanced.
- **Purpose**: Generate charges, invoices, allocations, payments, receipts, late fees, refunds, reversals, and reconciliation.
- **Actors**: Accountant, Property Manager, Tenant, Organization Admin.
- **Screens**: Billing runs, invoice list/detail, payment entry, allocation editor, receipt, refund, reversal, reconciliation workspace.
- **Entities/Tables**: `billing.charge_types`, `billing.invoice_batches`, `billing.invoices`, `billing.invoice_lines`, `billing.billing_periods`, `billing.idempotency_keys`, `payment.payments`, `payment.payment_allocations`, `payment.receipts`, `payment.refunds`, `payment.payment_reversals`, `payment.reconciliation_imports`, `payment.reconciliation_matches`.
- **APIs**: `/api/v1/billing-runs`, `/invoices`, `/invoice-lines`, `/payments`, `/payment-allocations`, `/receipts`, `/refunds`, `/reconciliation`.
- **Business rules**: duplicate invoice generation prevented by unique `(organization_id, lease_id, billing_period_start, billing_period_end, charge_type)`; payments cannot exceed balance unless advance payments are enabled; cancelled invoices cannot receive normal payments; webhook retries use idempotency keys; payment allocation, invoice update, accounting entry, and receipt are one transaction.
- **Validation**: positive amounts, valid payment method, receipt number unique, allocation totals equal payment amount unless advance balance exists.
- **Permissions**: `Invoice.*`, `Payment.*`, `Payment.Refund`, `Payment.Reverse`, `Reconciliation.*`.
- **Workflow**: draft invoice -> generated -> partially paid/paid/overdue/cancelled/written off; payment received -> allocated -> receipt issued; refund/reversal approval where configured.
- **Notifications**: invoice generated, rent due/overdue, payment received/failed, refund processed.
- **Reports**: rent collection, outstanding, tenant ledger, AR, payment history, cash flow.
- **Audit**: all invoice status changes, payment allocation, refund, reversal.
- **Dependencies**: lease, settings, finance, notifications, audit, gateway abstraction.

### 6.8 Maintenance, Vendors, Work Orders, Inspections

- **Phase**: Phase 2/Advanced.
- **Purpose**: Manage maintenance requests, assignment, work orders, vendor execution, cost approvals, photos, comments, verification, and inspections.
- **Actors**: Tenant, Maintenance Manager, Maintenance Staff, Vendor, Property Manager.
- **Screens**: Maintenance list/detail, request form, assignment board, work orders, vendor jobs, inspection checklist, materials, photo upload.
- **Entities/Tables**: `maintenance.maintenance_categories`, `maintenance.requests`, `maintenance.request_comments`, `maintenance.work_orders`, `maintenance.work_order_materials`, `maintenance.inspections`, `maintenance.inspection_items`, `vendor.vendors`, `vendor.vendor_invoices`, `vendor.vendor_payments`.
- **APIs**: `/api/v1/maintenance-requests`, `/work-orders`, `/vendors`, `/inspections`.
- **Business rules**: emergency priority escalates notification; completion requires proof if configured; tenant confirmation can be required before closure; vendor payments trace to approved work/vendor invoice.
- **Validation**: valid priority/status transitions, estimated/actual cost non-negative, required photos/checklist items where configured.
- **Permissions**: `Maintenance.*`, `WorkOrder.*`, `Vendor.*`, `Inspection.*`.
- **Workflow**: reported -> acknowledged -> assigned -> in progress -> pending approval -> completed -> verified -> closed.
- **Notifications**: request reported, assigned, status changed, completed, approval required.
- **Reports**: open/completed requests, maintenance cost, vendor performance, SLA breaches.
- **Audit**: assignment, status, cost, vendor, verification changes.
- **Dependencies**: property, tenant, vendor, documents, workflow, audit.

### 6.9 Utilities, Expenses, Property Tax

- **Phase**: Phase 2/Advanced.
- **Purpose**: Track utilities, meters, readings, tariffs, bills, expenses, government charges, and property tax.
- **Actors**: Accountant, Property Manager, Maintenance Manager.
- **Screens**: Meter list/readings, tariffs, utility billing, expense list/detail, property tax schedule, government charges.
- **Entities/Tables**: `utility.meters`, `utility.meter_readings`, `utility.tariffs`, `utility.utility_bills`, `finance.expenses`, `finance.expense_categories`, `finance.government_charges`.
- **APIs**: `/api/v1/meters`, `/meter-readings`, `/utility-tariffs`, `/utility-bills`, `/expenses`, `/government-charges`.
- **Business rules**: utility rates are configurable; consumption cannot be negative unless corrected via adjustment; approved expenses can post accounting entries; property tax penalties are separate charge lines.
- **Validation**: current reading >= previous reading except correction, valid effective tariff, positive amounts.
- **Permissions**: `Utility.*`, `Expense.*`, `GovernmentCharge.*`.
- **Workflow**: expense submitted -> approval by limit -> approved/rejected -> paid.
- **Notifications**: utility bill generated, expense approval required, tax due.
- **Reports**: consumption, utility cost, meter history, expenses, property tax.
- **Audit**: readings, tariffs, expense approvals, payments.
- **Dependencies**: property, billing, finance, workflow.

### 6.10 Documents and File Security

- **Phase**: MVP/Phase 2.
- **Purpose**: Centralized document metadata, versions, expiry, access control, and signed object-storage access.
- **Actors**: All authorized roles.
- **Screens**: Document library, upload dialog, preview, version history, expiring documents.
- **Entities/Tables**: `document.documents`, `document.document_versions`, `document.document_categories`, `document.document_access_grants`.
- **APIs**: `/api/v1/documents`, `/documents/{id}/versions`, `/documents/{id}/download-url`, `/documents/{id}/preview-url`, `/documents/{id}/archive`.
- **Business rules**: no unrestricted object URLs; signed URLs are short-lived; sensitive documents require explicit permission; binaries are stored outside the application server.
- **Validation**: extension allowlist, MIME validation, max file size, safe filenames, malware scan status where available.
- **Permissions**: `Document.View/Upload/Download/Preview/Archive/Verify` plus entity-specific permissions.
- **Workflow**: upload -> optional scan -> available; verification for tenant identity documents.
- **Notifications**: document expiring, verification required, malware scan failed.
- **Reports**: document inventory, expiring documents.
- **Audit**: upload, download, preview, archive, access grant changes.
- **Dependencies**: object storage, notifications, audit.

### 6.11 Workflow and Approvals

- **Phase**: MVP for simple approvals; Advanced for configurable engine.
- **Purpose**: Configurable approval flows for leases, expenses, refunds, reversals, maintenance, and property approvals.
- **Actors**: Organization Admin, Approvers, Module users.
- **Screens**: Workflow designer, approval inbox, workflow instance detail, approval limits.
- **Entities/Tables**: `workflow.workflows`, `workflow.workflow_steps`, `workflow.workflow_instances`, `workflow.workflow_actions`, `workflow.workflow_approvals`, `workflow.approval_limits`.
- **APIs**: `/api/v1/workflows`, `/workflow-instances`, `/approvals`, `/approval-limits`.
- **Business rules**: approval limits are configurable; workflow actions are append-only; rejection requires reason where configured.
- **Validation**: valid step sequence, approver role exists, non-overlapping amount ranges.
- **Permissions**: `Workflow.*`, `Approval.View`, `Approval.Approve`, `Approval.Reject`.
- **Workflow**: configurable by entity type and organization.
- **Notifications**: approval required, approved, rejected, SLA breach.
- **Reports**: pending approvals, SLA, approval history.
- **Audit**: workflow config and every action.
- **Dependencies**: identity, settings, notifications, audit.

### 6.12 Notifications, Reminders, Background Jobs

- **Phase**: Phase 2/Advanced.
- **Purpose**: In-app, email, SMS, push, and optional WhatsApp notifications with configurable preferences and schedules.
- **Actors**: All users, Organization Admin.
- **Screens**: Notification center, preferences, templates, reminder schedules, background job monitor.
- **Entities/Tables**: `notification.notification_templates`, `notification.notification_events`, `notification.notification_deliveries`, `notification.user_preferences`, `notification.reminder_schedules`, `notification.outbox_messages`.
- **APIs**: `/api/v1/notifications`, `/notification-preferences`, `/notification-templates`, `/reminder-schedules`.
- **Business rules**: reminder timing configurable; deliveries idempotent by event recipient channel; heavy sending occurs in background jobs.
- **Validation**: valid channel, template variables, schedule offsets.
- **Permissions**: `Notification.View`, `Notification.ManageTemplates`, `Reminder.*`.
- **Workflow**: event -> outbox -> delivery worker -> provider response -> retry/dead-letter.
- **Notifications**: all configured system events.
- **Reports**: delivery success/failure, pending reminders.
- **Audit**: preference/template changes.
- **Dependencies**: Hangfire, email/SMS/push abstractions, audit.

### 6.13 Finance and Accounting

- **Phase**: Advanced.
- **Purpose**: Double-entry accounting, owner statements, management fees, ledgers, fiscal years, and source transaction traceability.
- **Actors**: Accountant, Organization Admin, Property Owner.
- **Screens**: Chart of accounts, journals, ledger, fiscal periods, owner statements, management fee rules.
- **Entities/Tables**: `finance.account_groups`, `finance.chart_of_accounts`, `finance.fiscal_years`, `finance.accounting_periods`, `finance.journal_entries`, `finance.journal_entry_lines`, `finance.ledgers`, `finance.owner_statements`, `finance.owner_statement_lines`, `finance.management_fee_rules`, `finance.owner_payments`.
- **APIs**: `/api/v1/chart-of-accounts`, `/journal-entries`, `/ledgers`, `/owner-statements`, `/management-fees`.
- **Business rules**: journal entries must balance; posted entries cannot be edited, only reversed; every accounting entry links to source module/entity/id; owner distributions follow effective ownership percentage.
- **Validation**: debit equals credit, open accounting period, valid account type, ownership percentages configured.
- **Permissions**: `Accounting.*`, `Journal.Post`, `Journal.Reverse`, `OwnerStatement.*`.
- **Workflow**: draft journal -> review -> post; owner statement -> approve -> pay.
- **Notifications**: statement ready, owner payment processed.
- **Reports**: P&L, cash flow, AR, AP, owner statement, ledger.
- **Audit**: all posting, reversal, account config, statement generation.
- **Dependencies**: billing, payments, expenses, property owners, workflow.

### 6.14 Dashboards, Reports, Search, Import/Export

- **Phase**: MVP for basic dashboards/search; Phase 2/Advanced for exports/reporting read models.
- **Purpose**: Role-based dashboards, operational reports, exports, global search, and bulk import.
- **Actors**: All authorized roles.
- **Screens**: Admin dashboard, owner dashboard, manager dashboard, tenant dashboard, report center, global search, import wizard, export jobs.
- **Entities/Tables**: `reporting.report_definitions`, `reporting.report_jobs`, `reporting.saved_filters`, `reporting.search_index`, import staging tables by module.
- **APIs**: `/api/v1/dashboard/{role}`, `/reports`, `/report-jobs`, `/search`, `/imports`, `/exports`.
- **Business rules**: large exports run in background; imports validate then preview before commit; dashboard queries use read models/views when scale requires.
- **Validation**: date ranges, required filters, import row validation.
- **Permissions**: `Dashboard.View`, `Report.*`, `Search.View`, `Import.*`, `Export.*`.
- **Workflow**: upload -> validate -> preview -> confirm -> import; report request -> job -> downloadable result.
- **Notifications**: export ready, import failed, report ready.
- **Reports**: all configured operational and financial reports.
- **Audit**: exports, imports, report access for sensitive reports.
- **Dependencies**: all modules, background jobs, document storage.

### 6.15 Parking, Visitor, Facility, Community

- **Phase**: Enterprise/Future.
- **Purpose**: Society/community operations, visitor tracking, parking assignments, facility bookings, and additional billable charges.
- **Actors**: Tenant, Security Staff, Receptionist, Property Manager, Accountant.
- **Screens**: Visitor entry, parking areas/slots, parking allocations, facility calendar, announcements, events, complaints.
- **Entities/Tables**: `property.parking_areas`, `property.parking_slots`, `property.parking_allocations`, `property.parking_payments`, `property.visitors`, `property.visits`, `property.facilities`, `property.facility_bookings`, `property.announcements`, `property.complaints`.
- **APIs**: `/api/v1/visitors`, `/visits`, `/parking-areas`, `/parking-slots`, `/parking-allocations`, `/facilities`, `/facility-bookings`, `/announcements`, `/complaints`.
- **Business rules**: facility capacity and overlapping booking prevention; visitor checkout required; parking slots cannot have conflicting active allocations.
- **Validation**: time ranges, capacity, vehicle data, host authorization.
- **Permissions**: `Visitor.*`, `Parking.*`, `Facility.*`, `Announcement.*`, `Complaint.*`.
- **Workflow**: facility booking request -> approval -> payment/charge -> confirmed; visitor pre-approval -> entry -> exit.
- **Notifications**: visitor arrival, booking approved/rejected, announcement published.
- **Reports**: visitor logs, parking occupancy, facility usage.
- **Audit**: visitor entries, parking assignments, facility approvals.
- **Dependencies**: tenant, billing, notifications, audit.

## 7. Roles and Permission Matrix

| Role | Core permissions |
|---|---|
| Super Admin | Platform-wide organization provisioning, support diagnostics, global configuration templates |
| Organization Admin | Full organization administration, users, roles, settings, all organization data |
| Property Owner | Own property dashboards, owner statements, documents, income/expense summaries |
| Property Manager | Properties, units, tenants, leases, maintenance, inspections, reports within assigned scope |
| Leasing Manager | Leads, applications, tenants, leases, renewals, terminations |
| Accountant | Invoices, payments, refunds, expenses, accounting, owner statements, financial reports |
| Maintenance Manager | Maintenance requests, work orders, vendors, inspections, approvals within limits |
| Maintenance Staff | Assigned requests, comments, photos, completion updates |
| Security Staff | Visitor management, access logs, selected tenant/unit lookup |
| Receptionist | Visitor pre-registration, basic tenant/property lookup, notifications |
| Tenant | Own profile, lease, invoices, payments, receipts, maintenance, documents, notifications |
| Vendor | Assigned work orders, job updates, materials, photos, invoices where enabled |

Permission naming convention: `{Module}.{Action}` such as `Property.View`, `Lease.Approve`, `Payment.Refund`, `Document.Download`, `Report.Export`.

## 8. Screen and Navigation Structure

- Login and account recovery.
- Main shell: dashboard, global search, notifications, profile, settings.
- Administration: organizations, branches, users, roles, permissions, settings, numbering, audit logs.
- Property Operations: properties, owners, buildings, floors, units, amenities, documents, inspections.
- Tenant and Leasing: leads, applications, tenants, tenant documents, leases, rent schedules, deposits.
- Finance: billing runs, invoices, payments, receipts, refunds, expenses, property tax, accounting, owner statements, reconciliation.
- Maintenance: requests, work orders, vendors, inspections, materials.
- Utilities: meters, readings, tariffs, utility bills.
- Reports: property, tenant, lease, financial, maintenance, utility, exports.
- Future Society: visitors, parking, facility bookings, announcements, complaints.

Menus must be built from backend-provided permissions and feature flags, not hardcoded authorization decisions in Angular.

## 9. Database ER Diagram

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ BRANCHES : has
    ORGANIZATIONS ||--o{ USERS : owns
    USERS }o--o{ ROLES : assigned
    ROLES }o--o{ PERMISSIONS : grants
    ORGANIZATIONS ||--o{ PROPERTIES : owns
    PROPERTIES ||--o{ BUILDINGS : contains
    BUILDINGS ||--o{ FLOORS : contains
    FLOORS ||--o{ UNITS : contains
    PROPERTIES }o--o{ OWNERS : ownership
    TENANTS ||--o{ LEASES : signs
    UNITS ||--o{ LEASES : leased_as
    LEASES ||--o{ RENT_SCHEDULES : schedules
    LEASES ||--o{ INVOICES : bills
    INVOICES ||--o{ INVOICE_LINES : contains
    PAYMENTS ||--o{ PAYMENT_ALLOCATIONS : allocates
    INVOICES ||--o{ PAYMENT_ALLOCATIONS : paid_by
    LEASES ||--o{ SECURITY_DEPOSIT_TRANSACTIONS : tracks
    UNITS ||--o{ MAINTENANCE_REQUESTS : has
    MAINTENANCE_REQUESTS ||--o{ WORK_ORDERS : creates
    VENDORS ||--o{ WORK_ORDERS : assigned
    UNITS ||--o{ METERS : has
    METERS ||--o{ METER_READINGS : records
    ORGANIZATIONS ||--o{ DOCUMENTS : stores
    WORKFLOWS ||--o{ WORKFLOW_INSTANCES : runs
    JOURNAL_ENTRIES ||--o{ JOURNAL_ENTRY_LINES : contains
```

## 10. PostgreSQL Schema Design and Key Tables

Recommended schemas: `identity`, `admin`, `property`, `tenant`, `lease`, `billing`, `payment`, `maintenance`, `vendor`, `utility`, `finance`, `document`, `notification`, `workflow`, `audit`, `reporting`.

Common columns for mutable business tables:

- `id uuid primary key`
- `organization_id uuid not null references admin.organizations(id)` where tenant-scoped
- `unique_id uuid not null unique default gen_random_uuid()` when public identifiers are needed
- `created_by uuid null`, `created_date timestamptz not null default now()`
- `modified_by uuid null`, `modified_date timestamptz null`
- `is_active boolean not null default true`
- `deleted_by uuid null`, `deleted_date timestamptz null` where soft deletion applies

### 10.1 Administration and Identity Tables

| Table | Important columns | Constraints/indexes |
|---|---|---|
| `admin.organizations` | `organization_code`, `organization_name`, `legal_name`, `registration_number`, `tax_number`, `email`, `phone`, `website`, address fields, `currency`, `time_zone`, `logo_document_id`, `fiscal_year_start`, `status` | unique `organization_code`; indexes `status`, `organization_name` |
| `admin.branches` | `organization_id`, `branch_code`, `branch_name`, address, contact, `status` | unique `(organization_id, branch_code)` |
| `admin.settings` | `organization_id`, `setting_key`, `setting_value jsonb`, `effective_from`, `effective_to` | unique active `(organization_id, setting_key, effective_from)` |
| `admin.number_sequences` | `organization_id`, `document_type`, `prefix`, `year`, `current_value`, `padding`, `version` | unique `(organization_id, document_type, year)`; row lock for increments |
| `identity.users` | `organization_id`, `branch_id`, `first_name`, `last_name`, `email`, `mobile`, `username`, `password_hash`, `profile_image_document_id`, `is_active`, `last_login_date` | unique `(organization_id, email)`, `(organization_id, username)` |
| `identity.roles` | `organization_id`, `role_name`, `is_system_role`, `is_active` | unique `(organization_id, role_name)` |
| `identity.permissions` | `module`, `permission`, `description` | unique `(module, permission)` |
| `identity.user_roles` | `user_id`, `role_id` | primary key `(user_id, role_id)` |
| `identity.role_permissions` | `role_id`, `permission_id` | primary key `(role_id, permission_id)` |
| `identity.refresh_tokens` | `user_id`, `token_hash`, `expires_at`, `revoked_at`, `replaced_by_token_hash`, `family_id` | unique `token_hash`; index `(user_id, family_id)` |
| `identity.login_history` | `user_id`, `ip_address`, `user_agent`, `success`, `failure_reason`, `created_date` | index `(user_id, created_date desc)` |

### 10.2 Property Tables

| Table | Important columns | Constraints/indexes |
|---|---|---|
| `property.properties` | `organization_id`, `property_code`, `property_name`, `property_type`, address, geo, areas, values, tax, `status`, `description` | unique `(organization_id, property_code)`; GIN full-text index on code/name/address |
| `property.owners` | `organization_id`, `owner_code`, `name`, `email`, `mobile`, address, `tax_info_encrypted`, `bank_info_encrypted`, `status` | unique `(organization_id, owner_code)` |
| `property.property_owners` | `property_id`, `owner_id`, `ownership_percentage`, `effective_from`, `effective_to` | check `ownership_percentage > 0 and <= 100`; index `(property_id, effective_from)` |
| `property.buildings` | `organization_id`, `property_id`, `building_code`, `building_name`, `number_of_floors`, address, `status` | unique `(property_id, building_code)` |
| `property.floors` | `organization_id`, `building_id`, `floor_number`, `floor_name`, `total_units`, `status` | unique `(building_id, floor_number)` |
| `property.units` | `organization_id`, `property_id`, `building_id`, `floor_id`, `unit_number`, `unit_type`, `area`, bedrooms, bathrooms, `rent_amount`, `security_deposit`, `availability_status`, `status` | unique `(building_id, floor_id, unit_number)`; index `(organization_id, availability_status)` |
| `property.amenities` | `organization_id`, `amenity_name`, `description`, `is_active` | unique `(organization_id, amenity_name)` |

### 10.3 Tenant and Lease Tables

| Table | Important columns | Constraints/indexes |
|---|---|---|
| `tenant.tenants` | `organization_id`, `tenant_code`, type, names/company, contact, `profile_photo_document_id`, `status`, `notes` | unique `(organization_id, tenant_code)`; index email/mobile |
| `tenant.occupants` | `tenant_id`, name, relationship, contact, `is_primary` | index `tenant_id` |
| `tenant.leads` | `organization_id`, contact, preferred property/unit, budget, move_in_date, source, status | index `(organization_id, status)` |
| `tenant.tenant_applications` | `lead_id`, `tenant_id`, preferred unit, expected_move_in_date, status | index status |
| `lease.leases` | `organization_id`, `lease_number`, `property_id`, `building_id`, `floor_id`, `unit_id`, `tenant_id`, dates, rent, frequency, deposit, due day, late fee, escalation, `status` | unique `(organization_id, lease_number)`; exclusion constraint or partial unique strategy for active unit leases |
| `lease.rent_schedules` | `lease_id`, effective dates, rent, maintenance, utility, tax, discount, escalation, status, `is_finalized` | no overlap using daterange exclusion per lease for active/final schedules |
| `lease.security_deposits` | `lease_id`, required_amount, held_amount, refunded_amount, status | unique `lease_id` |
| `lease.security_deposit_transactions` | `security_deposit_id`, transaction_type, amount, source_entity, remarks | index `(security_deposit_id, created_date)` |

### 10.4 Billing and Payment Tables

| Table | Important columns | Constraints/indexes |
|---|---|---|
| `billing.charge_types` | `organization_id`, code, name, category, taxable, active | unique `(organization_id, code)` |
| `billing.invoices` | `organization_id`, `invoice_number`, property/unit/tenant/lease ids, period start/end, dates, subtotal, tax, discount, late_fee, total, paid, balance, status, finalized_at | unique `(organization_id, invoice_number)`; unique idempotent billing constraint by lease/period/type where applicable |
| `billing.invoice_lines` | `invoice_id`, charge_type_id, description, quantity, rate, tax, discount, line_total | index invoice |
| `payment.payments` | `organization_id`, `receipt_number`, tenant_id, lease_id, date, amount, method, transaction refs, status, idempotency_key | unique `(organization_id, receipt_number)`; unique `(organization_id, idempotency_key)` where not null |
| `payment.payment_allocations` | `payment_id`, `invoice_id`, amount, allocated_date | unique `(payment_id, invoice_id)` |
| `payment.refunds` | payment_id, amount, reason, status, gateway_reference | index payment/status |
| `payment.reconciliation_imports` | organization_id, file_document_id, status, imported_by | index status |
| `payment.reconciliation_matches` | import_id, payment_id, bank_reference, amount, match_status | index match_status |

### 10.5 Operations, Finance, Document, Workflow, Audit Tables

| Table | Important columns | Constraints/indexes |
|---|---|---|
| `maintenance.requests` | organization/property/unit/tenant ids, request_number, category_id, priority, description, assigned_staff_id, vendor_id, costs, status, completed_date, tenant_rating | unique `(organization_id, request_number)`; index `(organization_id, status, priority)` |
| `maintenance.work_orders` | request_id, work_order_number, vendor_id, assigned_staff_id, dates, costs, status, remarks | unique `(organization_id, work_order_number)` |
| `vendor.vendors` | organization_id, vendor_code, name, type, contact, GST/PAN, encrypted bank details, rating, status | unique `(organization_id, vendor_code)` |
| `utility.meters` | organization_id, unit_id, meter_number, meter_type, installation_date, status | unique `(organization_id, meter_number)` |
| `utility.meter_readings` | meter_id, reading_date, previous_reading, current_reading, consumption, source, photo_document_id, verified_by | unique `(meter_id, reading_date)` |
| `finance.journal_entries` | organization_id, entry_number, date, source_module, source_entity_id, status, posted_at | unique `(organization_id, entry_number)` |
| `finance.journal_entry_lines` | journal_entry_id, account_id, debit, credit, property_id, owner_id | check debit/credit non-negative and not both positive |
| `document.documents` | organization_id, entity_type, entity_id, category_id, document_type, number_masked, storage_key, expiry_date, status | index `(organization_id, entity_type, entity_id)` |
| `workflow.workflow_instances` | organization_id, workflow_id, entity_type, entity_id, status, current_step | unique active instance per entity where configured |
| `audit.audit_logs` | organization_id, user_id, entity, entity_id, action, old_value jsonb, new_value jsonb, ip_address, user_agent, timestamp | append-only; index `(organization_id, entity, entity_id, timestamp desc)` |

## 11. Index Strategy

- Every tenant-scoped table includes leading `organization_id` in common lookup indexes.
- Unique business numbers are scoped by organization unless platform-global by definition.
- Use partial indexes for active records, e.g. active leases and active units.
- Use PostgreSQL GIN indexes for full-text search vectors on property, unit, tenant, lease, invoice, payment, maintenance, and vendor search documents.
- Use BRIN or partitioning for very large append-only audit, notification, and ledger tables when volume grows.
- Use composite indexes for dashboard queries: `(organization_id, status)`, `(organization_id, property_id, status)`, `(organization_id, due_date, status)`.

## 12. Backend Architecture

Recommended solution layout:

```text
src/
  Pms.Api/
  Pms.Application/
  Pms.Domain/
  Pms.Infrastructure/
  Pms.Persistence/
  Pms.Shared/
tests/
  Pms.UnitTests/
  Pms.IntegrationTests/
  Pms.ArchitectureTests/
```

Patterns:

- CQRS with MediatR commands/queries per module.
- FluentValidation validators for request commands.
- EF Core repositories only where they add value; otherwise use DbContext behind application services.
- Domain services for lease conflict checks, billing, payment allocation, rent escalation, deposit settlement, and accounting posting.
- Pipeline behaviors for validation, authorization, transactions, idempotency, logging, and audit metadata.
- Outbox pattern for notifications and integration events.
- Background workers for invoice generation, reminders, overdue updates, document expiry, utility billing, exports, email/SMS, and reconciliation.

## 13. Frontend Architecture

Recommended Angular structure:

```text
src/app/
  core/        auth, interceptors, guards, API clients, config
  shared/      data-table, forms, dialogs, pipes, directives
  layout/      shell, sidebar, topbar, breadcrumbs
  features/    administration, properties, tenants, leases, billing, maintenance, reports
```

Frontend rules:

- Use standalone components and lazy routes.
- Use Reactive Forms and reusable validation components.
- Use a generic data table with server-side pagination, sorting, filtering, column selection, export, row actions, and bulk actions.
- Use route guards for UX only; backend remains authoritative.
- Use HTTP interceptors for JWT, refresh handling, correlation IDs, error normalization, and loading indicators.
- Never load full datasets unnecessarily.

## 14. API Standards

Base path: `/api/v1/{module}`.

Consistent success response:

```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {},
  "errors": []
}
```

Paginated response:

```json
{
  "success": true,
  "data": [],
  "pagination": {
    "pageIndex": 1,
    "pageSize": 20,
    "totalRecords": 100,
    "totalPages": 5
  }
}
```

Error response:

```json
{
  "success": false,
  "message": "Validation failed",
  "data": null,
  "errors": [
    { "field": "email", "message": "Invalid email address" }
  ]
}
```

Common query parameters:

- `pageIndex`, `pageSize`
- `sortBy`, `sortDirection`
- `search`
- module-specific filters such as `propertyId`, `status`, `fromDate`, `toDate`

Common headers:

- `Authorization: Bearer {jwt}`
- `X-Correlation-Id`
- `Idempotency-Key` for financial/webhook/job-sensitive requests.

## 15. Sample API Contracts

### Create Property

`POST /api/v1/properties`

```json
{
  "propertyCode": "PROP-2026-00001",
  "propertyName": "Central Business Tower",
  "propertyType": "Office",
  "address": "100 Main Street",
  "city": "Austin",
  "state": "TX",
  "country": "US",
  "pincode": "78701",
  "totalArea": 250000,
  "builtUpArea": 210000,
  "status": "Active"
}
```

### Create Lease

`POST /api/v1/leases`

```json
{
  "propertyId": "uuid",
  "buildingId": "uuid",
  "floorId": "uuid",
  "unitId": "uuid",
  "tenantId": "uuid",
  "startDate": "2026-09-01",
  "endDate": "2027-08-31",
  "rentAmount": 25000,
  "rentFrequency": "Monthly",
  "securityDeposit": 50000,
  "dueDay": 5,
  "noticePeriod": 60,
  "gracePeriod": 5
}
```

### Generate Invoice Batch

`POST /api/v1/billing-runs/rent`

```json
{
  "billingPeriodStart": "2026-09-01",
  "billingPeriodEnd": "2026-09-30",
  "propertyId": "uuid",
  "dryRun": false
}
```

### Record Payment

`POST /api/v1/payments`

```json
{
  "tenantId": "uuid",
  "leaseId": "uuid",
  "paymentDate": "2026-09-05T10:30:00Z",
  "amount": 50000,
  "paymentMethod": "BankTransfer",
  "transactionReference": "BANK-123",
  "allocations": [
    { "invoiceId": "uuid", "amount": 30000 },
    { "invoiceId": "uuid", "amount": 20000 }
  ]
}
```

## 16. Critical Business Rules

1. A unit cannot have conflicting active leases unless shared/multi-tenant leasing is enabled for that unit and lease type.
2. Historical invoices cannot be modified after finalization; use credit notes, cancellation, write-off, or reversal.
3. Payments cannot exceed invoice balance unless advance payments are explicitly enabled.
4. Duplicate payment webhooks must not create duplicate payments.
5. Lease end date cannot be before start date.
6. Rent schedule date ranges cannot overlap for the same lease.
7. Security deposit refunds cannot exceed available deposit.
8. Cancelled invoices cannot receive normal payments.
9. Only authorized users can approve financial transactions.
10. Financial reversals must create traceable reversal transactions.
11. Posted accounting entries cannot be silently deleted.
12. Tenant documents are only accessible to authorized users.
13. A property with active dependencies is archived, not deleted.
14. Invoice numbers are unique per organization.
15. Receipt numbers are unique per organization.
16. Lease numbers are unique per organization.
17. Scheduled jobs are idempotent.
18. Financial operations are transaction-safe.
19. Important business changes are audited.

## 17. Workflow Definitions

- **Lease approval**: Draft -> PendingApproval -> Approved -> Active -> Expiring -> Renewed/Expired/Terminated/Cancelled.
- **Lease termination**: Active -> TerminationRequest -> NoticePeriod -> MoveOutInspection -> FinalSettlement -> SecurityDepositSettlement -> Closed.
- **Maintenance**: Reported -> Acknowledged -> Assigned -> InProgress -> PendingApproval -> Completed -> Verified -> Closed.
- **Expense**: Draft -> Submitted -> ApprovalByLimit -> Approved/Rejected -> Paid/Cancelled.
- **Refund/reversal**: Requested -> ApprovalByLimit -> Approved -> Processed -> Posted.
- **Import**: Uploaded -> Validated -> Previewed -> Confirmed -> Imported/Failed.

## 18. Notification Events

Core events:

- Rent due, rent overdue, invoice generated, payment received, payment failed, refund processed.
- Lease expiring, lease expired, lease approved, lease terminated.
- Maintenance reported, assigned, completed, verified.
- Inspection scheduled, inspection completed.
- Document expiring, document verification required.
- Approval required, approved, rejected, SLA breach.
- Export ready, import failed.

Channels: in-app, email, SMS, push, and optional WhatsApp. User preferences and reminder offsets are configurable.

## 19. Background Jobs

- Monthly invoice generation.
- Rent due and overdue reminders.
- Overdue invoice status calculation.
- Lease expiry reminders.
- Document expiry reminders.
- Utility billing.
- Report/export generation.
- Email/SMS/push delivery.
- Payment gateway reconciliation.
- Outbox message dispatcher.
- Audit/archive retention tasks.

Each job uses idempotency keys and safe retry behavior.

## 20. Financial Transaction Flow

Payment transaction:

```text
Validate payment request
  -> acquire idempotency key
  -> begin database transaction
  -> create payment
  -> allocate across invoices
  -> update invoice paid and balance amounts
  -> create receipt number
  -> post accounting journal entry where enabled
  -> append audit records
  -> enqueue notification outbox message
  -> commit transaction
```

Invoice generation:

```text
Find active leases and effective rent schedules
  -> calculate charge lines through billing engine
  -> enforce unique lease/period/charge constraint
  -> create invoice batch and invoices
  -> finalize generated invoices if configured
  -> enqueue notifications
```

## 21. Accounting Design

Accounting is implemented as an advanced module with double-entry support.

- Rent invoice: debit Accounts Receivable, credit Rental Income and Tax Payable where applicable.
- Rent payment: debit Bank/Cash, credit Accounts Receivable.
- Expense invoice: debit Expense account, credit Accounts Payable.
- Expense payment: debit Accounts Payable, credit Bank/Cash.
- Security deposit receipt: debit Bank, credit Security Deposit Liability.
- Security deposit refund: debit Security Deposit Liability, credit Bank.

Every journal entry stores `source_module`, `source_entity_type`, and `source_entity_id`. Posted journals are immutable and reversed with linked reversal entries.

## 22. Security Architecture

- JWT access tokens with short expiry.
- Refresh token rotation and token-family reuse detection.
- Password hashing with a modern adaptive algorithm through ASP.NET Core Identity-compatible services.
- Permission authorization enforced in ASP.NET Core policies.
- CORS allowlist by environment.
- Rate limiting for auth, payment webhooks, document URLs, and sensitive endpoints.
- Input validation with FluentValidation and server-side model binding.
- Secure headers and HTTPS in all non-local environments.
- SQL injection protection through EF Core parameterization and no unsafe dynamic SQL.
- XSS mitigation through Angular sanitization and strict output encoding.
- CSRF considerations for cookie-based flows; bearer-token APIs should still protect refresh endpoints if cookies are used.
- No secrets in source code; use environment variables, managed secret stores, or deployment secret providers.

## 23. Audit Architecture

Audit logs capture user, organization, entity, entity id, action, old value, new value, timestamp, IP address, user agent, and correlation id.

Implementation approach:

- EF Core save-change interceptor for entity mutations.
- Explicit domain audit events for financial and workflow actions.
- Append-only table with no normal update/delete path.
- Separate permission for audit viewing.
- Retention policies configurable; financial and security audit retention should be long-lived.

## 24. File and Document Architecture

- Store binaries in S3-compatible object storage.
- Store only metadata and storage keys in PostgreSQL.
- Generate safe filenames and object keys.
- Validate extension, MIME type, file size, and malware scan result where available.
- Use short-lived signed URLs for download/preview.
- Enforce authorization before signed URL generation.
- Version documents instead of overwriting.
- Mask sensitive document numbers in normal responses.

## 25. Reporting Architecture

For MVP, simple reports can query transactional tables using projections, pagination, and `AsNoTracking`. For advanced scale, use reporting views/read models and materialized summaries.

Recommended evolution:

```text
Transactional database -> reporting views/read models -> dashboard/report APIs -> export jobs
```

Future enterprise deployments can add a reporting replica, data warehouse, or BI integration.

## 26. Testing Strategy

Unit tests:

- Lease date validation and active lease conflict detection.
- Rent escalation and rent schedule overlap rules.
- Billing engine calculations: rent, tax, discounts, utility, parking, late fees.
- Payment allocation and overpayment rules.
- Security deposit deductions/refunds.
- Accounting entry balance rules.

Integration tests:

- Authentication, refresh token rotation, and permissions.
- Organization tenant isolation.
- Property/unit/tenant/lease APIs.
- Invoice generation idempotency.
- Payment transaction and allocation.
- Document signed URL authorization.

End-to-end tests:

- Create property -> building -> floor -> unit -> tenant -> lease -> invoice -> payment -> receipt.
- Maintenance request -> assignment -> work order -> completion -> verification -> closure.
- Lead -> application -> approval -> lease.

Quality gates:

- Build, unit tests, integration tests, Angular lint/test, API contract tests, migration validation, security scan, dependency scan.

## 27. Deployment Architecture

```text
Angular static app -> CDN/web server
ASP.NET Core API -> load balancer -> app instances
Hangfire workers -> separate scalable worker instances
PostgreSQL -> managed database with backups/PITR
Redis -> cache/distributed locks where useful
S3-compatible storage -> private document bucket
Observability -> logs, metrics, traces, alerts
```

Use Docker images, environment-specific configuration, managed secrets, health checks, readiness checks, and blue/green or rolling deployments.

## 28. CI/CD Strategy

Pipeline stages:

1. Restore dependencies.
2. Static analysis and formatting.
3. Backend build and tests.
4. Frontend build, lint, and tests.
5. Migration script generation/validation.
6. Container image build and vulnerability scan.
7. Deploy to development.
8. Approval gate to staging/production.
9. Run smoke tests after deployment.

Never commit passwords, JWT secrets, database credentials, API keys, payment keys, or provider credentials.

## 29. Backup and Disaster Recovery

- Automated PostgreSQL backups with point-in-time recovery where supported.
- Object-storage versioning for documents.
- Backup retention based on compliance and business requirements.
- Periodic restore tests.
- Suggested targets for production: RPO <= 15 minutes where PITR is available; RTO <= 4 hours for standard SaaS tier, tighter for enterprise tier.
- Document incident runbooks for database restore, object restore, key compromise, failed deployment rollback, and payment reconciliation errors.

## 30. Mobile API Strategy

Use the same versioned APIs for Angular and future mobile applications, with mobile-optimized DTOs where necessary.

Tenant mobile:

- Dashboard, lease, rent, invoices, payments, receipts, maintenance, documents, notifications, profile.

Property manager mobile:

- Property list, unit list, tenant list, maintenance, inspections, rent collection, notifications, photo uploads.

Vendor mobile:

- Assigned work orders, job details, location, priority, materials, photos, accept/start/complete job, remarks, material usage.

Design considerations:

- Stable API versioning.
- Pagination everywhere.
- Signed upload/download URLs.
- Push notification tokens per device.
- Offline-friendly sync for inspections and vendor job updates in future phases.

## 31. Open Decisions and Recommendations

| Topic | Alternatives | Recommendation |
|---|---|---|
| Multi-tenancy | shared schema, schema per tenant, database per tenant | Start shared schema with strong isolation; reserve database-per-tenant for enterprise |
| Lease conflict enforcement | app-only check, database exclusion constraint, both | Use both; database constraint is final guard |
| Number generation | app counters, DB sequences, row-locked sequence table | Use row-locked `number_sequences` per organization/document/year for configurable formats |
| Billing engine | fixed invoice columns, generic charge lines | Use generic invoice lines with charge types; keep summary columns for performance |
| Accounting | simple ledger, double-entry | MVP can use transaction ledgers; advanced module should be double-entry |
| Reporting | EF queries, read models, warehouse | Start projections; introduce read models/materialized views as data grows |
| File access | public URLs, proxy downloads, signed URLs | Use signed URLs after backend authorization; proxy only for highly sensitive downloads |
| Payment gateway | direct provider coupling, gateway abstraction | Use `IPaymentGateway` abstraction and verify webhooks server-side |

## 32. Implementation Roadmap

1. Release 1: authentication, organization, users, roles, permissions, settings, audit.
2. Release 2: properties, owners, buildings, floors, units, amenities, documents.
3. Release 3: tenants, tenant documents, applications, leads.
4. Release 4: leases, approvals, renewal, termination, security deposit.
5. Release 5: rent schedule, billing, invoices, payments, receipts, late fees.
6. Release 6: maintenance, work orders, vendors, inspections.
7. Release 7: utilities, expenses, property tax.
8. Release 8: accounting, owner statements, management fees, reconciliation.
9. Release 9: notifications, email, SMS, push, scheduled jobs.
10. Release 10: dashboards, reports, exports, analytics.
11. Release 11: visitor management, parking, facility booking, society management.
12. Release 12: tenant mobile app, property manager app, vendor app.
