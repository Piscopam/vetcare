QUESTION 1

F7 – Animal Health History Timeline
File: vetcare-prd-v0.3.md, Section 3.2.

Exact PRD requirement: 
	A single time-ordered list of every assessment, diagnosis, treatment, vaccination, follow-up and weight for an animal.

Why deleting it would force the agent to guess:
	The agent might build separate history pages for treatments, vaccinations and assessments without connecting them into one chronological animal 	record. A vet could then miss important events when reviewing an animal's medical history.

QUESTION 2

File: vetcare-prd-v0.3.md

User journey – Journey A (Amina): prepare for and record a farm visit
Opens the daily task list at 7:00 | Uncertain about the day | Shows today's due vaccinations and follow-ups grouped by farm


User flow – Main flow 3: Record a visit
Record a visit: S9, then S10 (type or dictate), then S11 (treatment and withdrawal days), then S14 (schedule follow-up), then S16 (approve the AI draft report), then S17 or S18 to share.

Difference:

A user journey explains the experience from the user's perspective. It considers what the user is doing, feeling and experiencing and how VetCare helps.

A user flow explains the actual steps and screens the user follows to complete a task.

In VetCare, Amina's journey explains why she needs to prepare for a farm visit and how the app helps her. The user flow shows the screens she moves through to record and complete that visit.

QUESTION 3
F4 – Cattle registration.

File: vetcare-prd-v0.3.md

Done When:
A vet registers an animal in 90 seconds or less with 5 required fields (an identifier, farm, sex, breed, age); a duplicate tag within a farm triggers a warning and is blocked; works in airplane mode.

I would check this by:
1. Registering a cattle record and timing how long it takes.
2. Confirming that registration takes 90 seconds or less.
3. Trying to register another animal with the same tag number on the same farm.
4. Confirming that VetCare displays a warning and blocks the duplicate.
5. Switching on airplane mode and registering another animal.
6. Confirming that the record saves successfully without internet.
If all these tests pass, the feature meets its Done When conditions.

QUESTION 4
1. Technical implementation instructions.
	The PRD explains what VetCare should do, not every technical detail of how the application should be developed.
	The technical stack, commands, coding conventions, testing rules and database migration instructions live in AGENTS.md.
	This prevents the PRD from becoming unnecessarily technical and allows the coding agent to have a separate set of development instructions.

2. Step-by-step instructions for sensitive features.
	These belong in .agents/skills/.
	For example, ai-feature, file-uploads and payments-integration require specific implementation instructions.
	The PRD defines the product requirements, while the skills provide detailed instructions for implementing sensitive functionality safely.

QUESTION 5

File: AGENTS.md

Migration rule:
Rule: create migration files only with the --create-only command above, after I approve the schema plan, and answer no to any reset prompt. Check: no prisma migrate command without --create-only appears in the session log. I review and run migrations myself.

What could go wrong without it?
	The coding agent could apply an incorrect database migration, reset the database or accidentally destroy existing animal health records.
	This could lead to loss of important veterinary information.

Git rule:
Never push code to any remote repository, including main. Check: git push never appears in the session log.

There is also a rule that commits must be made on a feature branch.

What could go wrong without it?
	The agent could push unfinished or untested code directly to the remote repository, potentially affecting the main project and introducing bugs.
	The restriction gives me control over what eventually gets pushed and released.

QUESTION 6

One conflict the audit found: the technology stack was inconsistent between the PRD and AGENTS.md. The PRD listed alternative technology options, while AGENTS.md specified PostgreSQL as the database.

The topic now belongs to AGENTS.md, Section 3, because the technology stack and tool versions are coding and implementation decisions. The PRD was also updated to remove the conflicting alternatives and align with the chosen stack.

This prevents the coding agent from having to guess which technology to use. The PRD defines what VetCare should do, while AGENTS.md defines the technical setup for building it.

QUESTION7

I chose the ai-feature skill in VetCare.
- Load When: The agent should load this skill when building or changing an AI feature, such as AI summaries, report drafts, prompts or weight progress reports.
- Skip When: The agent should skip it when the task only involves displaying an already-generated AI result or does not involve AI code.
What happens if these lines are removed?

The agent may load the skill even when it is not needed. It will read unnecessary instructions, examples and checklists, which consume tokens. This wastes the token allowance and leaves less context available for the actual task.

QUESTION 8

For VetCare, an important non-happy path is when the AI service becomes unavailable while a veterinarian is using the application.

File: vetcare-prd-v0.3.md, Layer 3.3, AI Behaviour Rules, rule 10.

The PRD states:
If the AI service is unreachable, VetCare shows 'AI is unavailable. Your records are not affected.' No clinical task depends on AI.

What the user experiences:
1. The veterinarian opens an animal's health history.
2. The veterinarian requests an AI-generated summary.
3. The AI service becomes unavailable.
4. VetCare displays: "AI is unavailable. Your records are not affected."
5. The veterinarian can still access the animal's existing records.
6. The veterinarian can continue recording clinical information without depending on the AI service.
This is important because an AI failure should not prevent a veterinarian from carrying out essential clinical tasks.

The AI is an assistant, not a requirement for the core veterinary functions.

QUESTION 9
The agent checks the root folder first for its instructions, so placing AGENTS.md there makes it easy to find and read before starting work. AGENTS.md is placed in the root folder because the AI coding agent looks for its instructions there when it starts working. It reads these instructions before consulting the PRD, so it knows the project's rules, workflow and expectations before making changes.

QUETSION 10
I understand the analogy this way:
- Customer's order – PRD: This explains what the customer wants. In VetCare, the order is an application that helps licensed veterinarians manage cattle health records, treatments, vaccinations, weight history and follow-ups.

- Shop rules – AGENTS.md: These are the general rules the tailor must follow when making the clothes. In VetCare, they include coding standards, approved tools, database migration restrictions, Git rules and testing requirements.

- Sewing recipe – Skills: These are the specific instructions for making particular parts of the order. For example, the ai-feature skill guides the agent on how to implement AI features, including preparing data, writing prompts, checking AI responses and testing the feature.

The PRD explains what to build, AGENTS.md explains the rules for building it, and the skills explain how to handle specific tasks.

QUESTION 11
One decision was not to include bulk weighing sessions in VetCare's MVP.

I chose to record the weight of each animal individually instead.

This decision is documented under Q20 in the PRD.

I chose this because the primary purpose of VetCare is to help veterinarians maintain individual animal health records. Bulk weighing would introduce additional complexity that was not necessary for the first version.

I wanted to keep the MVP focused on the essential veterinary functions rather than introduce additional features before they were needed.

QUESTION 12

1. The AI no longer supports diagnosis

Idea note: The AI would suggest possible conditions and "support preliminary diagnosis".
PRD: It may list up to five "possible conditions to investigate", showing the recorded signs behind each. It must never state or imply a diagnosis, or recommend a drug or dose (F20, AI rule 4). This feature is also only a "Should", and moves to "Later" if it misses its clinical test pass mark.
Why: A wrong AI suggestion treated as a diagnosis could harm an animal, so clinical decisions stay with licensed vets. Every AI output is a draft that needs vet confirmation.

2. Weight tracking was added

Idea note: It covered health histories, treatments, vaccinations and follow-up care, with no mention of weight.
PRD: Vets can record each animal's weight, see its history and average daily gain, and produce weight reports (F22, F33, F34). The AI may explain the trend but cannot give feeding or treatment advice.
Why: Weight matters because a change can be an early sign of illness, poor nutrition or slow recovery, and it helps guide drug dosing and sale decisions. Weights sitting in notebooks or WhatsApp messages are rarely compared, so a gain or loss can go unnoticed. VetCare keeps the history and calculates the change, while the vet decides what it means.
