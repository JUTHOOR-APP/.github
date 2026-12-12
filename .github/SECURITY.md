# Security policy - JUTHOOR-APP

This is the organization security policy for جذور (Juthoor), the Palestinian Roots Platform operated under the `JUTHOOR-APP` GitHub organization.

Juthoor is not a normal content site. It holds family history, living-person details, identity documents, and community trust. A security failure here can expose private lives across Palestine and the diaspora. This policy exists because of that risk.

This file covers vulnerability reporting, data classes, staff handling rules, incident response, and the minimum security bar for repositories and environments under this organization.

Related documents: [`GOVERNANCE.md`](./GOVERNANCE.md), [`CONTRIBUTING.md`](./CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md), [`SUPPORT.md`](./SUPPORT.md). Product-facing privacy text for end users lives in the application legal pages. This file is the internal and reporter-facing security policy for the organization.

---

## 1. Scope

### In scope

- Web application, APIs, and admin surfaces under this organization
- Authentication and session handling (including Supabase Auth integration)
- Authorization and database access controls (including row-level access on trees, persons, matches, verification materials)
- Private genealogy data, living-person fields, contact details, displacement identifiers, and attached documents
- Identity verification uploads and staff review flows
- Matching and admin review queues that can link or expose person records
- GEDCOM import and export paths
- Secrets in repositories, CI, hosting, database, storage, and email systems
- Staging and production environments used for Juthoor
- Vendor systems that process Juthoor data on behalf of the organization (database, auth, storage, email, hosting)

### Out of scope

- Attacks that require physical theft of an unlocked personal device already logged in, unless the report shows an organization control failure that made that outcome worse
- Social engineering against random individuals with no product or organization link
- Issues only in upstream open-source projects with no practical impact on Juthoor deployments, unless we ship a vulnerable configuration

```mermaid
flowchart TD
  R[Security report] --> S{In scope for Juthoor?}
  S -->|no| O[Outside policy response]
  S -->|yes| T[Triage by severity and data class]
  T --> C[Contain]
  T --> F[Fix]
  T --> N{Living person or identity data at risk?}
  N -->|yes| U[User and stakeholder notification path]
  N -->|no| L[Internal record and close]
  U --> L
```

---

## 2. Data classes this product carries

Security severity is judged against these classes. Higher class means higher duty of care.

| Class | Examples in Juthoor | Handling baseline |
| --- | --- | --- |
| **A - Identity proof** | Passport, national ID, refugee card, verification uploads in private storage | Staff access logged. No screenshots into tickets. No local permanent copies. |
| **B - Living person sensitive** | Contact email/phone, displacement identifiers (including UNRWA-related numbers), living birth details where masked, optional living profile fields under consent | Access only through product permissions. Export and support workflows redact by default. |
| **C - Genealogy structure** | Persons, families, events, places links, tree membership, GEDCOM payloads | Tree access roles enforced. Public leakage of private trees is a major incident. |
| **D - Matching and review** | Match candidates, scores, admin review notes, privacy holds | Admin/moderator surfaces only where designed. No bulk dump into chat. |
| **E - Account and ops** | Auth accounts, admin/moderator flags, access logs, email outbox metadata | Least privilege. Admin self-elevation is forbidden by product design and by this policy. |
| **F - Public reference** | Public village/place reference data intended for shared use | Still no silent change without review. Lower confidentiality, still integrity-sensitive. |

Living person status in the product is treated as sensitive even when a record looks “mostly public.” If the system marks a person as living, or cannot prove death under product rules, Class B protections apply until shown otherwise.

---

## 3. Vulnerability reporting channel

### How to report

Email **info@juthoor.app** with subject line starting `SECURITY`.

Include:

1. Summary of the issue
2. Affected URL, repository, environment, or component
3. Step-by-step reproduction, or a harmless proof
4. Data class affected (A to F above), if known
5. Impact in plain language (who could see what)
6. Whether living-person or identity documents are involved
7. Fix idea, if you have one
8. Your contact details and whether you want public credit later

Do not attach real passports, family trees of real users, or bulk exports “for convenience.” Redact. Use the minimum proof that shows the bug.

### Acknowledgement targets

| Severity (section 4) | Acknowledgement target | First containment target |
| --- | --- | --- |
| Critical | 1 business day | Same day once confirmed |
| High | 2 business days | 3 business days |
| Medium | 5 business days | Next release window after fix is ready |
| Low | 10 business days | Backlog with recorded rationale |

These are organization targets, not a public SLA contract. If a report involves Class A or Class B data, triage starts as Critical or High until proven otherwise.

### Safe harbor

If you research in good faith, stay inside this policy, avoid privacy damage beyond what is needed to prove the issue, and give the organization a reasonable chance to fix before public detail, the organization will not pursue legal action over that research. Extortion, data dumping, or reckless access voids that position.

---

## 4. Severity model

| Severity | Meaning for Juthoor |
| --- | --- |
| **Critical** | Unauthenticated or low-privilege path to Class A/B data, auth bypass into admin, cross-tree mass read, secret leak that unlocks production data, or ransomware/destructive control of production |
| **High** | Broken access control on a private tree or living-person fields, verification document exposure to the wrong role, GEDCOM export leaking living data to non-owners, privilege escalation to moderator/admin |
| **Medium** | Limited information disclosure, CSRF on sensitive state change with constraints, insecure defaults that need chaining, serious staging leak of sanitized-but-real shapes |
| **Low** | Hardening gaps, low-impact injection in non-sensitive fields, missing security headers without proven exploit path |

```mermaid
flowchart TD
  A[Finding] --> B{Class A or B data exposed?}
  B -->|yes| C[Critical or High]
  B -->|no| D{Auth bypass or admin reach?}
  D -->|yes| C
  D -->|no| E{Private tree or match data exposed?}
  E -->|yes| H[High or Medium]
  E -->|no| L[Medium or Low]
```

---

## 5. What reports the organization wants

- Auth bypass, session fixation, privilege escalation, admin/moderator self-elevation
- Broken tree membership checks, collaborator/read-only confusion, IDOR on person or attachment IDs
- Row-level access failures that cross trees or users
- Living-person masking failures in search, export, or shared views
- Verification document leakage from storage paths or signed URLs
- GEDCOM import bombs, export over-disclosure, path traversal in uploads
- Matching queue leaks, bulk exfiltration, unsafe auto-merge assumptions
- Secret exposure in git, CI logs, browser bundles, or misconfigured buckets
- Injection (SQL, XSS, template, command) on sensitive actions
- SSRF, RCE, or supply-chain compromise affecting deployment

---

## 6. Staff and contractor handling rules

These rules bind anyone with organization, database, storage, or admin-panel access.

1. Production Class A/B data is not copied onto personal laptops for convenience.
2. Screenshots of identity documents or living contact fields do not enter GitHub issues, chat, or email threads unless redacted and necessary for an active incident.
3. Support and engineering use staging or synthetic data when possible.
4. Staff access to verification documents and sensitive person surfaces must go through product paths that can be logged.
5. Export of private trees for debugging needs owner approval from the organization and a recorded reason.
6. Matching review decisions are product work, not casual browsing of families.
7. Credentials are personal. Shared admin logins are a breach of [`GOVERNANCE.md`](./GOVERNANCE.md).
8. When access ends, keys and seats are revoked the same day.

Breach of these handling rules is a security incident even if no external attacker was involved.

---

## 7. Environments and secrets

| Environment | Data expectation | Rule |
| --- | --- | --- |
| Local | Synthetic or anonymized | No production database dumps in git or chat |
| Staging | Non-production, preferably scrubbed | Production identity documents forbidden |
| Production | Real user and family data | Least privilege, change through review, monitored access |

Secrets live in GitHub Actions secrets, environment secrets, or the approved secret manager. Secrets in git are a Critical handling failure. Rotation happens the same day for any exposure, and on every offboarding.

CI must not print secrets. Browser bundles must not embed service-role keys. Service-role and admin credentials never ship to clients.

---

## 8. Product-specific control expectations

The organization treats the following as security-sensitive surfaces that need review when changed:

- Tree membership and role checks (`owner`, `collaborator`, `read_only`)
- Living-person flags, masking, and field grants
- Person attachment and verification storage policies
- Admin and moderator authorization
- Match visibility and review actions
- GEDCOM import size/validation and export masking
- Account deletion / archive paths
- Email outbox and notification content that might carry personal data

Pull requests that touch these areas follow the merge controls in [`GOVERNANCE.md`](./GOVERNANCE.md) and [`CONTRIBUTING.md`](./CONTRIBUTING.md). Self-merge on these paths is prohibited when another reviewer is available.

---

## 9. Incident response

```mermaid
flowchart LR
  D[Detect] --> C[Contain]
  C --> A[Assess data class and blast radius]
  A --> E[Eradicate cause]
  E --> R[Recover service]
  R --> N[Notify if required]
  N --> P[Post-incident record]
```

### Detect

Sources include vulnerability reports, staff discovery, anomaly in access logs, vendor alerts, user complaints about wrong data visible, and CI/secret scanning hits.

### Contain

Revoke compromised credentials. Disable broken endpoints or feature flags when needed. Freeze risky matching or export paths if they are the leak channel. Preserve logs.

### Assess

Identify data classes touched, number of users/trees affected, whether identity documents were accessible, and whether the path still works.

### Eradicate and recover

Patch, confirm with regression checks on the sensitive path, rotate keys, restore service only when the leak path is closed.

### Notify

If Class A or Class B data was reasonably exposed to unauthorized parties, organization owners decide notification to affected users and any required external notice. Notification content stays factual. Fear marketing is not used.

### Post-incident

Owners keep an internal record: timeline, root cause, data classes, what changed, what remains open. Material incidents produce follow-up engineering work tracked in GitHub Issues.

---

## 10. Coordinated disclosure

The organization prefers coordinated disclosure. Public write-ups wait until a fix is released or a documented mitigation is in place, unless an owner agrees otherwise in writing. Credit is offered after fix when the reporter wants it.

---

## 11. Organization response commitments

- Reports are handled as confidential
- Good-faith research under this policy is not met with legal threats from the organization
- Severity is triaged against the data classes above
- Fixes for Critical/High living-person exposure take priority over feature work
- Exposed credentials are rotated the same day
- Users are notified when impact is real

---

## 12. Contact

Security reports: **info@juthoor.app** (subject starts with `SECURITY`)  
Organization policies: this repository  
Product site: https://juthoor.app
