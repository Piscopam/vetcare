# VetCare Skills Debate

Date: 20 December 2026
Files audited: PRD document version 0.3, AGENTS.md version 0.4, and the six skills (`ai-feature`, `offline-first-feature`, `file-uploads`, `data-protection`, `auth-and-roles`, `payments-integration`).

## Pamela's answers that shaped the audit
1. `auth-and-roles` and `payments-integration` become automatic. The manual marking is removed from the skills.
2. The payment waiting times (2, 5 and 30 minutes) are approved and stay in the skill.
3. Dr. Musa judges language against reading grade 8 or lower.
4. This debate is saved as `vetcare-skills-debate.md`.
5. A skill may be updated if a question it names is already decided. All named questions (Q1, Q6, Q7, Q10, Q11, Q15, Q17, Q18) are still open in the PRD, so nothing needed updating.

## The five personalities
- **Tunde**, product manager: alignment with the PRD.
- **Ngozi**, skeptical engineer: can it be built and tested with the approved stack.
- **Kemi**, context engineer: conflicts and wasted context.
- **Aisha**, AI trust and security reviewer: what could go wrong.
- **Dr. Musa Danjuma**, rural vet and real user: plain language.

## Round 1: personal reviews

### Tunde
- **T1.** Every skill serves a PRD line: ai-feature (3.3 rule 1, F34), offline-first-feature (F24), file-uploads (F4, F6, F11), data-protection (4.1 Security, F25), auth-and-roles (F1, F3), payments-integration (F26). Pass.
- **T2.** payments-integration, When events go wrong: "An offline change that would pass the limit is held at sync and the vet sees why." PRD F26 says only "The 11th animal or 2nd farm on the free plan prompts an upgrade and deletes no data". The hold is a product rule nobody decided.
- **T3.** payments-integration: "mark the order unconfirmed, not failed, and tell the administrator". No line exists in PRD F26 for an unconfirmed state or an administrator notice.
- **T4.** auth-and-roles, Step 5: "Ask Pamela where the administrator's verify action lives, because no screen is named for it." The PRD gap is real: No line exists in PRD 3.4 for the licence verification action.

### Ngozi
- **N1.** file-uploads, Step 3: "file type read from the file's own first bytes (never the name)". A CSV import has no first bytes to read, so this check cannot be tested for imports.
- **N2.** file-uploads, Step 5: "Import files: read cells as plain text only." AGENTS.md section 3 approves no package that reads spreadsheet formats, and the step does not say to ask.
- **N3.** offline-first-feature, checklist: "All five test types exist and pass." Step 9 lists six tests. payments-integration: "The five sandbox tests pass." Step 8 lists nine.
- **N4.** offline-first-feature, checklist: "The badge and the sync screen show true state." Nothing can check "true state".
- **N5.** offline-first-feature, Step 4: "Create each new item's ID on the device so that two phones never produce the same ID." The step gives no method.

### Kemi
- **K1.** ai-feature, Step 8: "hostile text inside a record changes nothing." AGENTS.md section 7 already says "`tests/ai` holds 1 test per feature F18 to F21 and F34".
- **K2.** auth-and-roles, Step 9: "Payment and sign-in code changes need Pamela's approval first." payments-integration, Step 9: "Payment code needs Pamela's approval before changes, as AGENTS.md says." Both repeat the AGENTS.md ask-first list.
- **K3.** payments-integration, Step 7: "The upgrade prompt must not delete data." PRD F26 already says it.
- **K4.** payments-integration, last bullet: "2 minutes is under Paystack's first retry gap and 30 minutes matches Flutterwave's retry gap." Provider facts go stale, and the provider is not chosen yet.
- **K5.** Descriptions run 293 to 384 characters and carry open question IDs, for example data-protection: "Keywords: encrypt, lock, PIN, biometric, wipe, delete, retention, share link, expiry, privacy, F25, Q11, Q15, Q17."
- **K6.** AGENTS.md section 2: "| Skill: auth-and-roles (manual) |" and "if Pamela has not run `/auth-and-roles`, ask her to before starting". Pamela now wants these automatic, so the two files disagree.

### Aisha
- **A1.** payments-integration, Step 3: "Change a plan only from a provider event that passes the provider's signature check, or from an administrator action for bank transfers." No line exists for comparing the paid amount and currency with the plan price. A small payment could upgrade a plan.
- **A2.** file-uploads, Step 8: "Link every stored file to the ID of the record it belongs to." No line exists for a rule against using the uploaded file's name as a storage path.
- **A3.** ai-feature, Step 3: "Send the model nothing else." No line exists for writing an audit trail entry per AI request, which PRD 3.3 rule 9 requires: "Every AI request is written to the audit trail."
- **A4.** data-protection, Step 4: "Warn the vet before sign-out if items are still waiting to sync." A remote sign-out of a lost phone cannot warn anyone.
- **A5.** data-protection, Step 6: "run a job that removes that vet's data". No line exists for the job stopping halfway or running during a sync.
- **A6.** ai-feature, Step 6: "if the explanation holds a number that is not in the input." A true phrase such as "over 3 weeks" holds a number the input never contained, and a wrong date passes unchecked.
- **A7.** auth-and-roles: No line exists for limiting repeated wrong passwords. PRD F1 tests "wrong passwords are rejected in 100% of tests" and nothing more.

### Dr. Musa
- **M1.** offline-first-feature, Step 5: "Put each outgoing change in an ordered outbox with a state: waiting, sending, done, failed." The word "outbox" appears five times and is never explained.
- **M2.** data-protection, Step 9: "Test the jobs and links with a fake clock, so you can move time forward." Step 6: "except records on legal hold". Step 4: "marks the device revoked ... wipes its local data".
- **M3.** payments-integration: "Write tests against the sandbox:", "the provider's signature check", "Use the provider's own hosted checkout for cards".
- **M4.** file-uploads: "file type read from the file's own first bytes", "Do a dry run first", "as a shared helper".
- **M5.** ai-feature: "with a fake model that returns fixed replies". The Example says "ADG" and never says what it means.
- **M6.** payments-integration, Example: "The provider sends "paid" for order 881". No vet appears in the story.
- **M7.** Reading grade measured on each file: 4.7 to 6.5, all under 8. The score passes. The problem is single words, not long sentences.

## Round 2: challenges

**C1. Tunde against Ngozi: the offline limit hold**
- Tunde: "An offline change that would pass the limit is held at sync and the vet sees why." Nobody decided this. It is a product rule written into a build skill.
- Ngozi: without a rule, two phones both add the 11th animal offline, and the server must pick something at sync.
- Tunde: then the skill should not pick. Ask Pamela.
- Ngozi: agreed, if the skill still makes the count and add happen in one server step.
- **Fix:** payments-integration, "Two devices at once": keep the one-step count and replace the hold with "Ask Pamela what happens to an offline change that would pass the limit at sync, because no PRD line says." Decision D1.

**C2. Tunde against Ngozi: the unconfirmed state**
- Tunde: "mark the order unconfirmed, not failed" adds a state F26 never named.
- Ngozi: an order that stays pending forever is a bug. The agent needs an end state.
- Tunde: keep it as an internal build detail, but the PRD should name it.
- **Fix:** skill unchanged. PRD change O2 below.

**C3. Kemi against Aisha: repeating the approval rule**
- Kemi: "Payment and sign-in code changes need Pamela's approval first." AGENTS.md section 8 says it. Two copies drift.
- Aisha: a skill that loads alone should still remind the agent to stop.
- Kemi: a pointer reminds just as well: "(AGENTS.md section 8)".
- Aisha: a pointer works if the pointer sits in the step, not far below.
- **Fix:** auth-and-roles Step 9: "Ask Pamela before changing sign-in code (AGENTS.md section 8). Run its checks afterwards." payments-integration Step 9: "Payment code is ask-first too (AGENTS.md section 8). Run its checks when done."

**C4. Dr. Musa against Ngozi: plain words or exact words**
- Dr. Musa: "Put each outgoing change in an ordered outbox" means nothing to me.
- Ngozi: the agent needs the exact term to search the code.
- Dr. Musa: say what it is once, then keep the term.
- Ngozi: that works. The plain words go first.
- **Fix:** offline Step 5: "an ordered outbox (the waiting list of changes to send)". Also: fake model and fake clock become test model and test clock, sandbox becomes test mode, hosted checkout becomes the provider's own payment page, first bytes becomes "inside the file", dry run becomes trial run, legal hold becomes "the law says to keep", revoked becomes blocked, wipes becomes erases.

**C5. Aisha against Tunde: sign-in attempt limits**
- Aisha: "wrong passwords are rejected in 100% of tests" says nothing about trying a million passwords.
- Tunde: the PRD never asked for an attempt limit, and a limit has a number, which the PRD owns.
- Aisha: then the PRD is missing a line.
- Tunde: yes. The skill must not invent a number.
- **Fix:** skill unchanged. PRD change O3 and decision D2.

**C6. Kemi against Ngozi: test counts**
- Ngozi: "The five sandbox tests pass" is checkable.
- Kemi: it was true when written. Step 8 now lists nine tests, and every future edit breaks the count.
- Ngozi: point to the list instead.
- **Fix:** offline checklist: "Every test listed in step 9 exists and passes." payments checklist: "Every test in step 8 passes." file-uploads checklist: "Every sample-file test in step 9 passes." "show true state" becomes "counts match the outbox".

**C7. Aisha against Ngozi: CSV type check and file names**
- Aisha: a file named `../x.jpg` could write outside the upload folder.
- Ngozi: and a CSV has no first bytes to read, so Step 3 cannot check it.
- Aisha: check that a CSV reads as text and every row has the same number of columns.
- Ngozi: and add the generated name rule.
- **Fix:** file-uploads Step 3 and Step 8 as in the corrected file, plus a test with a file named like `../x.jpg`. Step 5 also says to ask before adding a package that reads spreadsheet formats.

**C8. Kemi against Tunde: question IDs in descriptions**
- Tunde: IDs help the agent match a feature.
- Kemi: feature IDs, yes. Question IDs go stale the day Q18 is decided, and the description loads every time.
- Tunde: keep F-IDs, drop Q-IDs from descriptions.
- **Fix:** all six descriptions are shortened (average 338 to 274 characters), with F-IDs kept and Q-IDs only in the body.

**C9. Dr. Musa against Aisha: a lost phone**
- Aisha: Step 4 warns before sign-out, but a stolen phone cannot warn anyone.
- Dr. Musa: say who is warned and when.
- Aisha: warn when the vet signs out on the phone. For a remote sign-out, point to PRD 5.2: "unsynced entries on that device cannot be recovered".
- **Fix:** data-protection Step 4 as in the corrected file. Step 6 also makes the deletion job safe to run again.

## Round 3: closing scores, before the fixes (out of 5)

| Skill | Tunde | Ngozi | Kemi | Aisha | Dr. Musa |
|---|---|---|---|---|---|
| ai-feature | 5: serves F18 to F21 and F34 | 4: "a number that is not in the input" is too crude | 3: the test bullet repeats AGENTS.md | 3: no audit entry per request | 3: "fake model" and "ADG" |
| offline-first-feature | 5: serves F24 | 3: "All five test types" is stale | 4: short and focused | 4: "Resend a cut-off change with the same ID" | 2: "ordered outbox" |
| file-uploads | 5: serves F4, F6, F11 | 2: "first bytes" cannot check CSV | 4: no repeats | 2: no file-name rule | 3: "Do a dry run first" |
| data-protection | 5: serves 4.1 and F25 | 4: marker search is testable | 3: 384-character description | 3: "Warn the vet before sign-out" | 2: "fake clock", "legal hold" |
| auth-and-roles | 4: "no screen is named for it" | 4: builds with any chosen service | 3: repeats the approval rule | 3: no attempt limit | 4: short sentences |
| payments-integration | 3: the offline hold has no PRD line | 4: every event type has a test | 2: provider facts inside the skill | 2: no amount check | 3: "sandbox", "signature" |

## Issue table, ranked by severity

| ID | Problem | File | Fix | Severity |
|---|---|---|---|---|
| I1 | AGENTS.md says "(manual)" and "ask her to" for two skills Pamela now wants automatic | AGENTS.md section 2 (outside the skills) | Skills made automatic. AGENTS.md rows need new wording (O1) | High |
| I2 | No check that the paid amount and currency match the plan price | payments-integration | Added to Step 3, a test and a checklist item | High |
| I3 | Uploaded file name could be used as a storage path | file-uploads | Step 8 rule, a test and a checklist item | High |
| I4 | "first bytes" check cannot test a CSV | file-uploads | Step 3 adds a text and column check | Medium |
| I5 | Reading spreadsheet formats may need an unapproved package | file-uploads | Step 5: ask Pamela before adding one | Medium |
| I6 | Offline plan-limit hold has no PRD line | payments-integration | Replaced with "Ask Pamela"; decision D1 | Medium |
| I7 | Stale test counts and the vague "true state" | offline, payments, file-uploads | Checklists point to the step lists | Medium |
| I8 | Checker rejects only "a number"; dates unchecked | ai-feature | "any weight, date or figure missing from the input" | Medium |
| I9 | No audit trail entry per AI request | ai-feature | Step 3 sentence and a checklist item | Medium |
| I10 | Deletion job could stop halfway or race a sync | data-protection | Step 6 makes it safe to run again; a checklist item | Medium |
| I11 | Remote sign-out cannot warn; step was unclear | data-protection | Step 4 reworded, points to PRD 5.2 | Medium |
| I12 | "unconfirmed" state and one open payment per vet are not in F26 | PRD F26 (outside) | PRD line needed (O2) | Medium |
| I13 | No limit on repeated wrong passwords | PRD F1 (outside) | PRD line needed (O3); decision D2 | Medium |
| I14 | No screen or action for the administrator's licence check | PRD 3.4 (outside) | PRD change needed (O4); decision D3 | Medium |
| I15 | Hostile-text test repeats AGENTS.md | ai-feature | Replaced with a pointer | Low |
| I16 | Approval rule repeated in two skills | auth-and-roles, payments-integration | Replaced with pointers to AGENTS.md section 8 | Low |
| I17 | "must not delete data" repeats PRD F26 | payments-integration | "The upgrade prompt follows F26." | Low |
| I18 | Provider facts inside the skill | payments-integration | Sentence removed; the 2, 5 and 30 minutes stay as approved | Low |
| I19 | Jargon a vet cannot read | all six | Plain words, term kept once in brackets | Low |
| I20 | Long descriptions with question IDs | all six | Shortened; Q-IDs removed | Low |
| I21 | No method for device-made IDs | offline-first-feature | "the browser has a built-in way to make unique IDs" | Low |
| I22 | Payment example has no vet | payments-integration | Example now starts "Dr. Bello pays for a larger plan." | Low |

## Changes needed outside the skills
- **O1. AGENTS.md section 2.** Replace the two rows:
  - auth-and-roles: remove "(manual)" and change the last column to "Read first for sign-in, licence checks, roles and sessions".
  - payments-integration: remove "(manual)" and change the last column to "Read first for payments, plans and billing (F26, S21)".
- **O2. PRD F26.** Name the unconfirmed order state, the administrator notice and the one open payment per vet.
- **O3. PRD F1.** Add a Done when line for repeated wrong passwords. It needs a number.
- **O4. PRD 3.4.** Name the screen or action where a Platform Administrator marks a licence verified.
- **O5. PRD F27.** Aisha's note: spreadsheet exports should store cells that begin with an equals sign as text, or an imported value could run as a formula when opened. No skill covers export.

## Decisions for Pamela
- **D1.** What happens to an offline change that would pass the free-plan limit when it syncs: hold it, accept it, or reject it?
- **D2.** How many wrong passwords are allowed before a sign-in is blocked, and for how long?
- **D3.** Where does a Platform Administrator verify a licence?

Approved and recorded: the payment waiting times (2, 5 and 30 minutes) and the move of both skills from manual to automatic.
