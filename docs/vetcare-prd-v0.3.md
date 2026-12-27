# VetCare PRD v1.0 MVP: Document Version 0.3

Product owner: Pamela | Product version: v1.0 (MVP) | Document version: 0.3 | Date: 17 December 2026

## Layer 1: Product Snapshot

### 1.1 Snapshot

| Item | Detail |
|---|---|
| Name | VetCare |
| Description | A standalone veterinary care management platform for licensed veterinarians. It manages cattle health records, clinical assessments, diagnoses, treatments, vaccinations, follow-ups and veterinary reports. |
| Version | v1.0 (MVP) |
| Date | 17 December 2026 |
| Owner | Pamela (Product Owner) |
| Stakeholders (assumed) | A licensed veterinarian for clinical validation, a technical lead and a legal advisor (all to be named by 8 Jan 2027, Q16); the pilot facility operations lead (to be named) |
| Pilot site | One commercial feedlot and breeding facility (to be named) |
| Livestock | Cattle only |
| Language | English only |
| Platform | Responsive progressive web app (PWA) for laptops, tablets and smartphones |

### 1.2 The Problem

1. **Scattered health histories.** A vet is asked for a bull's last three treatments before a sale. The answer sits in a paper notebook at the pen, a WhatsApp thread with the farm manager and the vet's memory. Finding it takes a phone call or a trip to the farm, and sometimes the answer cannot be found.
2. **Missed vaccinations and follow-ups.** A herd of 400 steers is due for a booster. The due date is written on a wall calendar at one site, the vet covers 12 other farms, and the visit is missed. The gap is discovered only when animals fall sick.
3. **Incomplete treatment records.** A farm hand gives a treatment while the vet is away. The note says the drug name but not the dose, the date or who gave it. The vet cannot confirm whether the animal is still inside its withdrawal period before the animal is sold.
4. **Weight changes go unseen.** A vet is asked whether a steer has gained or lost weight since last month. The weights sit in a notebook or a WhatsApp message, nobody has worked out the change, and the answer is a guess.

### 1.3 The Goals

| ID | Goal | Metric | Target | Baseline | Time frame |
|---|---|---|---|---|---|
| G1 | Digitise cattle health records | Share of cattle on the pilot facility's headcount list (supplied by the facility operations lead on launch day) with at least 1 digital health record | 90% | Measured by 26 Feb 2027 from a sample of 100 animals' paper and WhatsApp records (assumed 0% digital at the pilot site) | Within 60 days of launch at each site |
| G2 | Stop missed vaccinations and follow-ups | Share of scheduled vaccinations and follow-ups recorded as completed within 48 hours of their scheduled date, using the time the vet entered it on the device (48 hours is an assumption to validate) | 95% | Measured by 26 Feb 2027 from the pilot site's last 3 months of vaccination and follow-up dates | Measured monthly from launch |
| G3 | Keep veterinarians using the product | Share of registered vets who create or edit at least 1 record in a calendar week, reported with the number of registered vets; with fewer than 5 registered vets it is reported as a count (assumption A12) | 70% | Not applicable (new product) | In week 13 after launch (day 90) |

## Layer 2: Who

### 2.1 Target Users

A typical user manages 5 to 5,000 cattle across 1 to 30 farms. Farm owners and farm workers do not log in during v1 (see 3.1).

**Persona A: Dr. Amina Bello, Independent Livestock Veterinarian**
- Role: runs her own practice and visits 10 to 30 farms in rotation.
- Context: drives between farms, uses a smartphone and a laptop at home.
- Daily reality: records live in notebooks, photos and WhatsApp messages. Each client expects a history on request.
- Tech comfort: high. Uses messaging, spreadsheets and banking apps daily.
- Goals: open any client's animal history in seconds before a visit; send clients certificates and reports that look professional.
- Frustrations: re-typing notes at night, losing track of which client is due for what.

**Persona B: Dr. Emeka Okafor, Commercial Farm Veterinarian**
- Role: full-time vet at a feedlot and breeding facility with about 2,000 cattle.
- Context: works with a team of farm hands and often manages whole pens at once.
- Daily reality: vaccination campaigns, pen-level health checks, treatments given by staff under his instruction.
- Tech comfort: medium to high. Uses a tablet in the field and a desktop in the office.
- Goals: group-level actions, herd vaccination status at a glance, a full audit of who treated what.
- Frustrations: incomplete treatment notes from staff, no single view of withdrawal periods before sales.

**Persona C: Dr. Musa Danjuma, Rural Veterinary Practitioner**
- Role: serves livestock farmers in remote communities, often 2 to 4 hours from a town.
- Context: weak or no mobile data for days at a time, unreliable electricity, a mid-range Android phone with 2 GB of RAM.
- Daily reality: examines animals outdoors with muddy hands, so typing is hard.
- Tech comfort: medium. Uses WhatsApp and phone calls daily.
- Goals: record everything in the field without a connection; sync when back in range.
- Frustrations: tools that need internet, lost notes, slow apps on low-cost phones.

### 2.2 User Journeys

**Journey A (Amina): prepare for and record a farm visit**

| Step | What Amina does | What she feels | How VetCare helps |
|---|---|---|---|
| 1 | Opens the daily task list at 7:00 | Uncertain about the day | Shows today's due vaccinations and follow-ups grouped by farm |
| 2 | Opens a client's herd before leaving | Wants to be prepared | AI summary of each flagged animal's history, linked to source records |
| 3 | Examines a sick cow and dictates findings | Hands are busy | Voice input turns speech into editable text |
| 4 | Records the treatment and withdrawal days | Cautious about accuracy | Required fields prevent incomplete entries; the withdrawal end date is calculated |
| 5 | Reviews the AI-drafted visit report and approves it | In control | Draft is marked AI-generated until she approves |
| 6 | Sends the report to the client | Professional | PDF and share link created in one tap |

**Journey B (Emeka): run a herd vaccination campaign**

| Step | What Emeka does | What he feels | How VetCare helps |
|---|---|---|---|
| 1 | Opens herd vaccination status | Wants the full picture | Counts of vaccinated, due in 14 days and overdue per herd |
| 2 | Taps the overdue count | Focused | Lists each overdue animal |
| 3 | Selects a pen of 200 and records one vaccination | Relieved | One action records product, batch number, expiry date, date and staff name |
| 4 | Schedules the booster | In control | Follow-up due dates created for the whole group |
| 5 | Prints the herd vaccination report | Confident | Report matches the records exactly |

**Journey C (Musa): record care with no connection (low-connectivity journey set)**

| Step | What Musa does | What he feels | How VetCare helps |
|---|---|---|---|
| 1 | Before leaving town, opens the app on Wi-Fi | Prepared | App has already stored his farms, herds and tasks for offline use |
| 2 | In a remote village, registers 3 new cattle | Unsure whether it saved | A visible badge shows 'Saved on this device, waiting to sync' |
| 3 | Records a treatment: picks the drug, types the dose and adds a voice note | Hands are busy | The voice note is stored and shows 'Transcript pending' until the connection returns |
| 4 | Generates a health certificate for a sale | Needs to finish on site | Certificate is created offline as a PDF |
| 5 | Returns to town and reconnects | Hopeful | Sync runs automatically in under 60 seconds; a summary shows what uploaded |
| 6 | Two of his edits conflict with an edit made by a colleague | Worried about losing data | Both versions are kept and he picks one |

## Layer 3: What are we building?

### 3.1 Scope

**In scope (v1.0)**
- Veterinarian-only accounts for managing cattle health records.
- Individual cattle and herd or group records.
- Clinical assessments, diagnoses, treatments, withdrawal tracking.
- Weight records for individual cattle, weight history, average daily gain (ADG), a numbers-only weight progress report and AI weight progress reports.
- Vaccination schedules, recording and herd vaccination status.
- Follow-up scheduling and tracking.
- AI for history summaries, visit report drafts, symptom summaries for vet review and reminder wording.
- Voice input.
- Reports and printable or shareable health certificates.
- Offline use with automatic sync.
- Free tier and paid plans, with payment by card, USSD or bank transfer.

**Out of scope (v1.0)**

| Item | Reason |
|---|---|
| Farmer and farm worker logins | v1 targets licensed vets; clinical records need a verified author |
| Species other than cattle | Limits v1 clinical content to 1 species so a licensed vet can validate all of it before the pilot |
| Automated diagnosis or drug dose advice | Clinical decisions stay with licensed vets |
| Feeding, treatment or management advice from weight history | Those decisions stay with licensed vets |
| Bulk weighing sessions | Not needed for v1; each animal's weight is recorded one at a time (decided 20 Dec 2026) |
| Languages other than English | Focus on one validated language for the pilot |
| Mobile money payments | Card, USSD and bank transfer cover the pilot's payment needs; mobile money needs a further provider integration |
| Digital wallet payments such as OPay | Not in v1; Pamela may consider them later (decided 17 Dec 2026) |
| Native iOS or Android apps | The PWA covers all devices with one codebase |
| Direct RFID reader integration | Hardware testing is needed first; v1 accepts RFID numbers typed or entered by keyboard-style readers |
| Marketplace, drug sales and telemedicine | Not part of the problem being solved |
| Calf and breeding records | Undecided: see Q14 in 5.3 |

### 3.2 Features

Offline column: Yes means the feature works fully offline; Partial means part of it works offline (stated in the row); No means a connection is required.

**A. Accounts and access**

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F1 | Vet account and sign-in | A vet signs up with email or phone number and enters a licence number. The vet stays signed in on the device for 30 days. Until a platform administrator marks the licence verified, the account can view but not create records (interim rule for the pilot; the final method is decided in Q1). | Must | Yes (after first sign-in) | A new vet finishes sign-up in under 3 minutes in a test with 5 vets; a signed-in vet opens the app in airplane mode and sees their data; wrong passwords are rejected in 100% of tests; an unverified account is blocked from creating records in 10 out of 10 tests. |
| F2 | Farm and client management | A vet adds farms or clients and links cattle and herds to a farm. One vet manages 1 to 30 farms. | Must | Yes | A vet creates 30 farms and switches between any two in 2 taps or fewer; every animal belongs to exactly 1 farm at a time. |
| F3 | Roles and permissions | Roles: Veterinarian, Farm Administrator (a veterinarian account that also manages the farm, invites vets, views and exports records), Platform Administrator. | Must | No | A permission matrix is approved before build; 20 role-action test cases give 0 wrong results. |

**B. Animal records**

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F4 | Cattle registration | Register an animal with ear tag number, body markings, brand mark, RFID number (typed or entered by a keyboard-style reader), breed, sex, birth date or estimated age, photos, farm and herd. | Must | Yes | A vet registers an animal in 90 seconds or less with 5 required fields (an identifier, farm, sex, breed, age); a duplicate tag within a farm triggers a warning and is blocked; works in airplane mode. |
| F5 | Herd and group management | Create herds or groups, move animals between them and apply one action to a whole group. | Must | Yes | A vet creates a group of 200 animals and records 1 vaccination for all in a single action; every move between groups appears in each animal's history. |
| F6 | Bulk import | Import animals from a spreadsheet file. | Should | No | A file of 500 rows imports with a row-by-row error list; at least 99% of valid rows import; each invalid row is listed with the reason. |
| F7 | Animal health history timeline | A single time-ordered list of every assessment, diagnosis, treatment, vaccination, follow-up and weight for an animal. | Must | Yes | A record with 100 events shows the latest 20 in 2 seconds or less on an Android phone with 2 GB of RAM; events filter by type; every event shows its date and the vet's name; weight records (F33) appear with the weight in kg, the date and time and the vet's name. |
| F33 | Weight records | A vet records the weight of one animal in kilograms (kg) with the date and time of the weighing. VetCare keeps every record, shows the animal's weight history, and shows the actual change in kg between each weight and the one before it, marked as a gain or a loss. A valid weight is from 1.0 kg to 2,000.0 kg with at most 1 decimal place, and has a date and time that is not in the future; zero, negative and out-of-range values are rejected. When a new weight differs from the animal's previous weight by more than 20%, VetCare shows a warning that does not block saving, and the vet can review and confirm the entry. VetCare calculates average daily gain (ADG) in kg per day only when 2 valid weights are at least 24 hours apart: ADG between 2 weights is the later weight minus the earlier weight, divided by the days between their dates and times, and ADG for a period uses the first and last valid weight in it. For a shorter gap VetCare shows the weight difference and marks ADG unavailable. VetCare applies no label such as 'little change': the vet sees the actual figures. A weight entered in a clinical assessment (F8) is the same record, linked to that assessment, with its date and time; it appears once in the history. Weight records are events in the animal's timeline (F7). | Must | Yes | A vet records a weight in 30 seconds or less with 3 required fields (animal, weight in kg, date and time); in a test of 8 entries, 0 kg, a negative value, 0.9 kg, 2,000.1 kg, a value with 2 decimal places and a future date and time are each rejected with a message and nothing is saved, while 1.0 kg and 2,000.0 kg are accepted; a new weight that differs from the previous weight by more than 20% shows a warning that does not block saving, and in a test of 10 pairs the warning appears for each pair above 20% and for none at 20% or below; a history of 100 weights shows in 2 seconds or less on an Android phone with 2 GB of RAM, each row with the weight, the date and time, the change since the previous weight marked as gain or loss, and the vet's name; in a test of 20 animals the change and ADG figures match a hand calculation 20 out of 20 times; in a test of 10 pairs, 2 weights 23 hours apart show the difference and 'ADG unavailable' and 2 weights 24 hours apart show ADG; an animal with 1 valid weight shows 'Needs 2 weights' in place of ADG; a weight saved in airplane mode shows in the history at once and syncs after reconnection with 0 lost records in a test of 10 weights; editing a weight keeps the previous value in the audit trail (F25). |

**C. Clinical care**

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F8 | Clinical assessment record | A vet records reported symptoms, examination findings (temperature, body condition score, optional weight, which creates a linked F33 weight record), diagnosis, notes and photos. | Must | Yes | A vet saves a complete assessment in 3 minutes or less; the diagnosis field accepts only text typed, dictated or confirmed by the vet; the assessment saves offline and syncs later; a weight entered in an assessment creates 1 linked F33 record with the assessment's date and time and a link to the assessment, follows the F33 limits and jump warning, and stores no second weight; correcting it in either place changes the one record and keeps the previous value in the audit trail (F25). |
| F9 | Treatment record | A vet records drug, dose, route, date and time, who administered it (a name typed or picked from a list; staff do not sign in), duration and the prescribing vet. | Must | Yes | Saving is blocked unless drug, dose, date and administrator are filled; every record shows who administered it; 100% of treatment records link to an animal or group. |
| F10 | Withdrawal period tracking | The vet enters withdrawal days (meat and milk) with each treatment. VetCare calculates the date the withdrawal period ends, from the days the vet entered, and flags animals still inside the period. | Must | Yes | For 10 test treatments, the calculated dates match a manual check 10 out of 10 times; animals inside the period show a red flag in lists and on certificates; VetCare never suggests a withdrawal period itself. |
| F11 | Voice input | A vet dictates notes in assessments, treatments and reports. Voice fills free-text note fields only: drug, dose, date and administrator are typed or picked, never dictated. Speech is turned into text that the vet edits and confirms before it becomes part of the record. | Must | Partial (audio is recorded offline; text is produced after reconnection) | On a test set of 20 English dictations recorded with farm background noise, word accuracy is 90% or higher; no dictated text is saved until the vet confirms it; a treatment saves offline with typed or picked required fields and a voice note that shows 'Transcript pending' until sync; queued audio is transcribed within 5 minutes of reconnection. |

**D. Vaccinations and follow-up care**

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F12 | Vaccination schedules | A vet creates schedule templates (vaccine, interval, trigger such as age) and applies them to animals or herds. VetCare ships no clinical schedules in v1 unless a licensed vet has validated them. | Must | Yes | A schedule applied to a herd of 200 creates due dates for every animal; editing a template changes future doses only. |
| F13 | Vaccination recording | Record product, batch number, expiry date, date given, who administered it, for one animal or a group. | Must | Yes | A group vaccination for 200 animals saves in 1 minute or less; batch number and expiry date are required; an expired vaccine shows a warning. |
| F14 | Herd vaccination status | A dashboard showing, per herd, how many animals are vaccinated, due within 14 days and overdue. | Must | Yes | Counts match the underlying records in 100% of a 500-animal test set; tapping a count lists those animals. |
| F15 | Follow-up care tracking | A vet schedules follow-up visits linked to a case. Status: scheduled, done, missed, cancelled. | Must | Yes | An overdue follow-up shows in red on the dashboard within 1 minute of its due time; marking one done requires an outcome note. |
| F16 | In-app reminders and daily task list | A daily list and notifications for due vaccinations, follow-ups and ending withdrawal periods. | Must | Partial (the list works offline; push notifications need a connection; on iOS before 16.4 push is unavailable and reminders appear in the task list only, to verify in M0) | In a test of 100 due items, 95 or more appear in the list on the due date; online push notifications arrive within 5 minutes of schedule on supported devices; a vet can snooze or complete each item. |
| F17 | SMS and WhatsApp reminders | Reminders sent to the vet's phone by SMS or WhatsApp. | Should | No | In a test of 100 messages, 95 or more are delivered within 5 minutes; the cost per message is shown before the vet turns the feature on; a vet can opt out in 2 taps. |

**E. AI assistance** (rules in 3.3)

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F18 | AI health history summary | A summary of one animal's or one herd's history, written at a reading grade of 8 or lower, for the vet to review. | Must | No (the last summary stays viewable offline) | A summary for up to 100 events is produced in 10 seconds or less; it scores reading grade 8 or lower (Flesch-Kincaid) in 30 of 30 test summaries; every statement links to its source record; a vet panel finds 0 statements unsupported by the record in 30 summaries. |
| F19 | AI visit report draft | VetCare drafts a visit report from the vet's findings, treatments and voice notes. The vet edits and approves it. | Must | No | A draft appears in 15 seconds or less; the report cannot be shared or exported until the vet taps Approve; the draft is labelled AI-generated until approved; in 20 test drafts, 0 contain a diagnosis or dose the vet did not enter. |
| F20 | AI symptom summary and condition highlights | VetCare summarises reported symptoms and lists possible conditions to investigate, for vet review only. | Should | No | Output carries the label 'For veterinary review. Not a diagnosis.'; it lists at most 5 conditions, each with the recorded signs that match; a clinical panel rates 90% or more of 50 test cases as 'reasonable to consider'; no drug or dose ever appears; if the panel misses this pass mark by 28 May 2027, F20 moves to Later. |
| F21 | Daily task digest | AI writes a short plain-language summary of the day's tasks from the task list. | Should | No | The digest lists 100% of the day's due items and no item that is not due, checked on 20 test days. |
| F34 | AI weight progress report | The vet picks an animal and a period (a start date and an end date). VetCare calculates the figures from the recorded weights using the F33 rules: starting weight, latest weight, total change in kg, ADG in kg per day when it is available, and the actual difference in each interval between weights, shown as a gain or a loss. The AI then writes a short explanation of the weight history and trend in simple language for the vet to review, using only those figures and the recorded weights. When 2 periods each hold at least 2 valid weights, the vet can compare them. The calculated figures and the AI explanation appear in separate, labelled parts. The AI does not label a change as small, large or normal: the vet sees the actual figures. F18 lists weights as recorded events and calculates no trends. The numbers-only weight progress report is a separate report in F22; F34 is the AI report for vet review. Rules: 3.3 rule 12. | Should | No (a generated report stays viewable offline) | For a period with at least 2 valid weights, the report shows starting weight, latest weight, total change and, when 2 valid weights are at least 24 hours apart, ADG, and in 20 of 20 test animals these figures match a hand calculation; when ADG is unavailable the report shows the difference and says ADG is unavailable; the figures sit under the heading 'Calculated figures' and the AI text under 'AI explanation', which is labelled AI-generated until the vet taps Approve; the report cannot be shared or exported until the vet taps Approve; each interval is shown with its actual difference in kg and a gain or loss from the sign of that difference in 20 of 20 test cases, and no interval is labelled little, small, large or normal; in 20 test reports, 0 contain a weight, date or figure that is not in the animal's records or the calculated figures; with fewer than 2 valid weights in the period, the report says 'Too few weights to report a trend' and shows no ADG, trend or comparison in 10 of 10 tests; a comparison of 2 periods is refused, naming the period with too few weights, when either has fewer than 2 valid weights; the report scores reading grade 8 or lower (Flesch-Kincaid) in 20 of 20 test reports; a vet panel finds 0 diagnoses and 0 feeding, treatment or management recommendations in 30 test reports. |

**F. Reports and certificates**

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F22 | Reports | Six reports: individual animal health history (including weight records), weight progress report (numbers only, no AI: for a chosen period, starting weight, latest weight, total change, ADG when available and the difference in each interval), herd vaccination status, treatment and withdrawal report, clinical visit report, herd health summary. | Must | Yes (sharing needs a connection) | Each report is produced in 10 seconds or less for 500 animals; printed on A4 all text is 10 pt or larger; figures match the records in 100% of a test set; the weight progress report for 1 animal with 100 weights is produced in 10 seconds or less, and its figures match F33 in 100% of a test set. |
| F23 | Health certificate | A printable and shareable certificate for an animal or group: identification, vaccinations, treatments, withdrawal status, vet name and date. | Must | Yes (generation); sharing needs a connection | Every certificate has a unique reference number built from the vet's account code, the device code and a running count, so 2 devices offline never repeat a number (test: 2 offline devices make 50 certificates each, 0 duplicates after sync); every certificate shows animal identifier, breed, sex, age, vaccinations (product, batch number, date), treatments (drug, date), withdrawal status, vet name, licence number and date; creating one for an animal inside a withdrawal period is blocked unless the vet records an override reason; the PDF and link open on WhatsApp on Android and iOS. |

**G. Platform**

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F24 | Offline mode and sync | All Must features marked Yes work without a connection and sync automatically when it returns. | Must | Yes | With airplane mode on for 7 days, no data is lost; a sync of 100 changes uses under 1 MB; sync finishes within 60 seconds on a 3G-speed connection; when two edits hit the same field, both versions are kept and the vet chooses, with 0 silent overwrites. |
| F25 | Audit trail | Every creation, edit and deletion records who, when and the previous value. Users cannot permanently delete records. A verified data-deletion request removes a vet's data within 30 days, except records that must be kept by law (retention period decided in Q11). | Must | Yes | 100% of edits in a 50-edit test appear in the log; a vet can open an animal's change history; a Farm Administrator can restore a deleted record within 30 days; in a deletion-request test, 100% of a test vet's records not marked as kept by law are removed within 30 days. |
| F26 | Plans and billing | Free tier: up to 10 cattle on 1 farm. The paid structure has 3 plans: Free, Standard (11 to 500 cattle, up to 5 farms) and Enterprise (more than 500 cattle, flexible farm limit). Approved monthly prices: Standard is ₦15,000 per month; Enterprise is one plan for more than 500 cattle, with flexible farm limits, starting at ₦25,000 per month. Annual billing is planned, but annual prices are not yet decided. Pilot sites use a pilot plan with no cattle or farm limit from 7 Jun to 6 Aug 2027. The pilot-to-paid transition terms, annual prices and who pays Paystack transaction fees remain open in Q7. Payment by card, USSD or bank transfer. Paystack confirms card and USSD payments automatically; a platform administrator confirms bank transfers. | Should | No | The 11th animal or 2nd farm on the free plan prompts an upgrade and deletes no data; a Standard account is prompted to upgrade above 500 cattle or 5 farms; a pilot-plan account registers 2,000 animals with no upgrade prompt; a confirmed card or USSD payment through Paystack updates the plan within 5 minutes in 10 of 10 test payments; a failed or cancelled payment leaves the plan unchanged in 10 of 10 tests; an administrator marks a bank transfer received and the plan updates within 1 minute; limits are enforced in 10 out of 10 tests. |
| F27 | Data export | A Farm Administrator exports all records for a farm as spreadsheet and PDF files. | Should | No | An export of 5,000 animals finishes in 2 minutes or less and includes 100% of events. |

**H. Later**

| ID | Feature | Plain description | Priority | Offline | Done when |
|---|---|---|---|---|---|
| F28 | Mobile money payments | Pay for plans by mobile money. | Later | No | A vet pays by mobile money and the plan updates within 5 minutes of the payment confirmation. |
| F29 | Additional languages | Hausa, Yoruba, Igbo and Nigerian Pidgin interfaces. | Later | Yes | For each language, 100% of screen text is translated and reviewed by a native speaker. |
| F30 | Farmer read-only access | Farm owners view animal health and certificates without editing. | Later | Partial | A farm owner views 100% of their own animals and 0% of other farms' animals in an access test. |
| F31 | RFID reader integration | An RFID reader fills the tag field directly. | Later | Yes | Scanning fills the tag field in 2 seconds or less on 3 tested reader models. |
| F32 | More species | Goats, sheep, poultry and pigs. | Later | Yes | A vet registers 1 animal of each added species using fields approved by a clinical validator. |

### 3.3 AI Behavior Rules

1. **Role.** The AI assists licensed veterinarians only. Every AI output is a draft for vet review. No AI output becomes part of a record until the vet confirms it.
2. **Tone.** Calm, plain English, sentences of 20 words or fewer, no unexplained jargon. Clinical terms appear exactly as the vet wrote them.
3. **The AI may:** summarise recorded history; draft visit reports from vet-entered data; write reminder and daily digest wording; summarise reported symptoms; list at most 5 possible conditions to investigate, each with the recorded signs that match; flag missing data (for example, no vaccine batch number); flag animals inside a withdrawal period; explain a weight trend using only the figures VetCare calculated from recorded weights (F34).
4. **The AI must never:** state or imply a diagnosis (no wording such as 'has', 'is suffering from' or 'diagnosed with'; conditions appear only as 'possible condition to investigate'); recommend a drug, dose, route or withdrawal period; advise skipping a vet visit; recommend feeding, treatment or management changes from weight history; invent records, dates or values; change a record without vet confirmation; answer clinical questions from anyone who is not a signed-in vet.
5. **Uncertainty.** When data is missing, the AI says what is missing in the form 'The record does not show X' and does not fill the gap. When the recorded signs are too few to support any condition, it lists none and says so.
6. **Conflicting data.** The AI shows both entries with dates and authors and asks the vet to resolve the conflict. It does not pick one.
7. **Hand-off to a human.** When recorded signs match a condition on a notifiable-disease list supplied by the validating vet, the AI shows a banner: 'Possible notifiable disease. Check reporting obligations and consult a specialist.' Final decisions always stay with the vet.
8. **Explanations.** Every sentence in a summary links to its source record. Every listed condition shows the recorded signs behind it. Every AI output carries an AI label.
9. **Data protection.** The AI service receives only the records the requesting vet has access to, and only for the requested task. The AI provider contract must bar retention and model training on VetCare data (to be verified before pilot). Every AI request is written to the audit trail.
10. **Failure.** If the AI service is unreachable, VetCare shows 'AI is unavailable. Your records are not affected.' No clinical task depends on AI.
11. **Testing.** Before the pilot, a clinical panel tests the AI on the test sets named in F18 to F20 and F34. The pilot starts only if the pass marks in those rows are met.
12. **Weight reports.** Calculated figures come from VetCare's own calculation, never from the AI. The AI uses only recorded weights and those figures. It never invents, estimates or assumes a weight, a date or a change. It does not judge a change as small, large or normal; it states the actual figures. With fewer than 2 valid weights in the period, it says there are too few weights and gives no trend or comparison. When ADG is unavailable it says so. Calculated figures and the AI explanation appear apart and are labelled.

### 3.4 Screens and Flows

**Screens**

| ID | Screen | Purpose | Who uses it | Main actions | Goes next to |
|---|---|---|---|---|---|
| S1 | Welcome and sign-in | Enter the product | All | Sign in, sign up | S3 |
| S2 | Sign-up and profile | Create an account, enter practice details and licence number | New vets | Enter details, accept consent | S3 |
| S3 | Home and daily task list | See what is due today | Vets | Open a task, snooze, complete | S5, S9, S14 |
| S4 | Farms list | Choose a farm or client | Vets | Search, add farm | S5 |
| S5 | Farm overview | See herds, animal counts and health status of one farm | Vets, Farm Administrators | Open herd, add herd, register animal | S6, S8 |
| S6 | Herd detail | See group members and vaccination status | Vets | Group vaccination, move animals | S12, S9 |
| S7 | Animal search and list | Find animals by tag, marking, brand or RFID | Vets | Search, filter, open | S9 |
| S8 | Register or edit animal | Create or change an animal record | Vets | Save, add photo | S9 |
| S9 | Animal profile and timeline | See the full health history | Vets | Add event, record weight, view AI summary, create certificate | S10, S11, S12, S15, S18, S25 |
| S10 | New clinical assessment | Record a visit with symptoms, findings, diagnosis | Vets | Type or dictate, add photo, enter weight, save | S16 |
| S11 | New treatment | Record a treatment and withdrawal days | Vets | Save, schedule follow-up | S14 |
| S12 | Record vaccination | Record a vaccination for one animal or a group | Vets | Enter product and batch, save | S14 |
| S13 | Vaccination schedules | Create and apply schedule templates | Vets | Create, edit, apply | S6 |
| S14 | Follow-ups | List and calendar of follow-up care | Vets | Schedule, complete, mark missed | S9 |
| S15 | AI summary panel | Show a summary or condition highlights for review | Vets | Read, open source records, copy | S9 |
| S16 | Visit report draft and approval | Edit and approve an AI-drafted report | Vets | Edit, approve, share | S17 |
| S17 | Reports hub | Produce the six reports | Vets, Farm Administrators | Choose report, filter, print, share | S9 |
| S18 | Certificate preview | Create and share a health certificate | Vets | Preview, override with reason, share | S9 |
| S19 | Sync status | Show what is saved on the device and what is uploaded | All | Retry sync, resolve conflicts | S3 |
| S20 | Settings | Profile, reminder channels, app lock, storage meter | All | Change, sign out | S3 |
| S21 | Plan and billing | See plan limits and payment status | Vets, Farm Administrators | Upgrade, record payment details | S3 |
| S22 | Team and permissions | Invite vets and set roles | Farm Administrators | Invite, change role, remove | S5 |
| S23 | Audit log | See the change history | Farm Administrators, vets | Filter, view previous values, restore | S9 |
| S24 | Import and export | Bring in or take out data | Farm Administrators | Upload file, download export | S5 |
| S25 | Weight records | Record a weight and see the weight history, the change between weights and ADG | Vets | Add weight, edit weight, view history and ADG, open the AI weight progress report | S9, S26 |
| S26 | AI weight progress report | Pick a period, see the calculated figures and the AI explanation, compare 2 periods | Vets | Choose period, generate, compare, approve, share | S25, S9 |

**Main flows**

1. **Register and sign in:** S1, then S2, then S3. The vet signs up, enters a licence number, accepts the consent screen and lands on the task list.
2. **Register cattle:** S3, then S4, then S5, then S8, then S9. The vet picks a farm, enters the identifier and basic details, saves and sees the new profile.
3. **Record a visit:** S9, then S10 (type or dictate), then S11 (treatment and withdrawal days), then S14 (schedule follow-up), then S16 (approve the AI draft report), then S17 or S18 to share.
4. **Group vaccination:** S5, then S6, then S12, then S14. The vet picks a herd, records one vaccination for the group and schedules boosters.
5. **Work offline and sync:** any screen shows the offline badge; the vet keeps working; on reconnection S19 shows the upload result and any conflicts.
6. **Sell an animal:** S9, then S18. VetCare checks withdrawal status, creates the certificate and shares it.
7. **Manage vaccination schedules (F12, F14):** S6, then S13 (create or edit a template and apply it), then back to S6 to see the updated vaccination status.
8. **Review an AI summary (F18):** S9, then S15 (read the summary and open source records), then back to S9.
9. **Invite a vet (F3):** S5, then S22 (invite, set role), then back to S5.
10. **Review change history (F25):** S9, then S23 (filter, view previous values, restore a deleted record), then back to S9.
11. **Work the daily task list (F16):** S3, then S9 (open the animal), then S14 (complete or snooze the follow-up), then back to S3.
12. **Record and review weight (F33, F34):** S9, then S25 (add a weight, read the history and ADG), then S26 (pick a period, read the calculated figures and the AI explanation, approve and share), then back to S25.

## Layer 4: How should the app be built?

### 4.1 Quality Rules

| Area | Rule | How it is tested |
|---|---|---|
| Speed | First load on a 4 Mbps connection takes 3 seconds or less; repeat opens take 2 seconds or less; saving a record offline confirms in 1 second or less; searching 5,000 animals returns in 1 second or less | Timed tests on an Android phone with 2 GB of RAM |
| Offline | All Must features marked Yes work for 7 days without a connection with 0 data loss | 7-day airplane-mode test |
| Data cost | A sync of 100 changes uses under 1 MB; photos are compressed to 300 KB or less each before upload | Network traffic measurement |
| Storage | Installed app files are 50 MB or less, excluding photos and cached records; cached records and photos on the device are limited to 500 MB (assumption A11), shown in a storage meter in Settings, and synced photos are removed from the device first when the limit is reached | Storage measurement on Android and iOS |
| Battery | A 30-minute session of records and voice input uses 8% of battery or less | Measured on 3 low-cost Android phones |
| Security | All traffic uses TLS 1.2 or newer; server data is encrypted at rest with AES-256; data stored on the device is encrypted; the app locks after 10 minutes of inactivity and unlocks with PIN or biometrics; every request checks the user's role; VetCare never stores card numbers, which go directly to the payment provider; a penetration test before the pilot leaves 0 critical or high findings open | Security test report; inspecting the device's raw storage shows no readable record text |
| Privacy | A Nigerian data-protection lawyer reviews compliance with the Nigeria Data Protection Act before the pilot; consent is captured before any data is collected; client contact details are limited to name and phone number; a vet's data is exported or deleted within 30 days of request (except records that must be kept by law, Q11); VetCare data is never sold; voice recordings are deleted from the server and the device 30 days after the vet confirms the transcript (assumption, Q15); a share link opens 1 document only, expires after 30 days and can be revoked by the vet in 2 taps (assumption, Q17) | Legal review sign-off; manual test of a 31-day-old recording and a 31-day-old link |
| Reliability | Server availability of 99.5% per month; daily backups; a restore test each quarter; service restored within 4 hours of an outage (assumption A10); 99% of sync attempts succeed | Monitoring reports |
| Cost limits | Hosting cost of US$3 or less per active vet per month at 1,000 vets; AI cost of US$0.05 or less per AI output; SMS and WhatsApp costs passed to the user and shown before use (all three figures are assumptions to validate) | Monthly cost report |
| Accessibility | WCAG 2.2 level AA; touch targets of 48 by 48 px or larger; text contrast of 4.5 to 1 or higher; text can be enlarged to 200% without loss of content; primary actions sit in the lower half of the screen on phones | Automated scan plus a manual audit |
| Responsiveness | Layouts verified at 360, 768 and 1280 px widths with no horizontal scrolling; works in portrait and landscape | Device matrix test |
| Device support | Android 9 and newer, iOS 15 and newer, and the latest 2 major versions of Chrome, Edge, Safari and Firefox | Device matrix test |
| Language and formats | English; dates as DD/MM/YYYY; weights in kg; average daily gain in kg per day; time in West Africa Time | Review of all screens |

### 4.2 Technology Choices

This table holds product recommendations only. Exact tools, versions and commands are decided in AGENTS.md section 3, which wins on any conflict. None of these choices involves code or database design.

| Area | Recommendation | Why | Alternative |
|---|---|---|---|
| Platform | Responsive progressive web app (PWA) | Runs on laptops, tablets and phones with no app store; your decision | Native mobile app later, wrapped around the same product |
| Front end | React with TypeScript | Supports installable offline web apps through service workers | None (decided 17 Dec 2026) |
| Offline storage and sync | Browser local database with a sync layer that keeps both versions on conflict | Meets F24 | A ready-made sync framework such as PouchDB with CouchDB |
| Backend and data store | Managed backend service with PostgreSQL, hosted in the region nearest Nigeria (region: Q6) | Managed sign-in and hosting remove server maintenance from the team's work | None for the database (PostgreSQL decided 17 Dec 2026) |
| AI model | A large language model through an API (for example, Claude) for summaries, report drafts, symptom summaries and weight progress explanations | Summarises supplied text; each statement is checked against source records (F18) | Another provider, if contract terms bar training on VetCare data |
| Speech to text | Cloud speech service tested on Nigerian-accented English | Works with queued audio after reconnection | In-browser speech recognition (online only) |
| Reminders by SMS and WhatsApp | A local SMS provider plus the WhatsApp Business platform | Delivery rates and prices compared across 3 providers in discovery | A global messaging provider |
| Payments (v1) | Paystack for card and USSD payments, plus bank transfer confirmed by an administrator | Gives vets 3 ways to pay; Paystack handles card details | Later: mobile money, or a second provider as a fallback if the first fails |
| Product analytics | Privacy-respecting analytics that count weekly active vets and record coverage | Measures G1 to G3 | A self-built report from the database |

### 4.3 Linked Context Files

| Document | What it contains | Supports | Owner | Due date | Status |
|---|---|---|---|---|---|
| Validated vaccination schedules for cattle | Vaccines, intervals, ages | F12 | Validating vet | 12 Feb 2027 | To be provided |
| Notifiable-disease list and reporting rules | Diseases and obligations for the AI banner | 3.3 rule 7; F20 | Validating vet | 12 Feb 2027 | To be provided |
| Pilot facility sample records | Paper and WhatsApp examples, tag formats, headcount list | F4, F7, G1 | Facility operations lead | 15 Jan 2027 | To be provided |
| Health certificate layout | Layout approved in writing by the pilot vet and checked with the receiving authority | F23 | Validating vet | 12 Feb 2027 | To be provided |
| Vet licensing and record-keeping regulations | Rules from the Veterinary Council of Nigeria, the Federal Department of Veterinary and Pest Control Services and state agriculture ministries (to be verified) | 5.3 | Legal advisor | 29 Jan 2027 | To be provided |
| Drug information source for withdrawal periods | The reference the vet uses | F10 | Validating vet | 12 Feb 2027 | To be provided |
| Brand and design files | Logo, colours, type | 3.4 | Pamela | 15 Jan 2027 | To be provided |
| Pricing sheet | Annual prices, pilot-to-paid transition terms and Paystack fee allocation; monthly prices and plan limits are approved in F26 | F26; Q7 | Pamela | 26 Feb 2027 | Partly decided |

## Layer 5: When and What if

### 5.1 Risks and Assumptions

**Risks**

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Power cuts drain phones and interrupt sync | High | Medium | Every field entry is saved to the device as it is typed; sync resumes from the last confirmed change; battery test of 8% or less per 30-minute session; the sync screen (S19) shows what is waiting |
| R2 | Data costs stop vets from syncing | High | High | 1 MB or less per 100 changes; photos compressed to 300 KB; a Wi-Fi-only sync setting; messaging costs shown before use |
| R3 | Theft or insecurity from exposed herd data (animal counts, farm locations) | Medium | High | Role-based access; farm counts and locations are never shown publicly; certificates show no farm address; app lock after 10 minutes; a lost phone is signed out remotely within 1 minute of the request once it is online |
| R4 | Fake or substandard drugs and vaccines are recorded as genuine | Medium | High | Vaccine batch number and expiry date are required (F13); whether treatments also require a batch number is open question Q9; Later: batch checks against a regulator list |
| R5 | Vets do not adopt the product | Medium | High | A named vet champion at the pilot site; two 90-minute training sessions; on-site support 2 days a week for the first 3 weeks; weekly active vets tracked against G3 |
| R6 | Regulations change, or certificates are not accepted by buyers or authorities | Medium | High | Legal review before the pilot; certificate layout approved by the pilot vet and checked with the receiving authority; regulatory review each quarter |
| R7 | AI writes a statement the record does not support | Medium | High | Source links on every sentence; vet approval before anything is shared; clinical panel test before the pilot (F18 to F20 and F34); a one-tap 'Report an AI error' control |
| R8 | Voice transcription is inaccurate with accents or background noise | High | Medium | Vet confirms text before saving; 90% word accuracy target on a noisy test set; typing is always available |
| R9 | Sync conflicts damage records | Low | High | Both versions are kept; the vet chooses; the audit trail holds every previous value |
| R10 | Legacy records at the pilot site are incomplete, so G1 is missed | Medium | Medium | G1 counts every animal on the headcount list, and an unregistered animal counts as having no record; registration starts from live animals; bulk import (F6) is used where spreadsheets exist |
| R11 | Wrong clinical content (schedules, withdrawal days) is entered | Low | High | VetCare ships no clinical schedules in v1; the vet who enters the data is the named author; the terms of use state the vet's responsibility |
| R12 | iOS may clear offline web data when an installed web app goes unused | Medium | High | Prompt vets to install the app to the home screen; request persistent storage; warn when unsynced data is older than 3 days; test on iOS before the pilot |
| R13 | The build plan holds 22 Must features in 13 weeks | Medium | High | Build order: F24, F4, F7 and F9 in weeks 1 to 6; checkpoint on 16 Apr 2027, where any Must feature below 50% of its Done when tests triggers a scope decision by Pamela |
| R14 | Wrong or mixed-up weights (typing errors, different scales) give a misleading change or ADG | Medium | Medium | VetCare rejects out-of-range weights and future dates and warns on a large jump from the previous weight (F33); edits keep the previous value (F25); every F34 report states how many valid weights it used |

**Assumptions**

| ID | Assumption | Must be validated? |
|---|---|---|
| A1 | The pilot site has at least 1 licensed vet who will use VetCare every week | Yes, in discovery |
| A2 | Pilot devices run Android 9 or newer, or iOS 15 or newer, with 2 GB of RAM or more | Yes, in discovery |
| A3 | 'On time' in G2 means within 48 hours of the scheduled date | Yes (Q12) |
| A4 | The pilot site has a Wi-Fi connection at least once a day | Yes, in discovery |
| A5 | Hosting at US$3 per active vet per month and AI at US$0.05 per output are achievable | Yes, in the build phase |
| A6 | The AI provider can contract out of data retention and model training | Yes (Q13) |
| A7 | Vets accept approving AI-drafted reports before sharing them | Yes, in the pilot |
| A8 | A free tier of 10 cattle on 1 farm attracts vets, and larger herds will pay | Yes (Q7) |
| A9 | Buyers and authorities accept certificates issued by a licensed vet using the approved layout | Yes (Q2) |
| A10 | Service can be restored within 4 hours of an outage | Yes, in the build phase |
| A11 | A cap of 500 MB for cached records and photos fits the target phones | Yes, in discovery |
| A12 | Fewer than 5 registered vets makes a weekly percentage unreliable, so G3 is reported as a count | Yes, in discovery |
| A13 | The facility operations lead can supply a headcount list of all cattle on launch day | Yes, by 15 Jan 2027 |
| A14 | The weight targets (30 seconds to record a weight, 2 seconds to show 100 weights) are achievable | Yes, in discovery |
| A15 | Weights are recorded one animal at a time; bulk weighing is not in v1 (decided, Q20) | No, decided 20 Dec 2026 |

### 5.2 Edge Cases

| Situation | What VetCare does |
|---|---|
| An animal changes owner or farm | The full history moves with the animal; a transfer event records the date and both farm names |
| A treatment or weight is recorded late | The vet enters the event date; the record stores both the event date and the date it was entered; entries made more than 48 hours late carry a 'late entry' label |
| A vaccination is missed | The status turns overdue; the task list shows days overdue; the vet is offered a follow-up date |
| Two vets give conflicting records | Both entries stay visible with author and date; the vet picks one; the audit trail records the choice |
| The user has no internet | All Must features marked Yes keep working; a badge shows 'Saved on this device, waiting to sync' |
| An animal dies or is sold | The vet sets the status and date; reminders stop; history stays read-only; certificates cannot be issued for a dead animal |
| Duplicate ear tags | A duplicate within one farm is blocked; the same tag on a different farm gives a warning; the same RFID number is blocked everywhere |
| An animal has no ear tag or loses one | The vet registers it with markings, brand and photo; VetCare assigns a temporary number; the tag is linked later and the old tag stays searchable |
| A phone is lost or stolen | The vet signs the device out from another device; data on the device is encrypted and behind the app lock; unsynced entries on that device cannot be recovered |
| The device clock is wrong | The server time is recorded beside the device time; a gap of more than 10 minutes shows a warning |
| A group action includes animals that already received the same vaccine recently | VetCare lists those animals before saving and lets the vet exclude them |
| An animal in a withdrawal period needs a certificate | Creation is blocked unless the vet records an override reason, which is printed on the certificate and logged |
| Two vets share one phone | Each signs in with their own account; unsynced entries of the first vet stay with that account until they sync |
| A vet leaves a farm | The vet keeps read access to the records they authored; the Farm Administrator controls the rest; the final rule is set in Q11 |
| A weight is typed wrongly | The vet edits it in the weight history or in the linked assessment (one record); the audit trail keeps the previous value; the change figures and ADG recalculate |
| An animal has fewer than 2 valid weights | The history shows the weights; ADG shows 'Needs 2 weights'; the AI report says there are too few weights |
| Two weights share the same date and time | Both are kept; the difference is shown and ADG is unavailable because the weights are under 24 hours apart |

### 5.3 Open Questions

| ID | Question | Why it matters | Who decides | Deadline |
|---|---|---|---|---|
| Q1 | How is a vet's licence verified at sign-up? (F1 holds an interim manual check) | Records need a verified author; affects G3 | Pamela with a legal advisor | 29 Jan 2027 |
| Q2 | Which rules govern electronic vet records and health certificates, and which authority must accept them? | Legal standing of F23 | Legal advisor | 29 Jan 2027 |
| Q3 | Who supplies the vaccination schedules, withdrawal-period references and notifiable-disease list? | F10, F12 and AI rule 7 depend on them | Validating vet | 12 Feb 2027 |
| Q4 | With no farmer login, what may a farm owner see, and through which shared reports? | Access rules and privacy | Pamela | 12 Feb 2027 |
| Q5 | Can voice transcription run offline on target devices, or is queued transcription acceptable? | The offline promise of F11 | Technical lead | 12 Feb 2027 |
| Q6 | Where is data stored, and does the Nigeria Data Protection Act require Nigerian hosting or transfer safeguards? | Privacy rules and hosting cost | Legal advisor and technical lead | 29 Jan 2027 |
| Q7 | What are the annual prices for Standard and Enterprise, what are the terms after the pilot plan ends on 6 Aug 2027, and who pays Paystack's transaction fees? | F26 and revenue | Pamela | 26 Feb 2027 |
| Q8 | What is the pilot budget ceiling and team size? | Milestone dates | Pamela | 15 Jan 2027 |
| Q9 | Should treatment records require a drug batch number? | Risk R4 | Validating vet | 12 Feb 2027 |
| Q10 | What happens to a vet's account when their licence lapses? | Clinical authorship | Pamela and legal advisor | 26 Feb 2027 |
| Q11 | Who owns the records when a vet leaves a farm: the vet, the farm or VetCare, and which records must be kept by law and for how long? | Data export, deletion and portability | Pamela and legal advisor | 26 Feb 2027 |
| Q12 | Is 48 hours the right 'on time' window for G2? | Definition of a success metric | Pamela with the validating vet | 29 Jan 2027 |
| Q13 | Which AI and hosting contract terms bar retention and model training? | AI rule 9 | Technical lead | 26 Feb 2027 |
| Q14 | Does the pilot facility need calf and breeding records (dam and sire link, calving, breeding health) in v1? | The pilot site is a breeding facility and 3.1 and 3.2 have no line for it; a yes changes scope and G1 | Pamela with the facility operations lead | 15 Jan 2027 |
| Q15 | Is 30 days after transcript confirmation the right retention for voice recordings? | Privacy of recordings made on farms | Legal advisor with the validating vet | 12 Feb 2027 |
| Q16 | Who are the validating vet, the technical lead, the legal advisor and the facility operations lead? | Every deadline in 4.3 and 5.3 needs a named owner | Pamela | 8 Jan 2027 |
| Q17 | Should a share link also need a code or phone number to open? | Who can read a shared report or certificate | Legal advisor with Pamela | 12 Feb 2027 |
| Q18 | Which file types and sizes may a vet upload (animal photos, import spreadsheets, voice recordings)? | F4, F6 and F11 accept uploads, and no section names the allowed types or the size limit per file | Pamela with the technical lead | 12 Feb 2027 (proposed) |

#### Decided questions

| ID | Decision (20 Dec 2026) | Applied in |
|---|---|---|
| Q7 (payment provider and monthly prices) | Paystack handles card and USSD payments; bank transfers are confirmed manually by a platform administrator. Monthly prices are Free ₦0 (up to 10 cattle, 1 farm), Standard ₦15,000 (11–500 cattle, up to 5 farms), and Enterprise starting at ₦25,000 (above 500 cattle, flexible farm limit). Annual prices, pilot-to-paid transition terms and Paystack fee allocation remain open. | F26; 4.2 Payments (v1) |
| Q19 | F33 is a Must and F34 is a Should. The numbers-only weight progress report stays in F22, separate from the AI report in F34. | 3.2 F22, F33, F34; 5.4 M1 |
| Q20 | No bulk weighing sessions in v1. Each animal's weight is recorded individually. | 3.1; A15 |
| Q21 | Accept weights from 1 kg to 2,000 kg with one decimal place. Reject zero, negative and out-of-range values. Warn without blocking when a weight differs from the previous weight by more than 20%; the vet can review and confirm. | F33 |
| Q22 | No separate little-change label in v1. Show the actual difference and whether the animal gained or lost weight. Calculate ADG only when 2 valid weights are at least 24 hours apart; for a shorter gap show the difference and mark ADG unavailable. | F33, F34, 3.3 rule 12 |
| Q23 | A weight entered in an F8 assessment creates a linked F33 record: one source of truth, keeping its date, time and the link to the assessment. Corrections keep the previous value in the audit trail. | F8, F33, F25 |

### 5.4 Milestones

| Phase | Dates | Deliverables | Exit condition |
|---|---|---|---|
| M0 Discovery and design | 4 Jan to 26 Feb 2027 (8 weeks) | Validating vet, technical lead, legal advisor and facility operations lead named by 8 Jan 2027; interviews with at least 9 vets (3 per persona); baselines for G1 and G2 measured by 26 Feb 2027; clickable prototype of S3 and S8 to S12; decisions on Q1 to Q18; legal review started | At least 80% of 9 test vets finish the register-and-treat task without help; G1 and G2 baselines recorded; all open questions decided |
| M1 Build | 1 Mar to 28 May 2027 (13 weeks) | All Must features (F1 to F5, F7 to F16, F18, F19, F22 to F25, F33); Should features where capacity allows | Every Must 'Done when' test passes; penetration test shows 0 critical or high findings; AI clinical panel tests meet the pass marks (F20 moves to Later if its pass mark is missed by 28 May 2027) |
| M2 Pilot at 1 commercial feedlot and breeding facility | 7 Jun to 6 Aug 2027 (60 days) | Two 90-minute training sessions in week 1; on-site support 2 days a week for 3 weeks; a weekly report on G1, G2 and G3; pilot plan with no cattle or farm limit | G1 reaches 90% of the headcount list by 6 Aug; G2 reaches 95%; 0 critical bugs open; pilot vets' feedback written up |
| M3 Launch readiness | 9 to 27 Aug 2027 | Pilot fixes; remaining Should features; support process; live pricing | Launch checklist 100% complete; legal sign-off on certificates and privacy |
| Public launch | 30 Aug 2027 | VetCare opens to all registered vets | Launch checklist signed by Pamela |
| M4 90-day review | Week 13 after launch (22 to 28 Nov 2027) | G3 measured; decision on Later features F28 to F32 | G3 is 70% or higher, or a recovery plan is approved |

## Reliability Check (document version 0.3)

| Rule | Result | Evidence |
|---|---|---|
| R1 Every feature has a Done when | Pass | F1 to F34 all have one |
| R2 No vague words | Pass | Scan found 0 banned terms in this file |
| R3 Layers in order | Pass | Layers 1 to 5 appear in order |
| R4 No code, no database design | Pass | No code, schemas or interfaces |
| R5 Every Done when is testable | Pass | Each row holds a number, a pass or fail test, or an observable result |
| R6 Offline marking | Pass | F1 to F34 each carry an Offline value |
| R7 Repeated figures match | Pass | 48 hours, 1 MB, 50 MB, 500 MB, 10 cattle, 7 days, 30 days, 60 days, 4 hours and week 13 match wherever they repeat |
| R8 AI rules | Pass | Rule 4 forbids stating or implying a diagnosis and recommending a drug, dose, route or withdrawal period; rule 1 requires vet confirmation |
