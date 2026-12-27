
VetCare Product Debate

## Round 1: Layer by layer

### Layer 1: Product Snapshot

- **Ada:** "Share of registered cattle with at least 1 digital health record" (1.3, G1). A registered animal has a record because it was registered, so the goal cannot fail. **FX1** (Pamela, Blocker): the denominator becomes the pilot facility's headcount list, supplied by the facility operations lead on launch day. Unregistered animals count as having no record.
- **Completeness Auditor:** "To be measured" (1.3, G2 baseline). It has no date and no method. **FX13** (Ada, Major): "Measured by 26 Feb 2027 from the pilot site's last 3 months of vaccination and follow-up dates". G1's baseline is measured the same way, from a sample of 100 animals.
- **Dr. Amara:** "recorded as completed within 48 hours of their scheduled date" (G2). A vet with no signal syncs days later, so it is unclear whether the clock stops at entry on the device or at upload. **FX13**: add "using the time the vet entered it on the device".
- **Testability Auditor:** "Share of registered vets who create or edit at least 1 record in a calendar week" (G3). With 2 vets at the pilot, 70% means 2 of 2. **FX19** (Ada, Minor): report the number of registered vets beside the percentage, and report a count when fewer than 5 are registered (assumption A12).

### Layer 2: Who

- **Dr. Amara:** "Records a treatment by voice" (Journey C, step 3) against "Saving is blocked unless drug, dose, date and administrator are filled" (F9). Offline, the transcript does not exist yet, so she cannot confirm it. **FX5** (Technical lead, Major): voice fills free-text notes only, and drug, dose, date and administrator are typed or picked.
- **Ada:** "No line exists for a Farm Administrator persona in 2.1", but F3 says "Farm Administrator (manages the farm, invites vets, views and exports records)". **FX2** (Pamela, Blocker): the Farm Administrator is a veterinarian account with extra rights.
- **Tunde:** "PDF and share link created in one tap" (Journey A, step 6). No line exists in 4.1 Privacy for who can open a share link. **FX20** (Tunde, Major): a share link shows one document, expires after 30 days (assumption) and is revocable in 2 taps. New Q17.
- **Consistency Auditor:** "Certificate is created offline as a PDF" (Journey C, step 4) against "Every certificate has a unique reference number" (F23). Two offline devices can issue the same number. **FX9** (Technical lead, Major).

### Layer 3: What are we building?

- **Consistency Auditor:** "A vet or staff member records drug, dose, route, date and time" (F9) and "Vets, staff with permission" (S11) against "Farmer and farm worker logins" (3.1, Out of scope). **FX2** (Pamela, Blocker): staff do not sign in, the vet records the treatment, and "administered by" is a typed or picked name.
- **Ada:** "Free tier: up to 10 cattle on 1 farm." (F26) against "a feedlot and breeding facility with about 2,000 cattle" (Persona B). The pilot site cannot register its herd. **FX3** (Pamela, Blocker): pilot sites use a pilot plan with no cattle or farm limit from 7 Jun to 6 Aug 2027.
- **Tunde:** "Records are never permanently deleted." (F25) against "a vet's data is exported or deleted within 30 days of request" (4.1 Privacy). **FX6** (Tunde, Major): users cannot delete records, but a verified deletion request removes a vet's data within 30 days except records that must be kept by law (retention period in Q11).
- **Tunde:** "A vet signs up with email or phone number and stays signed in on the device for 30 days." (F1) has no licence step, while Q1 asks "How is a vet's licence verified at sign-up?". **FX4** (Pamela, Major): the licence number is captured at sign-up, and until a platform administrator verifies it the account can view but not create records.
- **Clinical Safety Auditor:** AI rule 4 forbids "state a diagnosis as fact" (3.3). That allows "likely pneumonia". **FX11** (Tunde, Major): forbid stating or implying a diagnosis, and allow only the words "possible condition to investigate".
- **Clinical Safety Auditor:** "VetCare calculates the earliest safe date" (F10) claims safety. **FX24** (Validating vet, Minor): "calculates the date the withdrawal period ends, from the days the vet entered".
- **Daniel:** "online push notifications arrive within 5 minutes of schedule" (F16) against "iOS 15 and newer" (4.1). Web push on iOS needs 16.4 or newer (to verify in discovery). **FX15** (Technical lead, Minor): below iOS 16.4, reminders appear in the task list only.
- **Testability Auditor:** "printed on A4 it is legible" (F22), "A plain-language summary" (F18) and "all fields from the template approved by the pilot vet" (F23). The F23 template is "To be provided" in 4.3. **FX16** (Minor): body text of 10 pt or larger, reading grade 8 or lower, and F23's fields listed in the line itself.
- **Ada:** "No line exists for calf or breeding records in 3.1 or 3.2", yet the Snapshot says "One commercial feedlot and breeding facility (to be named)". **FX10** (Pamela, Major): new Q14, because adding calf records changes scope.
- **Consistency Auditor:** "No line exists for flows covering F3, F12, F16, F18 or F25 in 3.4 Main flows." **FX14** (Ada, Minor): add flows 7 to 11.

### Layer 4: How should it be built?

- **Daniel:** the edge case says "data on the device is encrypted and behind the app lock" (5.2), but the 4.1 Security row has no device-encryption rule. **FX7** (Technical lead, Major): add "inspecting the device's raw storage shows no readable record text".
- **Tunde:** No line exists in 4.1 Privacy for voice recording retention, although F11 stores audio. **FX8** (Tunde, Major): recordings are deleted 30 days after the vet confirms the transcript (assumption, new Q15).
- **Dr. Amara:** "Installed app files are 50 MB or less, excluding photos and cached records" (4.1 Storage). Cached data is uncapped on a 2 GB phone. **FX21** (Technical lead, Minor): cap cached records and photos at 500 MB (assumption A11).
- **Completeness Auditor:** the 4.3 table has "Status | To be provided" but no owner or due date. **FX17** (Pamela, Minor): add both columns.
- **Daniel:** "daily backups; a restore test each quarter" (4.1 Reliability) has no recovery time. **FX18** (Technical lead, Minor): "service restored within 4 hours of an outage" (assumption A10).

### Layer 5: When and What if

- **Ada:** Q3's owner is "Validating vet" and the Snapshot says "(to be named)". Nobody owns the 12 Feb 2027 deadlines. **FX12** (Pamela, Major): new Q16, naming the validating vet, technical lead and legal advisor by 8 Jan 2027.
- **Daniel:** No line exists in 5.1 for a build-schedule risk, while M1 holds 21 Must features in "13 weeks". **FX22** (Pamela, Major): add R13 with build order F24, F4, F7, F9 first and a checkpoint on 16 Apr 2027.
- **Consistency Auditor:** the document's own check says "Pass after fixes", yet 3.1 still reads "Keeps the clinical content small enough to validate". The check was wrong. **FX16** (Minor).
- **Tunde:** No line exists in 5.2 for a vet who leaves a farm, while Q11 asks "Who owns the records when a vet leaves a farm". **FX23** (Pamela, Minor): add the edge case, with the final rule set in Q11.

## Round 2: Cross-examination

### Conflict 1: Ada vs Dr. Amara on calf records (FX10)

- *Dr. Amara:* "One commercial feedlot and breeding facility (to be named)" (1.1). A breeding site gets calves, and each needs a dam link. Without it the pilot cannot reach 90% of the herd.
- *Ada:* "Cattle only" (1.1) was your scope and G1 counts headcount, not births. Calving records are a new feature family.
- *Dr. Amara:* the headcount list changes every week at a breeding site.
- *Ada:* then Pamela decides. **DECISION FOR PAMELA:** Q14, deadline 15 Jan 2027, owner Pamela with the facility operations lead.

### Conflict 2: Daniel vs Tunde on who owns data protection (FX7, FX8)

- *Daniel:* "data on the device is encrypted and behind the app lock" (5.2). I own protection, and I will not test a claim that has no rule.
- *Tunde:* "No line exists in 4.1 Privacy for voice recording retention." Protection without a deletion rule still keeps recordings forever.
- *Daniel:* the retention rule is yours, and the encryption test is mine.
- *Tunde:* agreed split. **Agreed fix:** Daniel owns FX7, Tunde owns FX8 and FX20.

### Conflict 3: Ada vs Tunde on F20 (FX25)

- *Tunde:* "Should" on F20, "AI symptom summary and condition highlights". A suggested condition can be read as a diagnosis. Move it to Later.
- *Ada:* the pilot vets asked for symptom guidance, and "Should" already means it is not on the Must list.
- *Tunde:* then it ships only after the panel passes it.
- *Ada:* **Agreed fix:** F20 moves to Later automatically if the clinical panel misses its pass mark by 28 May 2027.

### Conflict 4: Dr. Amara vs Ada on staff treatments (FX2)

- *Dr. Amara:* "Vets, staff with permission" (S11). Farm hands treat animals when I am away, and I need their entries.
- *Ada:* "Farmer and farm worker logins" are out of scope, and you cannot attribute an entry to a verified author otherwise.
- *Dr. Amara:* I then type it later and lose the time.
- *Ada:* **Agreed fix:** the vet records it, the "administered by" name identifies who treated, and the existing late-entry label (5.2) marks entries over 48 hours old.

### Conflict 5: Dr. Amara vs Daniel on voice offline (FX5)

- *Dr. Amara:* "Records a treatment by voice" (Journey C). I want to speak the whole record.
- *Daniel:* "no dictated text is saved until the vet confirms it" (F11). Offline, nothing can be confirmed.
- *Dr. Amara:* I would accept a pending label.
- *Daniel:* **Agreed fix:** a voice note attaches to the record with "Transcript pending" until sync. The structured fields stay typed or picked.

## Round 3: Auditor tables

### Completeness Auditor

| Finding | Quote | Fix | Severity |
|---|---|---|---|
| Baselines have no date | "To be measured" (1.3) | FX13 | Major |
| Unnamed owners | "Validating vet" (Q3) | FX12 | Major |
| Linked files have no owner or due date | "To be provided" (4.3) | FX17 | Minor |
| Calf records neither in nor out of scope | "No line exists" (3.1) | FX10, Q14 | Major |

### Testability Auditor

| Finding | Quote | Fix | Severity |
|---|---|---|---|
| Untestable legibility | "printed on A4 it is legible" (F22) | FX16 | Minor |
| Undefined plain language | "A plain-language summary" (F18) | FX16 | Minor |
| Depends on a missing document | "the template approved by the pilot vet" (F23) | FX9 | Major |
| Vague word in scope table | "small enough to validate" (3.1) | FX16 | Minor |

### Consistency Auditor

| Finding | Quote | Fix | Severity |
|---|---|---|---|
| Staff entries against no worker logins | "Vets, staff with permission" (S11) | FX2 | Blocker |
| Pilot herd against free tier | "up to 10 cattle on 1 farm" (F26) | FX3 | Blocker |
| Retention against deletion | "never permanently deleted" (F25) | FX6 | Major |
| Flows missing | "No line exists" (3.4) | FX14 | Minor |
| Own check wrong | "Pass after fixes" (Reliability Check) | FX16 | Minor |

### Clinical Safety and Compliance Auditor

| Finding | Quote | Fix | Severity |
|---|---|---|---|
| Diagnosis loophole | "state a diagnosis as fact" (3.3, rule 4) | FX11 | Major |
| Safety claim in a calculation | "earliest safe date" (F10) | FX24 | Minor |
| Unnamed clinical panel | "a clinical panel rates 90% or more" (F20) | FX12 | Major |
| AI symptom feature has no stop rule | "Should" (F20) | FX25 | Minor |

## Scorecard

| Layer | Rating | Reason |
|---|---|---|
| 1 Product Snapshot | Weak | "Share of registered cattle with at least 1 digital health record" cannot fail (FX1 Blocker) |
| 2 Who | Weak | "Records a treatment by voice" conflicts with F9 required fields (FX5 Major) |
| 3 What | Weak | "Vets, staff with permission" conflicts with 3.1 (FX2 Blocker) |
| 4 How | Weak | "data on the device is encrypted" has no matching quality rule (FX7 Major) |
| 5 When and What if | Weak | "Validating vet" names no person (FX12 Major) |

No layer is Missing, because every required part exists.

## Reliability Check

| Rule | Result | Evidence |
|---|---|---|
| R1 Every feature has a Done when | Pass | F1 to F32 all have one |
| R2 No vague words | **Fail** | 'enough' in "Keeps the clinical content small enough to validate" (3.1). My earlier check marked this Pass, and that was a mistake |
| R3 Layers in order | Pass | Layers 1 to 5 appear in order |
| R4 No code, no database design | Pass | Technology names appear only as choices in 4.2 |
| R5 Every Done when is testable | **Fail** | "printed on A4 it is legible" (F22); "A plain-language summary" (F18); F23's template is "To be provided" |
| R6 Offline marking | Pass | Every feature row has an Offline value |
| R7 Repeated figures match | Pass | 48 hours, 1 MB, 50 MB, 10 cattle, 7 days, 60 days and week 13 match everywhere |
| R8 AI rules | **Fail** | Rule 4 forbids only "state a diagnosis as fact" |

## Ranked Fixes (top 10)

| Rank | Fix | Section | Severity | Owner | Exact change | Raised by |
|---|---|---|---|---|---|---|
| 1 | FX1 | 1.3 G1 | Blocker | Pamela | Denominator becomes the facility headcount list given on launch day | Ada, Completeness |
| 2 | FX2 | F9, S11, F3 | Blocker | Pamela | Staff do not sign in; the vet records treatments; Farm Administrator is a vet account | Consistency, Ada, Dr. Amara |
| 3 | FX3 | F26 | Blocker | Pamela | Pilot plan with no cattle or farm limit, 7 Jun to 6 Aug 2027 | Ada, Consistency |
| 4 | FX5 | F11, Journey C | Major | Technical lead | Voice fills notes only; "Transcript pending" until sync | Dr. Amara, Daniel, Consistency |
| 5 | FX6 | F25 | Major | Tunde | Verified deletion request removes a vet's data within 30 days, except records kept by law | Tunde, Daniel, Consistency |
| 6 | FX11 | 3.3 rule 4 | Major | Tunde | Forbid stating or implying a diagnosis | Clinical Auditor, Tunde, Testability |
| 7 | FX4 | F1 | Major | Pamela | Licence number captured; unverified accounts cannot create records | Tunde, Completeness |
| 8 | FX7 | 4.1 Security | Major | Technical lead | Device storage shows no readable record text | Daniel, Consistency |
| 9 | FX9 | F23 | Major | Technical lead | Reference number from account, device and running count; fields listed in the line | Daniel, Testability, Consistency |
| 10 | FX10 | 3.1, 5.3 | Major | Pamela | New Q14 on calf and breeding records, due 15 Jan 2027 | Ada, Dr. Amara, Completeness |

Fixes FX8, FX12 to FX25 also go into v0.2 and appear in its change log.

## Final Verdict

**NOT READY TO BUILD.** What blocks it:

1. Three open Blockers: FX1, FX2 and FX3.
2. Three reliability failures: R2, R5 and R8.
3. No layer is Missing.