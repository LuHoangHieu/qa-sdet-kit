# Test Case Design Techniques & ISTQB v4.0 Coverage Criteria

Pick the exact technique that satisfies **ISTQB CTFL v4.0** coverage criteria with minimal redundancy—never spam duplicate inputs from the same equivalence class, and never truncate endpoints/flows.

---

## 1. Quick Technique & ISTQB Coverage Matrix

| Input / Feature Shape | Technique | ISTQB / Industry Coverage Criterion (Target: 100%) |
| :--- | :--- | :--- |
| Numeric ranges, lengths, pagination limits, min/max prices, file size | **BVA + EP** | Every valid + invalid partition (`100% EP`) AND exact `min-1`, `min`, `max`, `max+1`, `0`, `-1`, empty/decimal boundaries (`2-value / 3-value BVA`) |
| Multi-condition business rules (tier + coupon + min spend, RBAC role × resource state) | **Decision Table** | Every feasible rule column (combination of conditions) mapped to a TC |
| Lifecycle workflows (`Active -> Paused -> Triggered -> Expired -> Deleted`) | **State Transition** | Every valid state & valid transition (`0-switch` all-transitions) PLUS key invalid transitions (`409`/`400`) |
| Many independent filter/config dropdowns (OS × Browser × Currency × Plan) | **Pairwise (All-Pairs)** | Every 2-way parameter value pair covered without $N^K$ explosion |
| Auth, sessions, user input, file upload/export, payments, search | **OWASP Negative & Security** | Broken Auth/Token Revoke, BOLA/IDOR (`403`/`404`), Rate Limit (`429`), XSS/SQLi/CSV injection, double-submit concurrency |

---

## 2. Boundary Value Analysis (BVA) & Equivalence Partitioning (EP)

* **Rule:** Test 1 representative from each valid partition + all exact boundaries + 1 representative from each invalid partition.
* **Standard Boundaries Checklist:**
  * Strings: `""` (empty), whitespace-only `"   "`, `minLen - 1`, `minLen`, `maxLen`, `maxLen + 1`, leading/trailing spaces, Unicode/diacritics (`hoa` vs `hòa`), emoji.
  * Numbers/Money: `-1`, `0`, `0.01`, fractional precision (`0.00000123` for crypto or 2-decimal rounding for USD vs 0-decimal VND/JPY), `Number.MAX_SAFE_INTEGER`, non-numeric `"abc"`.
  * Pagination: `limit = 0`, `limit = -1`, `limit = default`, `limit = max + 1`, `offset > totalCount`, last item deletion on last page.

---

## 3. Decision Table Template

Use whenever $\ge 2$ boolean/enum conditions interact:

| Rule ID | Tier = Premium | Active Alerts < 5 | Threshold Valid | Expected Outcome |
| :--- | :--- | :--- | :--- | :--- |
| R1 | No (Free) | Yes | Yes | `201 Created` |
| R2 | No (Free) | No (`>= 5`) | Yes | `403/402 Upgrade Required` |
| R3 | Yes | No (`>= 5`) | Yes | `201 Created` (Unlimited) |
| R4 | Yes | Yes | No (`<= 0`) | `422 Validation Error` |

---

## 4. State Transition Testing (Positive + Invalid Jumps)

* Cover **every valid arrow** in `.req.md`'s Mermaid state diagram (`0-switch` coverage).
* Explicitly test **forbidden transitions** (e.g., resuming a `Deleted` or `Expired` one-time record, submitting a `Cancelled` order, editing locked IDs) and verify atomic failure (`409 Conflict` / `400`) without partial side effects.

---

## 5. High-Yield Negative & OWASP Security Checklist

1. **Auth, Session & BOLA/IDOR:** Missing token (`401`), expired/malformed token (`401`), token revocation check after password/email change, User A reading/mutating User B's record (`403`/`404`).
2. **Rate Limiting & Abuse:** Brute-force `/login`, spam `/comments` or SMS triggers expecting `429 Too Many Requests` + `Retry-After`.
3. **Duplicate Submit & Concurrency:** Rapid double-click on Create/Pay/Favorite, pause/delete vs background worker race.
4. **Injection & File Safety:** `<script>` / `javascript:` URLs in bio/image fields, `%` / `_` SQL wildcards in search, `=CMD(...)` / `+` / `-` / `@` CSV formula injection on export, `.exe` renamed `.png` MIME check.
5. **Resilience:** Refresh mid-form, Back navigation after submit, maintenance queue stale data handling.
