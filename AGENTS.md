# AGENTS.md — JUTHOOR-APP organization instructions for AI tools

**Canonical location:** `JUTHOOR-APP/.github`  
**Product:** جذور (Juthoor) — Palestinian Roots Platform — https://juthoor.app  
**Audience:** every AI coding agent, chat model, or automation that edits Juthoor code or documentation

This file is binding organization instruction for AI tools used by members of `JUTHOOR-APP`. Read this file first. Then read the linked policies. Do not invent process that contradicts them.

---

## 0. Mandatory first steps (before any other work)

1. Confirm which repository is in scope (`juthoor`, `Juthoor-Docs`, `.github`, or another org repo).
2. Read this `AGENTS.md` end to end.
3. Read the organization policies in this repo (or the copies linked below):
   - [`GOVERNANCE.md`](./GOVERNANCE.md)
   - [`CONTRIBUTING.md`](./CONTRIBUTING.md)
   - [`SECURITY.md`](./SECURITY.md)
   - [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)
   - [`SUPPORT.md`](./SUPPORT.md)
4. If the task is product requirements, vision, data rules, or open decisions, open **`JUTHOOR-APP/Juthoor-Docs`** and treat that set as the requirements source of truth.
5. If the task is application code, open **`JUTHOOR-APP/juthoor`**.
6. Only after the above, start the requested work.

If a member says “use our `.github` rules first,” this file and the policies above are what that means.

---

## 1. What Juthoor is (do not invent a different product)

Juthoor documents Palestinian families inside Palestine and across the diaspora. Individual family trees are **linked, not silently merged**. The product is Arabic-first, privacy-sensitive, and not a normal social app.

Security and privacy failures can expose living people, identity documents, and displacement history. Treat that as first-class risk on every change.

Public site: https://juthoor.app  
Org contact: info@juthoor.app

---

## 2. Repository map

| Repository | Purpose | AI default |
| --- | --- | --- |
| `JUTHOOR-APP/.github` | Org profile, policies, templates, this `AGENTS.md` / `CLAUDE.md` | Change only when updating org standards |
| `JUTHOOR-APP/juthoor` | Application code (Next.js, Supabase, GEDCOM, matching, UI) | Code, tests, migrations, app docs under `docs/` |
| `JUTHOOR-APP/Juthoor-Docs` | v10-draft requirements / decisions document set | Requirements, glossary, open decisions. Do not invent MVP scope |

Do not move product requirements ownership into random README prose when `Juthoor-Docs` already owns that topic.

---

## 3. Binding policies (summary — full text wins)

### 3.1 Governance

- Product repositories belong to the organization, not personal accounts.
- Write access goes through teams and org membership practice.
- Changes to `main` go through pull requests.
- At least one review from another member before merge when another reviewer is available.
- Force-push to `main` is prohibited.
- Self-merge on security, auth, privacy/masking, verification, matching, GEDCOM, or migrations is prohibited when another reviewer is available.
- On Free plan, GitHub may not enforce branch protection on private repos. The policy still binds people and agents.

### 3.2 Security and privacy

Follow [`SECURITY.md`](./SECURITY.md) data classes:

| Class | Examples |
| --- | --- |
| A | Identity proof (passport, national ID, refugee card, verification uploads) |
| B | Living-person sensitive (contact, displacement identifiers, masked living fields) |
| C | Genealogy structure (persons, families, events, tree membership, GEDCOM) |
| D | Matching and admin review |
| E | Account and ops (admin/moderator flags, access logs) |
| F | Public reference (e.g. village reference data) |

Hard rules for agents:

- No real living-person PII, identity documents, or production dumps in git, issues, samples, fixtures, or chat.
- Prefer synthetic / fictitious data for tests and demos.
- Do not weaken row-level access, living-person masking, or verification storage “temporarily.”
- Do not put service-role keys or secrets in client code or commits.
- Security findings go through the `SECURITY` email path in [`SECURITY.md`](./SECURITY.md), not a detailed public issue.

### 3.3 Conduct

Need-to-know access only. Do not browse private family data without a work reason. Follow [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md).

### 3.4 Contribution path

```text
Issue → branch → pull request → review → merge → deploy
```

Branch prefixes: `feat/`, `fix/`, `chore/`, `docs/`, `security/`  
Use the org PR template. Link issues. State data risk when privacy surfaces change.

---

## 4. Rules for `Juthoor-Docs` (requirements set)

Document set (v10-draft, split from All-in-One v9):

| File | Role |
| --- | --- |
| `00-master.md` | Vision, status, map, maintenance |
| `01-functional-requirements.md` | Requirements, use cases, GUI, flows |
| `02-technical-architecture.md` | Architecture |
| `03-data-model.md` | Data fields, displacement, GEDCOM mapping |
| `04-plan-and-budget.md` | Plan/budget (may be superseded) |
| `05-glossary-and-decisions.md` | **Canonical rules and glossary** |
| `06-open-decisions.md` | Numbered open / settled decisions |

### Drift-stop rule

A product rule lives in **exactly one place** (`05`, rules such as R1–R9). Other documents point to it. Do not restate a conflicting version elsewhere.

### Decision rule

- Do **not** silently resolve items marked **DECISION NEEDED** or open items in `06`.
- Do **not** invent a settled MVP, privacy matrix, or identity-proof policy that the team has not recorded.
- When the team settles a decision, record it in `05` and update `06` as that set’s process requires.
- Preserve Mohanned’s content intent. Restructuring and clarifying is allowed. Quiet contradiction-erasure is not.

### Status facts agents must not contradict without a recorded decision update

- Platform is in development, not treated as fully live/go-live complete.
- No real people’s data before launch readiness. Testing uses fictitious data.
- Open decisions and parked items stay parked until the team settles them.

---

## 5. Rules for `juthoor` (application repo)

Typical stack (confirm in-repo README before assuming versions):

- Next.js App Router, React, TypeScript
- Supabase Auth + PostgreSQL + RLS + Storage
- GEDCOM 7 import/export
- Arabic-first / RTL UI
- Matching / admin review / verification flows

When editing:

- Match existing patterns in the target area.
- Preserve Arabic-first and RTL behavior.
- Treat RLS, living-person masking, field grants, verification buckets, match visibility, and GEDCOM export masking as security-sensitive.
- Do not rewrite published migration history.
- Prefer small, reviewable pull requests over giant mixed diffs.
- Update or add tests when changing privacy or matching behavior. Include a negative permission case when access control changes.

In-app legal copy may exist under paths such as `apps/web/src/lib/legal/`. That is user-facing product text. Org security policy for staff/agents remains [`SECURITY.md`](./SECURITY.md). Do not assume they are identical.

---

## 6. Writing and documentation standards for agents

- Prefer clear English. Avoid filler and fake-confident claims about unshipped features.
- Do not use em dashes.
- Prefer “do not / cannot / it is” over contractions in policy-facing text.
- Mark normative requirements carefully (“shall” / “must”) versus vision language.
- Do not present aspirational manifesto text as shipped behavior.
- For org or product docs, keep diagrams (including Mermaid) when they clarify process.
- Commit messages describe the product change. Do not put internal drafting methods, personal names of process styles, or “AI voice” labels into public commit messages.

---

## 7. Pull requests and GitHub hygiene

Agents preparing changes must:

1. Create or reference a GitHub Issue when the workflow of that repo expects it.
2. Use a focused branch name.
3. Fill the PR template, including data-risk checkboxes when present.
4. Keep secrets out of the diff.
5. Call out sensitive surfaces explicitly in the PR body.
6. Assume another human reviews before merge to `main`.

Agents must not:

- Force-push `main`
- Push secrets
- Open a PR that “temporarily disables” privacy controls without an explicit security decision recorded by owners
- Add outside collaborators or widen visibility without an owner request

---

## 8. What agents must refuse or escalate

Escalate to a human org owner (do not silently proceed) when asked to:

- Export or paste real user trees, verification documents, or living contact fields into tickets or chat
- Disable RLS / masking for a demo on production-like data
- Publish a private repository
- Commit `.env`, service-role keys, or production dumps
- Declare an open `06` decision “settled” without team authority
- Rewrite history to hide a leak instead of rotating credentials and recording an incident

---

## 9. How members should prompt their tools

Members working with Cursor, Claude, Copilot Chat, or similar should start with a prompt in this shape:

> Read `AGENTS.md` from `JUTHOOR-APP/.github` first (or the copy in this repo). Follow the organization policies it links. Then work only inside the repo I named. Do not invent product decisions that belong in `Juthoor-Docs`.

For Claude-specific sessions, also load [`CLAUDE.md`](./CLAUDE.md).

If this file is not present in the working tree, fetch or open:

https://github.com/JUTHOOR-APP/.github/blob/main/AGENTS.md

---

## 10. Maintenance

- Owners update this file by pull request in `JUTHOOR-APP/.github`.
- Product repos should keep a copy or clear pointer to this canonical file so offline agents still see it.
- When policies change, update `AGENTS.md` and `CLAUDE.md` in the same change set when the agent instructions are affected.

**Canonical policy set:** this repository  
**Canonical agent instructions:** `AGENTS.md` + `CLAUDE.md`
