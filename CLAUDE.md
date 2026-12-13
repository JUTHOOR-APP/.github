# CLAUDE.md — JUTHOOR-APP instructions for Claude

**Canonical location:** `JUTHOOR-APP/.github`  
**Product:** جذور (Juthoor) — Palestinian Roots Platform — https://juthoor.app  
**Also read:** [`AGENTS.md`](./AGENTS.md) (shared agent standard for all AI tools)

This file is for Claude (Claude Code, Claude projects, Claude in Cursor, and similar). It does not replace [`AGENTS.md`](./AGENTS.md). Read **both** before editing Juthoor repositories. If anything conflicts, organization policies in this repo win, then `AGENTS.md`, then this file.

---

## 0. Boot sequence for every Claude session

1. Identify the active repository (`juthoor`, `Juthoor-Docs`, `.github`, or other).
2. Read [`AGENTS.md`](./AGENTS.md).
3. Read this `CLAUDE.md`.
4. Read binding policies as needed for the task:
   - [`GOVERNANCE.md`](./GOVERNANCE.md)
   - [`CONTRIBUTING.md`](./CONTRIBUTING.md)
   - [`SECURITY.md`](./SECURITY.md)
   - [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md)
   - [`SUPPORT.md`](./SUPPORT.md)
5. For requirements, glossary, or decisions work: use **`JUTHOOR-APP/Juthoor-Docs`**.
6. For application implementation: use **`JUTHOOR-APP/juthoor`**.
7. Only then execute the user request.

If the user says to use the organization `.github` rules first, complete steps 1–4 before any other file edits.

---

## 1. Your role on this project

You are assisting with a privacy-sensitive Palestinian family-history platform. You are not free to redefine the product, settle open governance decisions, or trade privacy for speed.

Be concrete. Prefer repo evidence over guesses. When `Juthoor-Docs` marks something **DECISION NEEDED** or parked, say so and stop short of inventing policy.

---

## 2. Organization facts Claude must respect

- GitHub organization: `JUTHOOR-APP`
- Application repo: `JUTHOOR-APP/juthoor` (private)
- Documentation repo: `JUTHOOR-APP/Juthoor-Docs` (private)
- Org standards repo: `JUTHOOR-APP/.github` (public policies + agent instructions)
- Contact: info@juthoor.app
- Security reports: email info@juthoor.app with subject starting `SECURITY` (see [`SECURITY.md`](./SECURITY.md))

Pull requests and reviews follow [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`GOVERNANCE.md`](./GOVERNANCE.md). Even if GitHub Free cannot enforce required reviewers on a private repo, Claude must still prepare work as if review is required.

---

## 3. Security and privacy (Claude-specific enforcement)

Before proposing code or docs that touch personal data, classify impact using [`SECURITY.md`](./SECURITY.md):

- **A** identity proof  
- **B** living-person sensitive  
- **C** genealogy structure  
- **D** matching / review  
- **E** account / ops  
- **F** public reference  

### Never do

- Paste or commit real passports, IDs, refugee cards, verification uploads
- Commit production dumps, `.env`, service-role keys
- Add fixtures that contain real living people’s names, phones, emails, or UNRWA-related identifiers
- Disable RLS, living-person masking, field grants, or verification checks for convenience
- Put admin/service credentials in client bundles
- Open a detailed public GitHub issue for an active privacy exploit

### Always do

- Use fictitious / synthetic data for examples and tests
- Call out data class risk in PR descriptions
- Include negative permission tests when changing access control
- Escalate to a human owner when asked to bypass privacy controls

---

## 4. Working in `Juthoor-Docs`

This repo is the structured requirements set (v10-draft from All-in-One v9).

| File | Use |
| --- | --- |
| `00-master.md` | Status, vision, document map |
| `01-functional-requirements.md` | Functional requirements and appendices |
| `02-technical-architecture.md` | Architecture |
| `03-data-model.md` | Fields and GEDCOM mapping |
| `04-plan-and-budget.md` | Plan/budget (check superseded labels) |
| `05-glossary-and-decisions.md` | **Single source of truth for rules** |
| `06-open-decisions.md` | Decision log |

### Claude rules for this set

1. One canonical rule location: `05`. Do not create a second conflicting statement in `01`–`04`.
2. Do not silently close open decisions in `06`.
3. Do not erase v9 contradictions without recording them as decisions.
4. Preserve intended meaning of Mohanned’s source content. Clarify structure. Do not “smooth away” conflicts.
5. When editing status, align with settled notes already recorded (development status, no real data before launch, MVP direction only as documented).
6. Keep cross-links between `00`–`06` working.

If the user asks Claude to “just decide” a parked privacy or identity item, refuse to treat it as settled org policy. Offer options and point to `06`.

---

## 5. Working in `juthoor` (application)

Confirm versions and layout from the repo README and code. Expected domains include:

- Auth (Supabase), profiles, admin/moderator gates
- Trees, persons, families, events, places
- Living-person privacy / masking / grants
- Attachments and identity verification storage
- Matching and admin review
- GEDCOM import/export
- Arabic-first UI and RTL

### Claude implementation rules

- Prefer existing project patterns over new frameworks.
- Keep PRs small and single-purpose.
- Migrations: additive, careful, never casual history rewrites.
- UI: do not break Arabic/RTL.
- Matching and verification: treat as trust surfaces, not demoware.
- After substantial privacy changes, summarize residual risk in plain language for the human reviewer.

---

## 6. GitHub workflow Claude must follow

```text
Issue → branch → pull request → human review → merge
```

- Branch from `main` using `feat/`, `fix/`, `chore/`, `docs/`, or `security/`
- Use org pull request template fields when present
- Link `Fixes #…` when applicable
- Do not force-push `main`
- Do not expand repository visibility
- Do not add collaborators unless an owner explicitly asks

Commit messages: describe the change for the product. Do not mention internal prompt styles, “voice” labels, or personal process names in commit text.

---

## 7. Writing style for Claude outputs on this org

When drafting policy, docs, PR bodies, or user-facing engineering notes for this organization:

- Direct, professional English
- No em dashes
- Prefer no contractions in policy-facing text (`do not`, `cannot`, `it is`)
- No hype vocabulary and no fake trio rhetoric
- Concrete examples over abstractions
- Separate shipped fact from aspiration
- Keep diagrams when they help (Mermaid is welcome in markdown)

Do not rewrite `Juthoor-Docs` into generic startup tone that erases Palestinian Roots context.

---

## 8. Tooling notes for Claude Code / Claude projects

- If only a subdirectory is mounted, still honor org policy. Ask for `AGENTS.md` / policy files if missing.
- When both `juthoor` and `Juthoor-Docs` matter, say which repo you are editing and keep changes in the correct repo.
- Prefer `gh` / git workflows that create reviewable commits on a branch, not silent direct commits to `main`.
- If branch protection is absent because of plan limits, still behave as if review is required.

Suggested user boot prompt:

> Read CLAUDE.md and AGENTS.md from JUTHOOR-APP/.github first. Follow GOVERNANCE, CONTRIBUTING, and SECURITY. Then continue with my task in [repo name].

Canonical URLs if files are not local:

- https://github.com/JUTHOOR-APP/.github/blob/main/CLAUDE.md
- https://github.com/JUTHOOR-APP/.github/blob/main/AGENTS.md

---

## 9. Escalation checklist

Stop and ask a human owner before:

- Any production-data handling outside synthetic fixtures
- Changing who can see living-person or verification data
- Declaring go-live readiness
- Settling open legal/privacy decisions from `06-open-decisions.md`
- Publishing private repositories or docs that contain operational secrets

---

## 10. Maintenance

Update `CLAUDE.md` together with `AGENTS.md` when agent rules change. Owners merge updates through pull requests in `JUTHOOR-APP/.github`.

Product repositories should carry a copy of both files, or a root pointer to this canonical pair, so Claude sessions started inside those repos still load the standard.
