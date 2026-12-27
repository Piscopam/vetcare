Questions

Node.js version and package manager

Answer: Node.js 26.15.0 LTS and pnpm 12.29.0.
Reason: I want to use a current LTS version of Node.js and keep package management consistent with pnpm which is very fast compared to others.

Framework, TypeScript strict mode, and ORM
Answer: TypeScript with strict mode enabled, React with Vite and the PWA plugin, Prisma as the ORM.
Reason: This gives me a structured frontend and helps catch errors early. Prisma will make database operations easier to manage.

Test coverage, and why it covers core logic only
Answer: Proposed minimum of 80% coverage.
Reason: I want important operations and rules tested properly without spending time chasing coverage for every UI detail.

Antigravity setup: which surface do you use (desktop app, IDE or CLI), and is there already a GEMINI.md or .agents/rules/ folder? Default: a single AGENTS.md at the repo root, no GEMINI.md.
ANSWER: DEFAULT 
Reason: I want one central instruction file for the AI agent so project rules are easy to find, manage and maintain without duplicating instructions

PRD location: the PRD is a doc in Claude, so the pointers need a file path. Default: you export it to docs/PRD-v0.2.md and AGENTS.md points to that path.
Answer: Default.
Reason: So the agent can access the PRD directly from the project 

Language, framework, runtime and package manager: Default (proposal): TypeScript, React with Vite and a PWA plugin, current Node LTS, npm. I would pin exact versions at write time.
ANSWER: TypeScript, React with Vite and a PWA plugin, current Node LTS, pnpm.
Reason: I want a modern, fast and consistent stack for building an offline-capable web app, with fixed versions to reduce compatibility issues.

Backend, hosting and database: Default (proposal): a managed backend with a relational database, such as Supabase. Hosting region depends on Q6, so it would stay an open item.
ANSWER: PostgreSQL running locally in Docker for development. Production will use a managed backend and database, with the hosting provider and region still to be decided.
Reason: Docker provides a consistent local development environment, while a managed database will make production deployment easier. 

Offline storage and sync: the PRD names no library. Default: browser local database with a sync layer, library left as an open item until your technical lead chooses.
ANSWER: DEFAULT 
Reason: VetCare must work offline on farms and sync records when internet access returns. I want to choose the library after reviewing the technical options.

AI provider and model: Default (proposal): an LLM through an API (the PRD suggests Claude), with the model name pinned at write time. AI calls live only in src/ai/, and prompts in src/ai/prompts/.
ANSWER: DEFAULT
REASON: I want to use AI for VetCare's assistance features while keeping AI code and prompts separate from the rest of the application. 

Voice, messaging and payment providers: Q5 and Q7 are open. Default: list all three as open items, so no code is written for F11, F17 or F26 until you decide.
ANSWER: Voice input should work offline by recording audio and saving it for transcription when internet access returns. Messaging (F17): In-app notifications are a Must-have. SMS and WhatsApp reminders are Should-haves. Payments (F26): VetCare will support debit cards, bank transfers and USSD at launch. OPay and other digital wallets can be considered later. 
Reason: I want essential features to work reliably, even without internet, while keeping provider choices open until I compare the available options.

Approved commands: Default (proposal): npm install, npm run dev, npm run build, npm run lint, npm run typecheck, npm test, npm test -- <file>, npm run test:offline, npm run preview.
Answer: pnpm install, pnpm add <package>, pnpm run dev, pnpm run build, pnpm run lint, pnpm run typecheck, pnpm test, pnpm test <file>, pnpm run test:offline, pnpm run preview. 
Reason: I want the agent to use pnpm consistently and work quickly when installing dependencies, adding packages, running the app, and executing tests and checks.

Tests and minimum checks: Default (proposal): Vitest for unit tests, Playwright for offline and end-to-end tests, tests in tests/. A task is done only when lint, type-check, tests and the feature's own "Done when" pass.
Answer: Default. and ESLint for linting. Tests will be kept in tests/.
Reason: I want to test both normal features and offline behaviour before considering any task complete and I want to test individual features as well as the complete app, including how it behaves offline. 

Folders: Default (proposal): src/features/, src/components/, src/lib/, src/ai/, src/sync/, tests/, docs/, and content/clinical/ (read-only, supplied by the validating vet).
ANSWER: DEFAULT 
Reason: I want the project files organised so features, shared components, AI, offline sync, tests and documentation are easy to find. Clinical content must remain controlled by the validating vet.

Naming: Default: kebab-case files, PascalCase components, camelCase functions, UPPER_SNAKE environment variables, checked by ESLint rules.
Secrets: Default: .env.local is git-ignored, and .env.example lists names only. Key names would cover the AI, payment, messaging, speech and backend services. Please confirm or give the names you already use.
ANSWER: DEFAULT Get my approval before applying it. Never make unapproved database changes.
Reason: I want consistent naming and proper secret protection, while keeping control over changes to the project and database.

Database changes and Git: Default: the provider's migration tool, and you approve every schema change. Branches are feat/F<ID>-name, commits start with the feature ID, and you merge.
Answer: Use the provider's migration tool. The agent may create migration files but must never run or apply them. I will review and apply migrations. Use branches named feat/F<ID>-name, and commits must start with the feature ID. The agent may commit to feature branches but must never push to a remote repository. I handle pushes and merges.
Reason: I want to review database changes before they are applied and keep control of what gets pushed and merged.

Clinical content: Q3 is open. Default: the agent only reads files in content/clinical/ supplied by the validating vet, and stops if the folder is empty.
Answer: Default. The agent must only read files in content/clinical/ supplied by the validating vet. If the folder is empty, it must stop before implementing any feature that depends on clinical content.
Reason: I want all clinical information to come from approved sources, not assumptions made by the AI agent.

Open questions that touch the first build: Default: Q1 (licence check), Q5 (voice offline), Q6 (data location), Q7 (payments), Q11 (record ownership) and Q14 (calf records). The agent would stop and ask on each one.
Answer: The agent should identify unresolved questions and ask for decisions before implementing features that depend on them. It should not stop unrelated development. Questions that do not affect the current task can remain open and be revisited when needed. It must not make assumptions or silently decide on my behalf.
Reason: I want development to continue where possible, while ensuring important decisions are made by me before dependent features are implemented.

