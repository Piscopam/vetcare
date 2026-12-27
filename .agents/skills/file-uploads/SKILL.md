---
name: file-uploads
description: Use when building or changing code that accepts a file from a user: animal photos, spreadsheet import, voice recordings, file pickers, compression, type or size checks. Keywords: upload, photo, import, CSV, audio, F4, F6, F11. Covers `src/lib/`, `src/features/`, `tests/`.
---
Load when: a user can pick, drop or record a file that VetCare will keep or read.
Skip when: VetCare itself creates the file (a report or certificate PDF), or the task only shows files already stored.

# file-uploads

## Purpose
Put every upload through one shared checking path so that a wrong, oversized or hostile file never reaches storage.

## Steps
1. Check the status of Q18 in PRD 5.3. If it is still open, build the checking path but read the allowed types and sizes from one config file left empty, and ask Pamela. AGENTS.md section 7 says the same.
2. Write the checks once, as one shared piece of code in `src/lib/`. Every upload screen calls it. Do not copy checks into screens.
3. Run the checks in this order: size, then the real file type, read from inside the file and never from its name, then the rules for that kind of file. Plain text such as CSV has no fixed marker: check that it reads as text and that every row has the same number of columns.
4. Photos: shrink on the device before upload, to the limit in PRD 4.1. Ask before keeping an original copy.
5. Import files: read cells as plain text only. Never run a formula or program code found in a file. Reading a spreadsheet format may need a package that is not approved: ask Pamela before adding one. Do a trial run first: parse the whole file, list every bad row with its reason, and save nothing until the vet confirms.
6. Audio: record into the local store and hand the waiting work to the offline skill. Never play or open the file in a way that runs its contents.
7. On any rejection: show a plain message, save nothing and leave no half-written file.
8. Link every stored file to the ID of the record it belongs to. Store each file under a name VetCare makes itself, and never use the uploaded file's name as a path. Ask where files are kept, because the backend is undecided.
9. Write tests with sample files:
   - a valid file of each kind is accepted;
   - a program file renamed as a photo is rejected;
   - an oversized file is rejected;
   - an empty file is rejected;
   - a spreadsheet cell that starts with an equals sign is stored as text;
   - a file named like `../x.jpg` is stored under a generated name.

## Done checklist
- [ ] One shared piece of code holds all checks, and no screen has its own.
- [ ] The type is read from inside the file.
- [ ] Rejections save nothing.
- [ ] Imports show a trial-run error list first.
- [ ] Every file links to a record ID and never uses the uploaded name as a path.
- [ ] Allowed types and sizes come from the PRD answer, not from your guess.
- [ ] Every sample-file test in step 9 passes.

## Example
A vet picks `cow.jpg`, but the file is a program renamed. The shared check looks inside the file, finds it is not an image, shows "This file is not a photo" and stores nothing. A test with that sample file keeps it that way.
