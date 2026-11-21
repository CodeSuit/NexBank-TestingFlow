# NexBank Application Test Plan

**Application:** NexBank  
**Environment:** https://mynex.runasp.net  
**Technology:** ASP.NET Web Forms, C# / .NET Framework 4.8.1, SQL Server  
**Document status:** Test plan. This document does not claim that tests have been executed or passed.

## 1. Purpose
Define functional, integration, security, usability and regression coverage for NexBank. Treat this document as a plan for execution and recording results, not evidence that every feature exists or works.

## 2. Scope and roles
- **Public visitor:** landing page, branch information, contact details and public navigation.
- **Customer:** authentication, dashboard, profile, accounts, transactions and available self-service features.
- **Employee:** customer servicing and operational tasks exposed by the application.
- **Branch manager:** account-opening review, customer/document review and branch-level approvals where implemented.
- **Administrator:** users, employees, branches, roles, permissions, dashboards and reports where implemented.

Classify each module before testing as **Implemented**, **Partially implemented**, **Not implemented** or **Not yet verified**. Do not mark unavailable features as Passed.

## 3. Test approach
1. Review the deployed application and identify accessible routes and role permissions.
2. Prepare dedicated test accounts and safe demo data.
3. Execute smoke tests before broader functional testing.
4. Test positive, negative, boundary, validation, authorization and persistence scenarios.
5. Verify critical business operations against the database using approved read-only checks where possible.
6. Record evidence, defects, environment, build/version and retest outcome.
7. Run regression tests after fixes.

## 4. Functional test coverage

### 4.1 Public website
- Verify the base URL loads without server errors.
- Verify navigation links, logo, footer, branch/contact content and responsive layouts.
- Verify branch listing, count, displayed details and empty/error states.
- Verify internal/external navigation destinations.
- Check that development/demo-only content is not exposed unintentionally.

### 4.2 Authentication and session
- Login with valid and invalid credentials.
- Validate required fields, trimming, validation messages and configured lockout/rate limits.
- Verify role-specific landing pages and access restrictions.
- Verify logout invalidates the authenticated session.
- Verify direct navigation to protected pages while unauthenticated.
- Verify expiry, refresh, browser back/forward navigation and multi-tab behaviour.
- Verify password-change validation and old/new password behaviour.

### 4.3 Customer portal
- Verify dashboard displays the authenticated customer's information.
- Verify profile display/update validations.
- Verify customers can access only their own accounts, balances and transactions.
- Verify empty states and server-error handling.
- Verify menu links and page-level authorization.

### 4.4 Accounts
- Verify account list, account details, status and balance display.
- Verify access is scoped to the customer or authorized staff role.
- Verify inactive, frozen, closed and pending account handling according to implemented rules.
- Verify account-opening submission and approval lifecycle only if implemented.
- Verify an account identifier alone cannot authorize access.

### 4.5 Deposits and withdrawals
- Verify valid deposit and withdrawal workflows using designated demo accounts only.
- Validate amount is required, numeric, positive and within configured limits.
- Test zero, negative, malformed, excessive and boundary amounts.
- Verify insufficient-balance withdrawals are rejected.
- Verify successful operations update balance and transaction history consistently.
- Verify retries/duplicate submissions do not create duplicate ledger entries.
- Verify failures do not partially update balances or transaction records.
- Verify transaction account, amount, type, timestamp and status.

**Safety:** NexBank is a learning/demo application with simulated funds. Never use real customer money or live banking credentials.

### 4.6 Transfers, beneficiaries, loans and complaints
These are conditional test areas. Confirm the module is implemented before executing tests.
- Transfers: source/destination validation, ownership, insufficient funds, same-account rejection, atomicity and duplicate request handling.
- Beneficiaries: create/update/delete, validation, ownership and configured approval/wait period.
- Loans: application validation, status transitions, decision visibility and role restrictions.
- Complaints/queries: creation, viewing, assignment, status updates, comments and role-based visibility.

Do not report a conditional module as tested when no working feature is available.

### 4.7 KYC and document uploads
- Verify allowed file extensions, MIME types and size limits.
- Reject unsupported, oversized and empty files.
- Verify safe filenames, storage permissions and download authorization.
- Verify uploaded documents are associated with the correct customer/application.
- Verify uploaded content cannot execute as server-side code.
- Verify sensitive documents are not exposed through public URLs or directory browsing.

### 4.8 Employee, branch manager and admin
- Verify role-specific dashboards and navigation.
- Verify employee search and customer access are permission-scoped.
- Verify branch managers access only permitted branch data.
- Verify account-opening review, document review and approval/rejection flows if implemented.
- Verify admin user, employee, branch, role and permission management where implemented.
- Verify privileged actions are auditable and unauthorized roles cannot invoke them directly.
- Verify report filtering, pagination, export and data accuracy where implemented.

### 4.9 Reports and exports
- Validate date range, status, branch and account filters.
- Compare visible report totals with source records.
- Verify Excel/PDF exports contain the filtered dataset and open correctly.
- Check large result sets, empty reports and special characters.
- Verify exports do not include data outside the caller's authorization.

## 5. UI, usability and compatibility
- Exercise desktop, tablet and mobile viewport sizes.
- Verify vertical scrolling in supported viewports.
- Verify sidebar scrolling is independent where applicable.
- Verify controls remain usable at browser zoom levels.
- Check labels, validation messages, keyboard navigation, focus and contrast.
- Verify tables, forms, dialogs and navigation do not overlap or clip.
- Check declared supported browsers, including Chromium-based browsers.

## 6. Security and access-control checks
- Test direct URL access to protected pages and handlers.
- Test role escalation and horizontal access to another customer's data.
- Check SQL injection resistance through user-controlled inputs.
- Check output encoding and stored/reflected XSS handling.
- Validate CSRF protections on state-changing operations.
- Validate file upload and download authorization.
- Check cookie Secure, HttpOnly and SameSite settings for the deployed environment.
- Ensure credentials, passwords, session identifiers and sensitive personal data are not exposed in logs or responses.
- Check errors do not disclose stack traces, connection strings or internal paths.
- Verify server-side validation; client-side validation alone is insufficient.

This is a test checklist, not a security certification or penetration-test report.

## 7. Database and integrity checks
- Verify records persist only after successful operations.
- Verify account balances and transaction history remain consistent.
- Check duplicate identifiers and duplicate transaction requests.
- Check foreign-key relationships and orphan records for key entities.
- Check rollback behaviour when multi-step operations fail.
- Verify audit records for privileged/business-critical actions where implemented.
- Use approved read-only queries in shared environments; do not alter production data during testing.

## 8. Regression and end-to-end scenarios
Conditional on feature availability:
1. Customer login → dashboard → own account → transactions → logout.
2. Branch manager login → account-opening workflow → document review → approval/rejection → status verification.
3. Authorized demo deposit → balance verification → transaction-history verification.
4. Authorized demo withdrawal → balance verification → transaction-history verification.
5. Unauthorized user attempts access to another customer's account/transactions.
6. Admin changes a role/permission → verify the affected user's access changes.

## 9. Test case recording template
| Field | Description |
|---|---|
| Test Case ID | Unique ID, e.g. NB-AUTH-001 |
| Module | Feature under test |
| Preconditions | Required user/data/state |
| Steps | Reproducible test steps |
| Expected Result | Required behaviour |
| Actual Result | Observed behaviour |
| Status | Pass / Fail / Blocked / Not Run / Not Applicable |
| Evidence | Screenshot, response, log or report |
| Defect ID | Linked issue/bug |
| Environment | URL, browser, build/version and date |

## 10. Entry and exit criteria
**Entry:** Test environment is available; scope and build are identified; test accounts/data are prepared; critical dependencies are accessible.

**Exit:** Planned tests have execution statuses; critical/high defects are fixed or explicitly accepted; regression is completed for fixes; evidence and residual risks are documented.

Do not call a release ready merely because this checklist exists. Critical authorization, customer-data isolation and ledger-integrity defects are release blockers.

## 11. Known limitations and reporting rules
- This document describes intended coverage based on the NexBank project scope.
- It does not certify that every listed module exists in the deployed build.
- It makes no claim about test execution, pass percentage, defect count or security assurance.
- Update this plan when routes, roles, business rules or implementation status change.

## 12. Environment
- Base URL: https://mynex.runasp.net
- Application: ASP.NET Web Forms
- Framework: .NET Framework 4.8.1
- Database: SQL Server
- Automation focus: Playwright (JavaScript/TypeScript)