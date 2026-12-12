# Organization policy - JUTHOOR-APP

This is the governing policy for the `JUTHOOR-APP` GitHub organization, the engineering home of جذور (Juthoor), the Palestinian Roots Platform.

Juthoor stores family trees, living-person details, identity verification materials, and community history. Organization decisions about access, repositories, and delivery are security and privacy decisions, not only project-management preferences.

This document states what the organization requires, what it forbids, and what breach looks like. It is binding on owners, members, and outside collaborators.

Related: [`SECURITY.md`](./SECURITY.md), [`CONTRIBUTING.md`](./CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md), [`SUPPORT.md`](./SUPPORT.md).

---

## 1. Purpose and asset boundary

`JUTHOOR-APP` is the only GitHub organization recognized as the official home for Juthoor product source code, issues, projects, and engineering templates under this initiative.

Product repositories that live only under a personal GitHub account are outside this policy and are not treated as organization assets. Continuity of the product cannot depend on one person’s personal namespace.

Organization billing and contact identity: `info@juthoor.app`.

```mermaid
flowchart TD
  P[Juthoor product] --> O[JUTHOOR-APP]
  O --> R[Private application repositories]
  O --> I[Issues and sprint boards]
  O --> S[Security and governance policies]
  O --> T[Teams and access]
  X[Personal account product repos] --> Y[Outside organization assets]
```

---

## 2. Authority model

| Role | Standing | Authority |
| --- | --- | --- |
| Owner | Co-founders and designated stewards | Billing, membership, repository lifecycle, organization settings, organization secrets, security incident authority |
| Member | Staff and trusted collaborators | Access only through teams and repository permissions |
| Outside collaborator | Temporary, single repository | No organization-wide standing |

### Ownership enforcement

- Minimum active owners: **two**
- Sole ownership: **policy breach**
- Owner privileges end when the person’s relationship with the project ends
- Owner actions that expose Class A/B data (see [`SECURITY.md`](./SECURITY.md)) are still security incidents

### Membership enforcement

- One personal GitHub account per person. Shared logins: prohibited
- Write access without 2FA: prohibited
- Unused invitations expire after 7 days under organization control
- Access is reviewed when role changes (engineer leaves product work, contractor ends, advisor becomes inactive)

```mermaid
flowchart LR
  O[Owners] --> Org[JUTHOOR-APP]
  M[Members via teams] --> Org
  X[Outside collaborator] --> OneRepo[Single private repo]
  Org --> Audit[Membership and secret review on offboarding]
```

---

## 3. Teams

Write access is issued through organization teams. Standing outside-collaborator write grants are outside normal practice except fixed-term contractor work with an end date recorded by an owner.

| Team | Access under policy |
| --- | --- |
| `owners` | Organization owners |
| `core` | Write on product repositories |
| `design` | Write or triage on product and documentation repositories |
| `readonly` | Read-only for advisors who need visibility without change rights |

Admin and moderator powers inside the Juthoor product are separate from GitHub team membership. Product admin flags are governed by application controls and [`SECURITY.md`](./SECURITY.md). GitHub ownership does not automatically justify casual browsing of production family data.

---

## 4. Repositories

### Classification

| Kind | Visibility | Notes |
| --- | --- | --- |
| Application / API / database migrations | Private by default | Holds product logic and access rules |
| Organization `.github` defaults | Public templates allowed | Must not contain secrets or real user data |
| Intentionally public tooling/docs | Public only with owner approval | No production credentials, no living-person samples |

### Hard rules

- Default branch name: `main`
- Source of truth is the organization repository, not a personal fork
- Secrets, `.env` files, service-role keys, production dumps, verification documents, and living-person PII samples are forbidden in git history
- Repository visibility changes require owner approval
- Deletion of a product repository requires owner approval and a recorded reason

### Merge enforcement

- Changes to `main` enter only through pull requests
- Merge requires at least one review from another member
- Force-push to `main` is prohibited
- Self-merge is prohibited on security, authentication, authorization, privacy/masking, verification storage, matching, GEDCOM import/export, and database migration changes when another reviewer is available

When the organization is on GitHub Team (or higher), these controls are locked with branch protection and required reviewers. On Free plan, the policy still binds people even when the tool cannot fully enforce it.

```mermaid
flowchart TD
  I[Tracked issue] --> B[Branch from main]
  B --> PR[Pull request]
  PR --> RV[Review]
  RV --> Sens{Touches identity privacy auth matching GEDCOM migrations?}
  Sens -->|yes| RV2[Second reviewer required when available]
  Sens -->|no| CH[Required checks]
  RV2 --> CH
  CH --> M[Merge to main]
```

---

## 5. Delivery and backlog

- Work items exist as GitHub Issues
- Sprint and Kanban state exist in GitHub Projects
- Issues carry a type label: `bug`, `feature`, `chore`, `security`, or `docs`
- Privacy and security work uses `security` and is not silently downgraded to cosmetic chores
- In-progress work has an assignee
- Fixes close through linked references (`Fixes #123`)
- Unfinished sprint items move forward. Quiet deletion of security work is a breach

Design-document chapters may be tracked as epics or labels. That mapping does not override security priority when living-person exposure is involved.

---

## 6. Secrets, vendors, and environments

Production secrets exist only in GitHub Actions secrets, environment secrets, or the approved secret manager. Secrets in git are a Critical handling failure under [`SECURITY.md`](./SECURITY.md).

Vendors that process Juthoor data (database/auth/storage, hosting, email) are in scope for organization security decisions. New vendors that receive Class A/B data need owner approval before production use.

| Environment | Allowed data |
| --- | --- |
| Local | Synthetic or anonymized |
| Staging | Non-production, scrubbed preferred |
| Production | Real user and family data under least privilege |

Offboarding rotates credentials the same day.

---

## 7. Privacy duty inside the organization

Genealogy and living-person data are confidential organization assets. Unredacted real user trees, identity documents, or living contact fields in tickets, screenshots, or chat without necessity and approval are a policy breach and a security incident.

Application privacy behavior (tree roles, living-person masking, field grants, verification storage, match visibility) is part of product correctness. Regressions there are security defects, not only product bugs.

---

## 8. Conduct and misuse

[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) binds every account with organization access. Harassment, hate, or misuse of community or family data ends access immediately. Using engineering access to browse families without a work reason is misuse under this policy and under [`SECURITY.md`](./SECURITY.md).

---

## 9. Incident authority

Organization owners hold authority for security incident declaration, containment decisions, credential rotation orders, and user notification decisions as described in [`SECURITY.md`](./SECURITY.md). During an active Critical incident, feature release work yields to containment.

---

## 10. Amendments

This policy changes only by owner-approved pull request. Material amendments are announced to members.

Engineering workflow detail: [`CONTRIBUTING.md`](./CONTRIBUTING.md).  
Security reporting and incident detail: [`SECURITY.md`](./SECURITY.md).

Contact: info@juthoor.app  
Website: https://juthoor.app
