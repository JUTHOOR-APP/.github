# Contribution policy - JUTHOOR-APP

This policy defines how changes are allowed to enter Juthoor repositories under the `JUTHOOR-APP` organization. It binds every account with write access.

Juthoor is Arabic-first, privacy-sensitive family history software. A merge that breaks access control or living-person masking is not a normal regression. Contribution rules exist to keep that class of mistake rare and reviewable.

Related: [`GOVERNANCE.md`](./GOVERNANCE.md), [`SECURITY.md`](./SECURITY.md), [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).

---

## 1. Standing

Write access exists only when all of the following are true:

1. Organization invitation accepted
2. 2FA enabled on the member’s GitHub account
3. [`GOVERNANCE.md`](./GOVERNANCE.md), [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md), and [`SECURITY.md`](./SECURITY.md) accepted as binding

Production secrets, verification documents, and living-person PII are forbidden in sample data, fixtures committed to git, screenshots in public issues, and chat pastes.

```mermaid
flowchart TD
  A[Invite accepted] --> B[2FA enabled]
  B --> C[Policies accepted]
  C --> D[Team-based write access]
  D --> E[Changes may enter private product repos]
```

---

## 2. Change path

```text
Issue → branch → pull request → review → merge → deploy
```

Organization controls:

1. Every change tracks a GitHub Issue.
2. Branches from `main` use `feat/`, `fix/`, `chore/`, `docs/`, or `security/` plus a short name.
3. Changes reach `main` only through a single-purpose pull request.
4. The pull request uses the organization template and links its issue.
5. Merge requires at least one review from another member.
6. Merge requires green required checks for that repository.
7. Changes in the sensitive list below require an explicit risk note in the pull request.

```mermaid
sequenceDiagram
  participant Issue
  participant Branch
  participant PR as Pull request
  participant Reviewer
  participant Main
  Issue->>Branch: work starts from tracked issue
  Branch->>PR: open pull request with risk notes
  PR->>Reviewer: review requested
  Reviewer->>PR: approve or request changes
  PR->>Main: merge when checks are green
```

---

## 3. Sensitive change list

Pull requests that touch any of the following are sensitive under organization policy:

- Authentication, sessions, admin/moderator authorization
- Tree membership roles and invite/approval flows
- Living-person flags, masking, field grants, consent flags
- Person attachments and identity verification storage
- Matching, privacy holds, admin review actions
- GEDCOM import validation and export masking
- Database migrations affecting RLS or personal data tables
- Email notification content that may include personal data
- Account deletion, archive, or soft-delete paths

Sensitive pull requests state the data classes at risk using the model in [`SECURITY.md`](./SECURITY.md). Self-merge on these paths is prohibited when another reviewer is available.

---

## 4. Pull request standard

A compliant pull request:

- Addresses one concern
- States why the change exists
- Names risk for auth, privacy, migrations, matching, verification, or GEDCOM when relevant
- Includes test plan steps that exercise the failure mode, not only the happy path
- Includes screenshots for UI changes
- Contains no `node_modules`, `.env`, keys, dumps, or real identity documents

For privacy-related fixes, the test plan includes at least one negative case (user or role that must **not** see the data).

---

## 5. Issues and Projects

- Bug issues include reproduce steps, expected result, actual result, environment, and whether private family data is involved
- Security defects use the `security` label and do not include exploit detail beyond what is needed for maintainers when the issue is visible to a wide member set
- Feature issues state the user problem before the approach
- Sprint status is maintained in GitHub Projects
- Unfinished sprint items move to the next iteration. Silent deletion of security or privacy items is a breach

---

## 6. Product engineering expectations

- Follow patterns already present in the target repository
- Preserve Arabic-first and right-to-left behavior
- Genealogy correctness and privacy outrank cosmetic refactors
- Do not rewrite published migration history
- Do not weaken row-level access “temporarily” to unblock a demo
- Do not add production service-role usage in client code
- Prefer synthetic fixtures over copied production trees

Matching, verification, and admin review features are trust surfaces. Convenience shortcuts that widen who can read a living record are treated as security regressions.

---

## 7. Local and staging hygiene

- Local development uses synthetic or anonymized data
- Staging does not hold real identity verification documents
- Production access for debugging is exceptional, time-bounded, and recorded
- GEDCOM test files used in the repo must be fictional

---

## 8. Security findings discovered during development

If work uncovers a vulnerability or privacy leak, handling follows [`SECURITY.md`](./SECURITY.md). A wide public issue is not the channel for an active living-person exposure.

---

## 9. Contact

Engineering questions: the relevant issue, or info@juthoor.app  
Security reports: info@juthoor.app with subject starting `SECURITY`
