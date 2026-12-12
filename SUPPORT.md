# Support policy - جذور / Juthoor

This policy defines contact channels for the Juthoor product and for engineering work under the `JUTHOOR-APP` GitHub organization.

Juthoor handles private family data. Support paths are separated so identity documents and living-person details do not get pasted into the wrong channel.

Related: [`SECURITY.md`](./SECURITY.md), [`GOVERNANCE.md`](./GOVERNANCE.md).

---

## 1. Channel map

```mermaid
flowchart TD
  Q[Incoming request] --> P{Type}
  P -->|product / community| W[juthoor.app or info@juthoor.app]
  P -->|bug or feature| I[GitHub Issue in the relevant private repo]
  P -->|repo or team access| O[Organization owner]
  P -->|security / privacy leak| S[SECURITY.md email path]
  P -->|account access problem| W
```

| Need | Channel |
| --- | --- |
| Product questions, community contact | https://juthoor.app and info@juthoor.app |
| Engineering bug or feature | GitHub Issue in the relevant repository |
| GitHub repo or team access | Organization owner |
| Suspected vulnerability or data exposure | [`SECURITY.md`](./SECURITY.md) email path (`SECURITY` subject) |
| Conduct or misuse of access | Organization owner or info@juthoor.app |

---

## 2. What not to send in a normal issue

Do not attach passports, national IDs, refugee cards, raw verification uploads, or unredacted exports of real private trees to ordinary GitHub issues or group chat.

If a bug only reproduces on real private data, describe the shape of the failure and arrange a controlled review with an owner under [`SECURITY.md`](./SECURITY.md).

---

## 3. Response expectation

This organization page is not a 24/7 help desk. Product and engineering responses follow owner and member capacity.

Security reports follow the acknowledgement targets in [`SECURITY.md`](./SECURITY.md). Those targets outrank ordinary feature discussion when living-person exposure is involved.

---

## 4. Contacts

- Product site: https://juthoor.app
- Organization email: info@juthoor.app
- Security reports: info@juthoor.app (subject starts with `SECURITY`)
