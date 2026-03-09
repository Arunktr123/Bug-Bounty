# Professional Bug Report Template

Use this template when submitting a vulnerability to Zoho's Bug Bounty portal.
Replace every `[placeholder]` with your actual findings.

---

## Template

---

### Title

```
[Vulnerability type] in [Product/Feature] allows [impact]
```

**Examples**:
- `IDOR in Zoho CRM Leads API allows cross-account data access`
- `Stored XSS in Zoho Desk ticket comments enables session hijacking`
- `CSRF on Zoho Accounts email-change endpoint allows account takeover`

---

### Product

```
[Zoho product name, e.g., Zoho CRM / Zoho Desk / Zoho WorkDrive]
```

---

### Environment

```
- OS: Ubuntu [version]
- Browser: Brave [version] / Firefox [version]
- Testing tool: Burp Suite Community [version]
- Account type: Free trial / Paid — both accounts owned by the reporter
```

---

### CVSS Score

Use the [CVSS v3.1 Calculator](https://www.first.org/cvss/calculator/3.1) to
calculate a precise score. The table below maps each metric to the common choices
for the vulnerability types covered in [vulnerabilities.md](vulnerabilities.md).

#### CVSS v3.1 Metric Guidance

| Metric | IDOR / BOLA | Stored XSS | CSRF | Sensitive Data Exposure |
|---|---|---|---|---|
| **Attack Vector** | Network (N) | Network (N) | Network (N) | Network (N) |
| **Attack Complexity** | Low (L) | Low (L) | Low (L) | Low (L) |
| **Privileges Required** | Low (L) — attacker needs an account | None (N) — victim just views a page | None (N) | None (N) if unauthenticated; Low (L) if authenticated |
| **User Interaction** | None (N) | Required (R) — victim must view the page | Required (R) — victim must visit PoC URL | None (N) |
| **Scope** | Unchanged (U) | Changed (C) — JS runs in victim's browser | Unchanged (U) | Unchanged (U) |
| **Confidentiality Impact** | High (H) if data is fully readable | Low (L)–High (H) depending on data | Low (L)–High (H) depending on action | High (H) |
| **Integrity Impact** | High (H) if data can be modified | Low (L)–High (H) | High (H) | None (N) |
| **Availability Impact** | None (N) | None (N) | None (N) | None (N) |

**Resulting score ranges** (approximate, verify with calculator):
- IDOR with full read/write: **7.1–8.8 High**
- Stored XSS with session hijacking: **8.0–9.0 High/Critical**
- CSRF on sensitive action: **6.5–8.0 High**
- Unauthenticated file access: **7.5 High**

---

### OWASP Category

Select the most applicable category from the
[OWASP Top 10 (2021)](https://owasp.org/www-project-top-ten/):

| Vulnerability | OWASP 2021 Category |
|---|---|
| IDOR / BOLA | **A01:2021 — Broken Access Control** |
| Stored / Reflected XSS | **A03:2021 — Injection** |
| CSRF | **A01:2021 — Broken Access Control** |
| Sensitive Data Exposure (unauth file access) | **A02:2021 — Cryptographic Failures** or **A01:2021 — Broken Access Control** |

Also reference the **OWASP API Security Top 10** for API findings:
- BOLA → **API1:2023 — Broken Object Level Authorization**

---

### Severity (your assessment)

```
[ ] Critical  — Authentication bypass, remote code execution, mass data exposure
[ ] High      — Cross-account data access, stored XSS with session hijacking
[ ] Medium    — CSRF on state-changing action, limited IDOR
[ ] Low       — Information disclosure with minimal impact
```

---

### Description

```
A [vulnerability type] vulnerability exists in [product] at [endpoint/feature].
An attacker with [level of access — e.g., a valid free account] can [perform
action — e.g., access another user's private contact records] by [brief mechanism
— e.g., substituting the victim's record ID in the API request].

This is possible because the server does not verify that the authenticated user is
the owner of the requested resource before returning its contents.
```

---

### Affected URL / Endpoint

```
[Full URL or API endpoint]

Example:
  GET https://www.zohoapis.com/crm/v3/Leads/{record_id}
  POST https://accounts.zoho.com/home/changeemail
```

---

### Steps to Reproduce

Write clear, numbered steps that a Zoho engineer can follow exactly.

```
1. Create two free Zoho accounts: AccountA@example.com and AccountB@example.com.
2. Log in as AccountA. Create a [resource type] with the following test data: [data].
3. Note the resource ID from the URL or API response: [ID].
4. Log out of AccountA. Log in as AccountB.
5. Send the following HTTP request (using Burp Suite Repeater or curl) with
   AccountB's session but AccountA's resource ID:

   GET /crm/v3/Leads/[AccountA_ID] HTTP/1.1
   Host: www.zohoapis.com
   Authorization: Zoho-oauthtoken [AccountB_token]

6. Observe that the response returns AccountA's private data.
```

---

### Proof of Concept

Provide **all** of the following:

#### HTTP Request (redact passwords; keep tokens/cookies as `[REDACTED]` if sensitive)

```
GET /crm/v3/Leads/1234567890 HTTP/1.1
Host: www.zohoapis.com
Authorization: Zoho-oauthtoken [AccountB_TOKEN_REDACTED]
Accept: application/json
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "data": [
    {
      "id": "1234567890",
      "Email": "accounta_private@example.com",
      "First_Name": "AccountA",
      ...
    }
  ]
}
```

#### Screenshots

- Screenshot 1: AccountA creating the resource (shows ownership).
- Screenshot 2: Burp Repeater / curl request using AccountB's credentials.
- Screenshot 3: Response showing AccountA's data (proves cross-account access).

---

### Impact

```
An authenticated attacker with a low-privileged account can [read/modify/delete]
any [resource type] belonging to any other user by enumerating or guessing the
object ID. This exposes [type of data — e.g., customer names, email addresses,
deal values] and violates data confidentiality / integrity.

In a real-world scenario, an attacker could silently harvest all customer records
from competing organisations stored on the same Zoho instance.
```

---

### Suggested Fix

```
Implement server-side ownership checks on every API endpoint that returns or
modifies a resource identified by an ID:

  1. After authenticating the user, verify that the requested object ID belongs
     to the authenticated user's account (or organisation) before returning data.
  2. Return HTTP 403 Forbidden — not 404 — for any authorisation failure to
     prevent information leakage.
  3. For file downloads, generate short-lived, signed URLs tied to the requesting
     user's session rather than permanent, guessable URLs.
  4. For CSRF: generate a unique, unpredictable CSRF token per session and
     validate it on every state-changing request.
```

---

## Complete Filled-In Example (IDOR in Zoho CRM)

---

**Title**: IDOR in Zoho CRM v3 Leads API allows authenticated cross-account
data access

**Product**: Zoho CRM

**Environment**:
- Ubuntu 22.04, Brave 1.62, Burp Suite Community 2023.10
- Two free Zoho CRM trial accounts owned by the reporter

**CVSS v3.1 Score**: 8.1 (High)
`AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N`

**OWASP Category**: A01:2021 — Broken Access Control;
API1:2023 — Broken Object Level Authorization

**Severity**: High

**Description**:
The Zoho CRM REST API endpoint `GET /crm/v3/Leads/{id}` does not verify that the
requesting user owns the lead with the given ID. A valid API token from any free
CRM account can retrieve lead records belonging to a different organisation.

**Affected Endpoint**: `GET https://www.zohoapis.com/crm/v3/Leads/{id}`

**Steps to Reproduce**:
1. Register AccountA and AccountB as separate free Zoho CRM trials.
2. Log in as AccountA, create a Lead named "Test Lead A".
3. Call `GET /crm/v3/Leads` with AccountA's OAuth token to retrieve the Lead ID
   (e.g., `4539264000000509001`).
4. Generate an OAuth token for AccountB using the Zoho Developer Console.
5. Send:
   ```
   GET /crm/v3/Leads/4539264000000509001 HTTP/1.1
   Host: www.zohoapis.com
   Authorization: Zoho-oauthtoken [AccountB_TOKEN_REDACTED]
   ```
6. Response: `200 OK` with "Test Lead A"'s full record.

**Impact**: Any authenticated Zoho CRM user can read (and potentially modify) any
lead record across all organisations by iterating over numeric IDs.

**Suggested Fix**: Add a server-side ownership check: confirm that the requested
Lead ID belongs to the authenticated user's CRM organisation before returning data.
Return `403 Forbidden` otherwise.

---

*Keep all copies of request/response data and screenshots. Zoho may ask for
additional evidence during their 3-day review period.*
