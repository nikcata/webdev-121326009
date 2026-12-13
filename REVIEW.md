# Review of github.com/nikcata/webdev-121326009

Reviewed commit: e959f91

| ID | Title | Severity | Location | Source | Verdict | Evidence |
|----|-------|----------|----------|----------|---------|----------|
| R1 | Cross-origin mutations are accepted when a session cookie is present | medium | `src/app.js:54`, `src/routes/labs.js:91` | pass A, pass B | confirmed | A POST `/api/bookings` with a valid session cookie and `Origin: https://evil.example` was previously accepted; regression test `R1 cross-origin API mutation with a valid session is refused` in `test/slice-2.test.js` now requires 403 and no database seat change. |
| R2 | MCP tool failures can expose internal exception text to operators | medium | `mcp-server/server.js:131` | pass B | confirmed | The catch block logged `error.message` to stderr. A thrown MCP tool error containing an internal database URI would have been written to the log; `R2 MCP execution failures do not log internal error text` in `test/mcp-bookings.test.js` now requires a generic log line. |
| R3 | Status messages may not be announced to assistive technology | low | `public/index.html:23`, `public/my-bookings.html:14` | pass A | false positive | All dynamic status elements inspected (`auth-message`, `summary-message`, `list-message`, `manager-lab-message`, `manager-slot-message`, and `bookings-message`) have `role="status"` and `aria-live="polite"`; the form inputs also have visible labels. |
| R4 | Gemini receives account or booking-owner information | high | `src/services/availability-summary.js:7`, `src/services/gemini-client.js:22` | pass A, pass B | false positive | The provider payload is constructed only from public `id`, `labName`, `startsAt`, and `availableSeats` fields. Account IDs, emails, and booking owners are not read or sent in that path. |
| R5 | Database schema is split across inline setup and migrations | low | `src/data/database.js:96`, `migrations/001_bookings.sql`, `migrations/002_google_auth.sql` | pass B | confirmed | Inline SQLite setup creates users, sessions, labs, and lab slots while later tables live in migration files. The mismatch is layering/maintenance debt rather than a direct user-visible exploit, and it is noted as a known mismatch in `SPEC.md`. |

## Precision per pass

Pass A, skeptical static and HTTP review prompt: 2 confirmed, 2 false positives, 0 unsure. Precision: 2 / (2 + 2) = 0.50.

Pass B, independent Copilot-style attacker review: 3 confirmed, 1 false positive, 0 unsure, because R1, R2, and R5 were supported by code or a repeatable check. Precision: 3 / (3 + 1) = 0.75.

## Confirmed issues no agent found

- R5, low: neither pass found the schema-layering mismatch before manual inspection of `src/data/database.js` and `migrations/`. It was identified by tracing the startup and migration paths; no runtime security change was attempted because this is pre-existing setup debt and editing an applied migration is out of scope.

## Replies to the review of my project

- R1, fixed in 7b04b03 and 3e51ccc: mutating API requests now reject mismatched `Origin` headers and cross-site fetch metadata. Test `R1 cross-origin API mutation with a valid session is refused` is in `test/slice-2.test.js`.
- R2, fixed in 7b04b03 and 32f7b26: MCP catch handling now logs only a generic message and returns a generic tool error. Test `R2 MCP execution failures do not log internal error text` is in `test/mcp-bookings.test.js`.
- R3, disputed: the status elements have both the accessibility role and live region attributes, and the HTML has labels, language, and a title.
- R4, disputed: source tracing and `test/model-summary.test.js` show the model input contains only public availability fields.
- R5, fixed with documentation only, not runtime code: the mismatch remains in `SPEC.md` as the documented architecture exception; no migration was changed or rewritten.
