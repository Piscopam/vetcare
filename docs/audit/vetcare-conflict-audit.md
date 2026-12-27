# VetCare Conflict Audit: PRD and AGENTS.md

Date: 17 December 2026
Compared: `vetcare-prd-v0.2.md` (document version 0.2) and `AGENTS.md` (147 lines, before the audit).
Result: `vetcare-prd-v0.3.md` and a cleaned `AGENTS.md` (145 lines). The originals were not changed.

## 1. The ownership rule

The PRD owns the product and its objectives: what is built and why. AGENTS.md owns how the coding agent behaves while building.

Tie-break rules for grey areas:
- **a.** A requirement or limit with a number belongs to the PRD. AGENTS.md points to it and names the command that checks it.
- **b.** A tool, version, command or folder belongs to AGENTS.md. The PRD may recommend a technology and must point to AGENTS.md for the exact choice.
- **c.** How the AI inside the product acts toward vets belongs to the PRD (section 3.3). How the coding agent acts toward Pamela belongs to AGENTS.md.
- **d.** An undecided product question goes to PRD section 5.3. An undecided build question goes to AGENTS.md open items. No question lives in both files.
- **e.** A grey area that fits no rule is marked DECISION FOR PAMELA.

## 2. Ownership table

| Topic | Owner file | Where it was repeated | Status before the audit |
|---|---|---|---|
| Project summary | PRD 1.1 | AGENTS.md section 1 (3 sentences, in its own words) | Clean |
| Goals and metrics | PRD 1.3 | AGENTS.md pointed to G1 with no goals row | Gap (G5) |
| Users and journeys | PRD 2 | None | Clean |
| Scope in and out | PRD 3.1 | AGENTS.md NEVER: "Build digital wallet payments such as OPay." | Misplaced (C2) |
| Features and Done when | PRD 3.2 | AGENTS.md section 10 points to them | Clean |
| Product AI behavior | PRD 3.3 | AGENTS.md points to "PRD 3.3" | Clean |
| Screens and flows | PRD 3.4 | None | Clean |
| Quality limits (numbers) | PRD 4.1 | AGENTS.md card rule restated PRD 4.1 | Duplicated (D1) |
| Security and privacy requirements | PRD 4.1 | AGENTS.md section 7 holds the how and the checks | Clean |
| Secret handling | AGENTS.md section 7 | None | Clean |
| Tech stack and versions | AGENTS.md section 3 | PRD 4.2 "Vue or Svelte" and "Firebase" | Conflicting (C1) |
| Commands | AGENTS.md section 4 | None | Clean |
| Folder structure | AGENTS.md section 5 | None | Clean |
| Coding conventions | AGENTS.md section 6 | None | Clean |
| Boundaries | AGENTS.md section 8 | None | Clean |
| Workflow and definition of done | AGENTS.md sections 9 and 10 | AGENTS.md ALWAYS repeated the check list | Duplicated (D3) |
| Testing and coverage | AGENTS.md sections 6 and 10 | PRD has no coverage requirement | Clean |
| Database and migration rules | AGENTS.md sections 4 and 8 | PRD 4.2 said "relational database" | Clean after C1 |
| Docker and local database | AGENTS.md | None | Clean |
| Git and branching | AGENTS.md | None | Clean |
| Payments and providers | PRD F26 and 3.1 (what); AGENTS.md (provider choice, open) | Wallet rule only in AGENTS.md | Misplaced (C2) |
| Open product questions | PRD 5.3 | AGENTS.md pointed to Q5 for the offline library | Conflicting (G2) |
| Open build questions | AGENTS.md section 3 | None | Gap (G2, G3) |
| Risks, edge cases, milestones | PRD 5.1, 5.2, 5.4 | None | Clean |
| Context file list | PRD 4.3 | AGENTS.md section 2 had 4 rows with different file names | Duplicated (C3) |
| Audit history | Separate file | PRD v0.2 header and closing check | Bloat (B1) |

## 3. Findings

### Conflicts

**C1. PRD 4.2 stack alternatives against AGENTS.md decisions**
- PRD: "React with TypeScript | Supports installable offline web apps through service workers | Vue or Svelte" and "Managed backend service with a relational database, hosted in the region nearest Nigeria" with the alternative "Firebase".
- AGENTS.md: "| PostgreSQL | 18, latest minor 18.7 (my recommendation); local image `postgres:18.7` (tag unverified) | Development database, in Docker |".
- Problem: the PRD offered options that Pamela had already decided against.
- Fix: PRD 4.2 now says "React with TypeScript ... None (decided 17 Dec 2026)" and "Managed backend service with PostgreSQL ... None for the database (PostgreSQL decided 17 Dec 2026)".

**C2. Wallet rule with no PRD scope line**
- AGENTS.md: "Build digital wallet payments such as OPay."
- PRD: "Mobile money payments | Pay for plans by mobile money. | Later". No line exists for digital wallets in PRD 3.1.
- Problem: a scope decision lived only in the agent file.
- Fix: PRD 3.1 gets the row "Digital wallet payments such as OPay | Not in v1; Pamela may consider them later (decided 17 Dec 2026)". AGENTS.md keeps the NEVER rule and points to PRD 3.1.

**C3. The same documents under different names**
- AGENTS.md: "Vaccination schedules; withdrawal drug reference" and three similar merged rows.
- PRD 4.3: "Validated vaccination schedules for cattle" and "Drug information source for withdrawal periods".
- Fix: AGENTS.md has one row, "PRD 4.3 documents (8 files)", marked "Not ready: ask before guessing".

### Duplications

**D1. Card data rule in both files**
- AGENTS.md: "Rule: card data never enters code or storage (PRD 4.1, Security row)."
- PRD 4.1: "VetCare never stores card numbers, which go directly to the payment provider".
- Fix: AGENTS.md now says "Rule: follow the card-data rule in PRD 4.1 (Security row)" and keeps its search check.

**D3. The check list twice in AGENTS.md**
- ALWAYS: "Run `pnpm run lint`, `pnpm run format:check`, `pnpm run typecheck`, `pnpm test --coverage` and `pnpm run build` before declaring a task complete."
- Definition of done: "`pnpm run lint`, `pnpm run format:check`, `pnpm run typecheck` and `pnpm run build` exit 0 with 0 errors."
- Fix: ALWAYS now names the checks and points to section 10, which keeps the commands.

**D4. The TypeScript note stated twice**
- Stack table: "Language; replaces approved 7.0.2 (see note)". Below the table: "Note: every `typescript-eslint` release supports TypeScript only below 6.1.0, so 6.0.3 replaces approved 7.0.2."
- Fix: the table cell says "Language". The note stays once.

### Gaps

**G1. Upload rule points to lines that do not exist** (High)
- AGENTS.md: "Rule: accept only the upload types named in PRD F4, F6 and F11."
- PRD: no line names allowed file types or sizes in 3.2 or 4.1.
- Problem: an agent cannot follow the rule, and could accept any file.
- Fix: new PRD question Q18. The AGENTS.md rule now waits for Q18 and builds no upload type list until it is answered.

**G2. Open questions with wrong or missing owners**
- AGENTS.md: "| Backend, offline library, AI, speech, messaging, payments | Not decided (Q5, Q6, Q7, Q13): ask |".
- PRD Q5: "Can voice transcription run offline on target devices, or is queued transcription acceptable?" No PRD question covers the offline storage library or the messaging provider.
- Fix: AGENTS.md open build items now name the correct Q or say "no PRD question" for each.

**G3. Two Done when checks have no tool**
- PRD F18: "it scores reading grade 8 or lower (Flesch-Kincaid) in 30 of 30 test summaries". PRD 4.1: "Automated scan plus a manual audit".
- AGENTS.md: no line exists in section 3 for a reading-grade scorer or an accessibility scanner.
- Fix: both listed as open build items. Pamela chooses the tools.

**G4. PRD gives no pointer to AGENTS.md**
- PRD 4.2 names technologies but no line exists pointing to AGENTS.md section 3 for the exact choice.
- Fix: a pointer line at the top of 4.2 saying AGENTS.md wins on any conflict.

**G5. No goals or scope row in the AGENTS.md map**
- AGENTS.md pointed to "Working on F4, F7, G1, F23" but had no row for PRD 1.3 or 3.1.
- Fix: new row "PRD goals and scope" for sections 1.3 and 3.1.

### Bloat

**B1. Audit history inside the PRD** (about 40 lines)
- PRD v0.2 opened with "This document version applies fixes FX1 to FX25 from the debate audit to document version 0.1." and a 27-row change log, and ended with a long reliability table.
- Fix: moved to `vetcare-prd-audit-history.md`. The PRD keeps a 3-line version note and a short check table.

**B2. History line in AGENTS.md**
- "Versions marked approved came from me on 17 Dec 2026. I delegated the rest; they were checked for peer and engines fit the same day."
- Fix: shortened to one sentence without the dates.

**B3. Possible moves, not applied (recommendation only)**
- The naming and size rules in AGENTS.md section 6 could live in the ESLint config.
- The migration rules could move to a nested `prisma/AGENTS.md`, and the AI rules to a nested `src/ai/AGENTS.md`.
- Not applied, because Pamela chose one root file and the 11-section structure.

### Trap checks

| Check | Result |
|---|---|
| AGENTS.md copies a PRD requirement | Fail (D1), fixed |
| PRD contains commands, tool versions or coding-agent behavior | Pass |
| An AGENTS.md pointer names a section or ID that does not exist | Pass |
| The two files give different names for the same file | Fail (C3), fixed |
| The same open question is recorded in both files | Pass |
| A PRD Done when has no way to run it | Fail (G3), open |
| An AGENTS.md boundary contradicts the PRD | Pass (C2 was a gap, not a contradiction) |

## 4. Fixes ranked by severity

| Rank | Issue | Severity | Where | Fix | Status |
|---|---|---|---|---|---|
| 1 | G1 | High | PRD 5.3; AGENTS.md section 7 | Add Q18; rule waits for it | Applied; Q18 needs Pamela |
| 2 | C1 | Medium | PRD 4.2 | Remove stale alternatives; say PostgreSQL and React | Applied |
| 3 | G2 | Medium | AGENTS.md section 3 | Correct the Q pointers | Applied |
| 4 | G3 | Medium | AGENTS.md section 3 | List scanner and scorer as open items | Applied; tools need Pamela |
| 5 | C2 | Medium | PRD 3.1; AGENTS.md section 8 | Add scope row; AGENTS.md points to it | Applied |
| 6 | G4 | Medium | PRD 4.2 | Add pointer to AGENTS.md section 3 | Applied |
| 7 | D1 | Low | AGENTS.md section 7 | Point to PRD 4.1 | Applied |
| 8 | C3 | Low | AGENTS.md section 2 | One row pointing to PRD 4.3 | Applied |
| 9 | D3 | Low | AGENTS.md section 8 | Point to section 10 | Applied |
| 10 | G5 | Low | AGENTS.md section 2 | Add goals and scope row | Applied |
| 11 | B1 | Low | PRD header and end | Move history to a separate file | Applied |
| 12 | D4, B2 | Low | AGENTS.md section 3 | Remove repeated note and history line | Applied |

## 5. Change log

| Change | File | Issue |
|---|---|---|
| Replaced the 27-row change log with a 3-line version note | PRD | B1 |
| Shortened the closing reliability table | PRD | B1 |
| Added out-of-scope row for digital wallets | PRD 3.1 | C2 |
| Added pointer to AGENTS.md section 3 | PRD 4.2 | G4 |
| Front end alternative now "None (decided 17 Dec 2026)" | PRD 4.2 | C1 |
| Backend row says PostgreSQL; Firebase removed | PRD 4.2 | C1 |
| Added Q18; M0 now covers Q1 to Q18 | PRD 5.3, 5.4 | G1 |
| Document version 0.3; date 17 Dec 2026 | PRD | Version |
| PRD pointers changed to `docs/vetcare-prd-v0.3.md` (8 places) | AGENTS.md | Version |
| 4 "Not ready" rows became 1; goals and scope row added | AGENTS.md section 2 | C3, G5 |
| Open build items relabelled | AGENTS.md section 3 | G2, G3 |
| Upload rule now waits for Q18 | AGENTS.md section 7 | G1 |
| Card rule and ALWAYS bullet are now pointers | AGENTS.md sections 7, 8 | D1, D3 |
| Wallet bullet points to PRD 3.1; duplicate note and history line trimmed | AGENTS.md | C2, D4, B2 |

Totals for AGENTS.md: 147 lines before, 145 after; 20 lines removed or changed; 18 added or changed.
Decisions moved into the PRD: digital wallets, PostgreSQL and React.
About 40 lines moved out of the PRD into the audit history.

## 6. Decisions still needed from Pamela

1. Q18: allowed upload file types and sizes. The deadline of 12 Feb 2027 is proposed.
2. Tools for the accessibility scan and the reading-grade score.
3. Whether to add PRD questions for the offline storage library and the messaging provider.
4. The self-update policy for AGENTS.md.
5. Export `vetcare-prd-v0.3.md` and `vetcare-prd-audit-history.md` to the repo `docs/` folder.
