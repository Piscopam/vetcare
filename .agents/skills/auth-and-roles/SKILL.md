---
name: auth-and-roles
description: Use when building or changing sign-in, sign-up, licence verification, roles, permissions or sessions. Keywords: sign-in, login, session, licence, role, permission, F1, F3. Covers `src/features/`, `src/lib/`, `tests/`.
---
Load when: work on sign-in, licence checks, roles or sessions is starting.
Skip when: the task only reads the current user's name for display.

# auth-and-roles

## Purpose
Put every identity and permission decision in one place, so no screen or request invents its own.

## Steps
1. Confirm that Q6 and Q1 are answered and that a sign-in service is chosen. If not, stop and ask. Do not pick a service. Read that service's own documents before you plan.
2. List the account states and roles the PRD names (F1, F3). Add none of your own. A question about a lapsed licence is Q10, which is open, so ask first.
3. Write one permission function in `src/lib/` that takes a role, an action and a target and answers yes or no. Every screen and every request calls it. No role check is written inline.
4. Fill the function from the permission matrix F3 asks for. If no matrix exists yet, ask for it.
5. Sign-up: take the licence number and create the account in its unverified state. Ask Pamela where the administrator's verify action lives, because no screen is named for it.
6. Check roles on the server for every request (the server is the part that runs online, not on the phone). Hiding a button is not a check.
7. Sessions: follow the sign-in service's guidance. For reopening offline, keep the session where the data-protection skill says device data is kept.
8. Write tests:
   - one generated case for every role and action pair in the matrix;
   - an unverified account is stopped at the request, not only at the screen;
   - an expired session sends the vet to sign-in;
   - a signed-in vet reopens the app offline and still sees their data.
9. Ask Pamela before changing sign-in code (AGENTS.md section 8). Run its checks afterwards.

## Done checklist
- [ ] Sign-in service and its documents were read.
- [ ] One permission function, with no inline role checks (search for them).
- [ ] The function matches the approved matrix.
- [ ] Server checks exist for every request that changes data.
- [ ] The four test groups pass.
- [ ] Pamela approved the plan before any code changed, and her reply is quoted in the report.

## Example
An unverified vet taps Add treatment. The screen disables the button, and a test also sends the same request directly. The permission function says no, the server returns a refusal, and nothing is saved.
