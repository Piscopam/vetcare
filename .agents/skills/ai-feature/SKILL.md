---
name: ai-feature
description: Use when building or changing an AI feature: summaries, report drafts, symptom highlights, weight progress reports, prompts, model calls, AI labels, source links. Keywords: AI, LLM, prompt, F18 to F21, F34. Covers `src/ai/`, `src/ai/prompts/`, `tests/ai/`.
---
Load when: the task touches AI output, a prompt file or a model call (F18 to F21, F34).
Skip when: the task only displays a finished AI result without changing how it is made, or touches no AI code.

# ai-feature

## Purpose
Build one AI feature as two separate jobs: VetCare code gathers records and works out figures, and the model only puts them into words.

## Steps
1. Read the feature row and PRD 3.3. Put the rule numbers that apply in your plan.
2. Split the feature in two. The data job collects records and computes figures. The language job calls the model from `src/ai/`.
3. Build the input package: the records the vet may see, each with its record ID, plus any figures already computed. Send the model nothing else. Write one audit trail entry for each request: who, when, which feature and the record IDs, never the record text (PRD 3.3 rule 9).
4. Write the prompt as a file in `src/ai/prompts/` with four parts: role, allowed input, output shape, what to say when data is missing. No figures or clinical lists inside it.
5. Define the output as separate fields: figures (copied from the input, never recalculated), explanation, and sources (record IDs).
6. Add a checker that runs after the model replies. It rejects the reply if a source ID is not in the input, or if the explanation holds any weight, date or figure missing from the input. A rejected reply shows the failure message from PRD 3.3 rule 10.
7. Wire the screen. Show the AI label, the sources and the draft state. Add an approval step wherever the feature row asks for one.
8. Write tests in `tests/ai/` with a test model that returns fixed replies:
   - a valid reply passes;
   - a reply with an unknown figure is rejected;
   - too little data gives the missing-data message;
   - an unreachable model gives the failure message;
   - the hostile-text test from AGENTS.md section 7 exists for this feature.
9. Run the checks named in AGENTS.md and list the rule numbers you covered in the report.

## Done checklist
- [ ] The input package lists record IDs and holds no extra data.
- [ ] No figure is computed inside a prompt or by the model.
- [ ] The checker rejects unknown figures and unknown source IDs.
- [ ] The prompt sits in the prompts folder, with nothing written inline in code.
- [ ] The five tests in step 8 exist and pass.
- [ ] The screen shows label, sources and draft state.
- [ ] Each request writes an audit trail entry with no record text.
- [ ] The report names the PRD 3.3 rules applied.

## Example
Task: F34 for animal 0412. The input holds weights W1 to W4 with IDs and the figures start, latest, change and ADG (average daily gain). The model replies "gained steadily [W1, W4]" and adds "about 27 kg". The checker finds 27 is not in the input, rejects the reply and shows the failure message. A test with a test model that returns that same reply pins the behaviour.
