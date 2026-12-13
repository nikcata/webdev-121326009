# Defence notes

## What it does

This is a lab booking application for university students. A student registers or signs in, filters public lab availability, reserves a seat, opens only their own bookings, and cancels a future booking.

The demo starts on the availability view, reserves the final free seat, opens My bookings, cancels it, and then shows the seat returning to availability. It also demonstrates that another student cannot cancel that booking.

## The three files I will open

1. `src/services/labs.js`, because it contains the booking, duplicate-seat, past-slot, ownership, and seat-count rules in one place.
2. `src/routes/labs.js`, because it shows how HTTP status codes and JSON responses are mapped without putting booking policy in the handler.
3. `mcp-server/lab-booking-tools.js`, because it proves the MCP front door calls the same service and does not issue SQL of its own.

## Decisions I can defend

- Stack: Node.js 22 and Express keep the implementation within the course stack; better-sqlite3 supports isolated local tests and Postgres is used in production.
- Where the rules live: booking and cancellation policy belongs in `src/services/labs.js`, not in routes or MCP tools, so HTTP and MCP cannot disagree.
- Authentication and authorization: session tokens are random, stored only as SHA-256 hashes, and kept in HttpOnly cookies. Cancellation compares `booking.user_id` with the authenticated user in the service.
- The model, and why that one: Gemini receives only public lab and slot availability fields and is optional. The summary is discarded unless every slot ID is still current and bookable, otherwise the database-backed list remains.
- What the MCP server exposes, and what it deliberately does not: it exposes public slot listing and the user's own booking operations. It deliberately has no manager lab/slot tool and no direct SQL layer.
- The database shape: SQLite/Postgres repositories execute SQL; transactions protect final-seat and duplicate-booking changes. I would not move policy into a repository because that would make HTTP and MCP repeat or diverge on rules.

## How I know it works

The acceptance tests in `test/slice-2.test.js` cover filtering, booking, final-seat races, duplicates, missing and started slots, cancellation ownership, and cancellation authorization. `test/manager-slots.test.js` covers manager-only lab and slot creation. `test/google-auth.test.js` and `test/model-summary.test.js` cover linking and model fallback behavior.

The R1 test proves a cross-origin mutation cannot use a valid session, and R2 proves MCP failures do not echo internal exception text. The full test suite and coverage were green in earlier project checkpoints, but this session could not rerun them because npm dependencies are not installed.

## What is wrong with it

- The live deployment and the latest origin/MCP fixes were not redeployed or tested over HTTPS in this session.
- npm dependencies are missing locally, so I cannot claim a fresh test pass from the final commit in this environment.
- The database schema bootstrap is partially inline and partially migration-based, which makes schema evolution harder.
- The UI evidence predates the newest filter and manager controls, so refreshed screenshots would be stronger evidence.

## The thing in this repository I did not write and cannot explain

The original SQLite/Postgres bootstrap code in `src/data/database.js` existed before this exercise. I can explain the booking migration and service transactions now, but I have not personally traced every bootstrap and migration-order edge case in the original schema. I would read that file and the migration SQL line by line before the defence.
