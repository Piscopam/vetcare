
Thanks, I have everything I need to start. Before I write the PRD, here are my clarifying questions, grouped by layer. For each one I've put a suggested default, so you can reply with "approve all", approve by number, or change any answer.

## Layer 1: Product Snapshot

1. **Who owns VetCare, and is it a standalone product?** *Default:* You are the product owner. VetCare is a standalone product, piloted first at a commercial feedlot and breeding site. Stakeholders are a licensed veterinarian (clinical validation), a farm operations lead and a developer or design lead.
ANSWER: Pamela owns VetCare, a standalone veterinary care management platform designed primarily for licensed veterinarians. The product will initially be piloted at a commercial feedlot and breeding facility, where veterinarians can use it to manage animal health records, clinical assessments, diagnoses, treatments, vaccinations, follow-ups and veterinary reports.

2. **What version and date should the PRD carry?
ANSWER: v1.0 , dated 15 December 2026.

3. **Which livestock should v1 cover?** *Default:* Cattle, goats and sheep for v1. Poultry and pigs are "Later". Rabbits, fish and camels are out of scope.
ANSWER: Cattles

4. **What are the top three problems you want solved?** *Default:* (a) health histories scattered across paper, memory and WhatsApp, (b) missed vaccinations and follow-up visits, (c) no record of what treatment was given, when, and by whom.
ANSWER: (a)Animal health histories are scattered across paper records, memory and WhatsApp, (b) Vaccinations and veterinary follow-up visits are easily missed (c)Treatment records are incomplete, making it difficult to track what was administered, when and by whom.

5. **Which success metrics matter most?** *Default:* 70% of pilot-farm animals have a health record within 60 days of launch, 90% of scheduled vaccinations are logged on time, and 60% of users are still active weekly after 90 days.
ANSWER: a. 90% of registered cattle have digital health records within 60 days of launch.
b. 95% of scheduled vaccinations and follow-ups are recorded on time.
c. 70% of registered veterinarians remain active weekly after 90 days.

## Layer 2: Who

6. **Which personas should I build?** *Default:* four: a smallholder or pastoralist farmer, a commercial feedlot manager, a farm worker who records data, and a veterinarian or para-vet. An agro-dealer or extension officer is a "Later" persona.
ANSWER:a. Independent/Livestock Veterinarian: Runs an independent veterinary practice and visits different farms. Needs to manage health records for cattle belonging to multiple clients.
b. Commercial Farm Veterinarian: Works full-time at a feedlot or breeding facility. Needs to manage large numbers of cattle and their ongoing health records.
c. Rural Veterinary Practitioner: Serves livestock farmers in remote communities with limited internet access and electricity. Needs reliable, accessible veterinary record-keeping tools.

7. **How many animals and farms does a typical user manage?** *Default:* Smallholders have 5 to 50 animals, commercial users 200 to 2,000, and vets cover 10 to 30 farms.
ANSWER: A typical VetCare user manages approximately 5-5000 cattles across 1–30 farms.

8. **Which languages should v1 support?** *Default:* English at launch, then Hausa and Nigerian Pidgin. Yoruba and Igbo are "Later".
ANSWER: English only

## Layer 3: What are we building?

9. **How are animals identified, and does the app track individuals, groups or both?** *Default:* Both. Individuals are tracked by tag number, name, photo or markings, and batches or herds are tracked as groups.
ANSWER: Animals are identified using numbered ear tags, visible body markings, brand marks or RFID tags where available. VetCare tracks both individual cattle and groups/herds, allowing veterinarians to maintain individual health histories and monitor herd health collectively.

10. **Is there AI inside the product, and what should it do?** *Default:* Yes, in a limited role. It handles reminders, plain-language summaries of an animal's history, and drafting visit reports. It never diagnoses or recommends drug doses, and it always refers clinical questions to a vet.
ANSWER: Yes. VetCare includes AI to manage reminders, generate plain-language summaries of animal health histories, draft veterinary visit reports and summarise reported symptoms for veterinary review. It may highlight possible conditions for further investigation but does not make diagnoses or recommend drug dosages. All clinical questions and treatment decisions remain the responsibility of a licensed veterinarian.

11. **Should the app help with symptom guidance?** *Default:* No, symptom guidance is "Later". In v1 the AI only suggests "contact a vet" when a user logs concerning signs.
ANSWER: Yes, but with clear boundaries. AI-assisted symptom guidance for veterinarians, not automated diagnosis.

12. **Which reports are Must-have?** *Default:* Individual animal health history, vaccination status per herd, treatments and withdrawal periods due, and a printable or shareable health certificate.
ANSWER: Individual animal health history, herd vaccination status, treatment and withdrawal reports, clinical visit reports, herd health summaries, printable and shareable animal health certificates.

13. **Should voice input be included?** *Default:* Voice notes are a "Should have". Voice prompts and full voice navigation are "Later".
ANSWER: Yes. I'd include voice input in VetCare V1, particularly because veterinarians may need to record observations while examining cattle in the field.

## Layer 4: How should it be built?

14. **Which platform comes first?** *Default:* Android mobile app first (offline-first), with a simple web dashboard for managers and vets as a "Should have".
ANSWER: Responsive web app because veterinarians can access it on laptops, tablets and smartphones without installing a separate mobile app.
 
15. **What are the connectivity and cost limits?** *Default:* Core tasks work fully offline, an average sync uses under 1 MB, the app is under 50 MB, and it runs on Android phones with 2 GB RAM. Reminders go by in-app notification, with SMS or WhatsApp as a "Should have".
ANSWER: Core tasks must work fully offline, with automatic synchronisation when internet access returns. An average sync should use under 1 MB of data. The PWA should be lightweight, targeting under 50 MB of storage, and work across Android, iOS, tablets and desktop devices. In-app notifications are a Must-have, while SMS and WhatsApp reminders are Should-haves

16. **How should VetCare be paid for?** *Default:* A free tier for up to 20 animals, a paid per-farm subscription for larger herds, and a licence for vets and institutions. Payment is by bank transfer, with USSD and mobile money as "Later".
ANSWER: VetCare will use a freemium-to-subscription model, starting with A free tier for up to 10 cattle on one farm. Users subscribe for additional cattle or to manage multiple farms. users will pay monthly or annually for access to core features. External messaging services such as SMS and WhatsApp may attract additional usage-based charges. Payments are by bank transfer, with USSD and mobile money as "Later".

17. **Do you already prefer any tools or stacks, or have a budget ceiling?** *Default:* No fixed stack, so I'll recommend one with an alternative. Assume a lean pilot budget, and you tell me the figure if you have one.
ANSWER: Default

## Layer 5: When and What if

18. **Which regulations and records should I treat as must-comply?** *Default:* I'll list the Veterinary Council of Nigeria, the Federal Department of Veterinary and Pest Control Services, NAFDAC and the Nigeria Data Protection Act as "to verify". Withdrawal periods for meat and milk and vaccination certificates are in scope.
ANSWER: Default

19. **What is the launch timeline?** *Default:* About 2 months of discovery and design, 3 months of build, a 2-month pilot with 3 to 5 farms, then a public launch.
ANSWER: Default

20. **Which existing documents should I link as context?** *Default:* None yet. I'll list research, vet protocols, brand guidelines and design files as "to be provided". 
ANSWER: Default

Reply with **"default"** or send your changes by number, and I'll write the full PRD, ending with the Reliability Check.

