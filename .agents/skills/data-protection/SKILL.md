---
name: data-protection
description: Use when building or changing how private data is stored, locked, shared or deleted: device encryption, app lock, lost phone sign-out, deletion requests, recording expiry, share links. Keywords: encrypt, lock, erase, delete, retention, share link, F25. Covers `src/sync/`, `src/lib/`, `src/features/`, `tests/`.
---
Load when: the task decides where private data is kept on a device, who can open it, how long it lives, or how it is removed or shared.
Skip when: the task only reads data through an existing screen, or changes layout or text.

# data-protection

## Purpose
Make sure private veterinary data stays unreadable to the wrong person, and disappears when it should.

## Part A: data on the device (can be built now)
1. List every place the app keeps data on a device: the local store, caches, queued files, the waiting list of changes to send (the outbox) and the service worker cache.
2. Encrypt each place. Keep the key away from the data it protects, and tie it to the vet's unlock. If the storage library is not chosen yet, stop and ask.
3. Build the lock screen so it covers the app after idle time and the data is unreadable until unlock. Locking must not drop the outbox.
4. Build lost-phone sign-out: the server marks the device as blocked, and the next time that device connects it erases its local data. When a vet signs out on the phone, warn first if items are still waiting to sync. A remote sign-out cannot warn: PRD 5.2 covers a lost phone.
5. Test by writing a known marker string, then searching the raw storage files for it. The search must find nothing.

## Part B: deletion, expiry and sharing (build after Q11, Q15 and Q17 are answered)
6. Deletion request: confirm who is asking, record the request, then run a job that removes that vet's data except records the law says to keep. Make the job safe to run again: if it stops halfway, a second run finishes the work and leaves no half-deleted record, and sync pauses for that vet while it runs. Produce a short report of what was removed and what was kept. Log the event with no record content.
7. Recording expiry: a scheduled job that removes both the server copy and the device copy after the retention time in the PRD answer.
8. Share links: use a long random code that cannot be guessed, tied to one document. Store its expiry and add a way to cancel it. An expired or cancelled link shows a plain message and no data.
9. Test the jobs and links with a test clock that you can move forward.

## Done checklist
- [ ] Every on-device place from step 1 is encrypted.
- [ ] The marker-string search of raw storage finds nothing.
- [ ] Locking keeps the outbox intact.
- [ ] Remote sign-out erases a device on its next connection.
- [ ] Deletion, recording expiry and link expiry each have a test-clock test.
- [ ] A deletion job stopped halfway finishes cleanly when run again.
- [ ] No step logs record content.

## Example
Marker `TEST-ANIMAL-77` is saved in a note. The raw-storage search returns 0 hits. A share link is created, the test clock moves past its expiry, and opening it shows "This link has expired" and nothing else.
