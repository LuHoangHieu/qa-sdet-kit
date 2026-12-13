# Domain Question Bank for Clear Requirement Analysis

Pick only the probes relevant to the feature being analyzed — never dump irrelevant questions.

## 1. Authentication, Roles & Security
* Password/OTP rules: min/max length, allowed special characters, expiration time, max failed attempts & lockout duration?
* Session handling: token expiry behavior mid-form, multi-device login (invalidate old session or keep both?), logout revocation on server?
* Authorization: if User A guesses User B's resource ID via URL or API (IDOR), does the API return `403` or `404`?

## 2. E-Commerce, Checkout, Coupons & Payments
* Price & rounding: tax/discount order (discount before or after tax?), rounding rule (round half-up vs floor), zero-decimal currencies (VND/JPY)?
* Coupons/Promos: stackable or single-use? Per-user limit vs global usage cap? Expired or minimum-spend threshold breached after removing an item from cart?
* Stock & concurrency: reserved at "Add to cart" or at "Place order"? What if 2 users buy the last item simultaneously?
* Payment callback: user closes browser right after bank deduction before redirect back; timeout/webhook retry idempotency (prevent double charge or duplicate order)?

## 3. Forms, CRUD & Data Validation
* Whitespace trimming: leading/trailing spaces trimmed automatically or rejected?
* Uniqueness: case-sensitive or case-insensitive (`Test@a.com` vs `test@a.com`)?
* Delete behavior: soft delete vs hard delete? Can a referenced item (e.g., category with active products) be deleted?
* Concurrent edit: if two admins open and save the same record, last-write-wins or optimistic lock warning?

## 4. Search, Filter, Sort & Pagination
* Search edge cases: empty query, special SQL/regex characters (`%`, `_`, `'`), diacritics/accents (Vietnamese `hoa` vs `hòa`), debounce delay?
* Combined filter + pagination: if user is on page 4 and applies a filter returning only 1 page of results, does pagination reset to page 1?
* Timezone & date boundaries: are date filters/reports evaluated in user local timezone vs UTC (e.g., `23:30 UTC+7` crossing midnight UTC or DST transitions)?
* Empty & error states: distinct UI for "no matching results" vs "API search failed"?

## 5. File Upload, Import & Export
* Allowed MIME types & extensions (checked both client-side and server-side, not just renaming `.exe` to `.png`)?
* Max file size & zero-byte empty file handling?
* Bulk CSV/Excel import: partial failure (skip bad rows and import valid rows, or atomic all-or-nothing rollback)?
* CSV/Excel Export security: does export neutralize formula injection prefixes (`=`, `+`, `-`, `@`) so spreadsheets cannot execute arbitrary formulas?

## 6. Notifications, Webhooks & Async Jobs
* Delivery guarantees: retry policy with backoff on failure, dead-letter handling?
* Duplicate events: how does consumer handle duplicate webhook delivery (idempotency key)?
* Rate limiting & throttling: how do APIs signal limits (`429 Too Many Requests`, `Retry-After` header) and how does the UI guide the user?
* User preference: does unsubscribing/muting apply immediately or respect transactional exemptions (e.g., password reset)?

## 7. Backward Compatibility & Data Migration
* Existing production records: do legacy rows missing newly added fields break UI rendering or API serialization (`null` defaults)?
* Client version skew: what happens if an older mobile app version calls a newly updated backend endpoint?
* In-flight operations & rollback: if a feature flag is toggled off mid-rollout, do partially completed records or orders still resolve cleanly?

## 8. Analytics, Tracking & Observability
* Event trigger accuracy: should analytics fire only after confirmed `2xx` backend persistence rather than raw button click?
* Payload integrity & PII guardrails: are required funnel properties present (`currency`, `amount`, `source`) while excluding passwords, tokens, and raw payment numbers?
* Monitoring & alerts: what error codes, latency SLOs, or third-party failures trigger operational alerts vs silent retries?
