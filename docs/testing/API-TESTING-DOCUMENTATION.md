# NexBank API Testing Documentation

**Application:** NexBank  
**Base URL:** https://mynex.runasp.net  
**API style:** ASP.NET HTTP handlers (.ashx), JSON  
**Document status:** Test plan. Verify endpoint contracts against current source/deployment before treating examples as executable specifications.

## 1. Purpose
Define repeatable API testing using Postman and Playwright APIRequestContext. Validate endpoint contracts, authentication/session behaviour, authorization, input validation, data integrity and error handling.

## 2. Authentication model
The API design described for NexBank uses an ASP.NET session-cookie model. Do not assume Bearer-token authentication.
- Login is performed through the API login handler.
- Authenticated user state is maintained in the ASP.NET session.
- Postman must retain and send the session cookie received during login.
- Playwright should reuse the same APIRequestContext for login and subsequent protected requests so its cookie jar is retained.
- Logout should invalidate the relevant authenticated session.

Reconfirm this model against the current code and deployed build if authentication implementation changes.

## 3. Known endpoint inventory
The following routes were identified in the project work. Confirm route, method, DTO, response schema and access policy in source/deployment before treating them as a verified API contract.

| Endpoint | Method | Purpose | Expected access |
|---|---|---|---|
| /API/Auth/Login.ashx | POST | Authenticate user | Public |
| /API/Auth/Logout.ashx | POST | End authenticated session | Authenticated |
| /API/Auth/ChangePassword.ashx | POST | Change password | Authenticated |
| /API/Accounts/GetMyAccounts.ashx | GET | Retrieve current user's accounts | Authenticated |
| /API/Accounts/GetAccount.ashx?id={id} | GET | Retrieve account details | Authenticated; ownership/role checked |
| /API/Accounts/GetTransactions.ashx?accountId={id}&maxRows=50 | GET | Retrieve account transactions | Authenticated; ownership/role checked |
| /API/Transactions/Deposit.ashx | POST | Demo deposit operation | Authenticated; role/business rules checked |
| /API/Transactions/Withdraw.ashx | POST | Demo withdrawal operation | Authenticated; role/business rules checked |
| /API/Branches/GetBranches.ashx | GET | Retrieve active branch listing | Public |

Do not infer request-body property names from endpoint names. Inspect handler DTOs and BLL method signatures before writing request examples.

## 4. Postman setup
Create a collection named **NexBank API** and an environment named **NexBank - Hosted**.

| Variable | Initial value |
|---|---|
| baseUrl | https://mynex.runasp.net |

Use `{{baseUrl}}` in request URLs. Suggested collection folders: Authentication, Accounts, Transactions, Branches, Negative and Authorization Tests.

Enable Postman's cookie handling and verify the ASP.NET session cookie is retained after login. Do not put session identifiers in shared environments, source control, screenshots or public logs.

## 5. Postman test coverage

### 5.1 Login
- Valid credentials: verify success response and authenticated session cookie.
- Invalid credentials: verify failure status/body without disclosing unnecessary account-existence information.
- Missing fields and malformed JSON: verify validation response.
- Repeated invalid attempts: verify configured throttling/lockout policy, if implemented.
- Verify protected endpoints work in the same cookie session after successful login.

### 5.2 Logout
- Call logout in an authenticated session.
- Verify the documented success response.
- Call a protected endpoint afterward and verify access is denied.
- Verify repeated logout requests follow a defined and safe contract.

### 5.3 Change password
- Verify current password, new password and confirmation rules using the actual DTO.
- Verify incorrect current password is rejected.
- Verify password policy and same-as-current rules.
- After successful change, verify old password fails and new password works.
- Ensure password/hash material is never returned.

### 5.4 Accounts
- Verify current user's account list.
- Verify account details for an authorized account.
- Attempt access to another customer's account identifier.
- Test missing, malformed, unknown and inactive account IDs.
- Verify pagination/count semantics if supported.
- Verify only caller-authorized fields are returned.

### 5.5 Transactions
- Verify transaction list for an authorized account.
- Test invalid account identifier and invalid/boundary row limits.
- Verify unauthorized account access is denied.
- For demo deposit/withdrawal, use designated test data only.
- Test invalid, zero, negative, malformed and excessive amounts.
- Verify insufficient-balance withdrawal is rejected.
- Retry the same operation and check duplicate protection/idempotency behaviour.
- Verify balances and transaction history remain consistent after success/failure.

### 5.6 Branch listing
GET `{{baseUrl}}/API/Branches/GetBranches.ashx`

Checks to apply if they match the deployed response contract:
- HTTP success status.
- Valid JSON response.
- `Success` is true on success.
- `Data.Branches` is an array and `Data.Count` equals the returned collection length.
- Each branch contains the expected public fields.
- Inactive branches are excluded if the endpoint contract specifies active-only results.
- Empty-list and database-error behaviour are handled safely.

### 5.7 Method and payload validation
- Send unsupported HTTP methods to each handler.
- Send invalid content type, empty body, malformed JSON and missing required properties.
- Test invalid query string values and URL encoding.
- Verify consistent error response shape and appropriate HTTP status codes.
- Verify server exceptions do not expose stack traces, secrets or database details.

## 6. Security and authorization coverage
- Call protected endpoints without logging in.
- Call protected endpoints after logout/session expiry.
- Attempt cross-customer account and transaction access.
- Attempt privileged operations with a lower-privilege role.
- Check SQL injection strings in query/body fields.
- Check XSS payload handling in reflected or persisted text fields.
- Verify session/credential values do not appear in response bodies or logs.
- Verify CORS is not overly permissive for credentialed requests.
- Verify TLS is used by the hosted environment.

Judge authorization using both HTTP status and response content. A 403 alone is not enough if unauthorized data is still leaked.

## 7. Playwright API automation (JavaScript)
Suggested structure:

```text
tests/
  api/
    auth.spec.js
    branches.spec.js
    accounts.spec.js
    transactions.spec.js
    security.spec.js
playwright.config.js
.env
package.json
```

Install:

```bash
npm init -y
npm install --save-dev @playwright/test dotenv
npx playwright install
```

Example environment file (use dedicated test credentials and do not commit this file):

```env
BASE_URL=https://mynex.runasp.net
TEST_USERNAME=replace_with_test_user
TEST_PASSWORD=replace_with_test_password
```

Add `.env` to `.gitignore`. Use repository/CI secrets for automation credentials.

### 7.1 Example configuration
```javascript
// playwright.config.js
require('dotenv').config();
const { defineConfig } = require('@playwright/test');

module.exports = defineConfig({
  testDir: './tests/api',
  timeout: 30_000,
  retries: 1,
  reporter: [['list'], ['html', { outputFolder: 'playwright-report', open: 'never' }]],
  use: {
    baseURL: process.env.BASE_URL || 'https://mynex.runasp.net',
    extraHTTPHeaders: { Accept: 'application/json' }
  }
});
```

### 7.2 Example public branch endpoint test
```javascript
// tests/api/branches.spec.js
const { test, expect } = require('@playwright/test');

test('GET branches returns a valid response', async ({ request }) => {
  const response = await request.get('/API/Branches/GetBranches.ashx');
  expect(response.status()).toBe(200);
  const body = await response.json();
  expect(body.Success).toBe(true);
  expect(Array.isArray(body.Data.Branches)).toBe(true);
  expect(body.Data.Count).toBe(body.Data.Branches.length);
});
```

This sample assumes the hosted handler returns `Success`, `Data.Branches` and `Data.Count`. Adjust the assertions to the actual response if it differs.

### 7.3 Session handling for authenticated API tests
Reuse one APIRequestContext for login and subsequent protected calls. Do not create an isolated request context between login and the protected request.

Illustrative pattern — replace the login payload and assertions with the exact Login DTO and response contract from `Login.ashx.cs`:

```javascript
const { test, expect, request } = require('@playwright/test');

test('authenticated session can access protected endpoint', async () => {
  const api = await request.newContext({
    baseURL: process.env.BASE_URL || 'https://mynex.runasp.net',
    extraHTTPHeaders: { Accept: 'application/json' }
  });

  try {
    // Insert the exact Login DTO fields from the handler source.
    const loginResponse = await api.post('/API/Auth/Login.ashx', {
      data: { /* replace with verified login DTO */ }
    });
    expect(loginResponse.ok()).toBeTruthy();

    const accountsResponse = await api.get('/API/Accounts/GetMyAccounts.ashx');
    // Tighten to the exact expected success code and response schema once verified.
    expect(accountsResponse.ok()).toBeTruthy();
  } finally {
    await api.dispose();
  }
});
```

The login body is intentionally a placeholder, not a working request contract. Inspect the actual DTO and replace it before running. Avoid permissive status assertions in release-gate tests.

## 8. Running tests and reports
```bash
npx playwright test
npx playwright show-report
```

Do not publish reports containing credentials, cookies, session IDs, customer data, account numbers or other sensitive values. Configure redaction before uploading CI artifacts.

## 9. Execution and defect tracking
For each test record the test ID and endpoint, method, sanitized request, environment, expected/actual status, sanitized response summary, status (Pass/Fail/Blocked/Not Run), defect reference, evidence, build/deployment version and execution date.

Use dedicated non-production/demo accounts. Never execute deposit/withdrawal tests against real accounts.

## 10. Known limitations
- Endpoint inventory and session-authentication details reflect NexBank project information available when this plan was prepared.
- Exact DTOs, response schemas, status codes and role matrix must be verified from current source code.
- Branch endpoint response checks are conditional on the deployed response shape described above.
- Listing an endpoint does not certify it as working or passing.
- No live API execution result is claimed in this document.

## 11. Environment
- Base URL: https://mynex.runasp.net
- Framework: ASP.NET Web Forms / .NET Framework 4.8.1
- API handlers: `.ashx`
- Authentication: ASP.NET session cookie (verify against current deployment)
- Tools: Postman, Playwright Test (JavaScript), GitHub Actions (optional)