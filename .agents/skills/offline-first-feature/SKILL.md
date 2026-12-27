---
name: offline-first-feature
description: Use when building or changing anything that must work with no connection: local saving, sync, the waiting list of changes (outbox), conflicts, service worker, offline badge, queued photos or voice notes. Keywords: offline, sync, queue, conflict, F24, F4, F11, F33. Covers `src/sync/`, `src/features/`, `tests/`.
---
Load when: the task saves, reads or sends data for a feature the PRD marks Offline Yes or Partial, or touches sync code.
Skip when: the feature row says Offline No, or the task is only styling or text.

# offline-first-feature

## Purpose
Build features local-first: save on the phone, send later, never lose or silently overwrite anything.

## Steps
1. Read the feature's Offline value in PRD 3.2. If it says No, stop and use the skip rule.
2. List what the feature creates. Mark each item as a small record or a file (photo, audio).
3. Make every save go to the local store first. The screen confirms from the local save and never waits for the network.
4. Create each new item's ID on the device so that two phones never produce the same ID (the browser has a built-in way to make unique IDs). Keep the weighing or event time apart from the time of entry. PRD 5.2 covers late entries and wrong clocks.
5. Put each outgoing change in an ordered outbox (the waiting list of changes to send) with a state: waiting, sending, done, failed. Add a retry count. Send the oldest first. A file goes after the record it belongs to.
6. On reconnection, send the outbox, then fetch newer server changes and apply them in order.
7. When two sides changed the same field, keep both versions and flag a conflict for the vet to choose. Never pick a winner in code.
8. Show state: the saved-on-device badge, and on the sync screen the waiting, failed and conflict items with a retry button.
9. Write tests:
   - unit tests for outbox order and retry;
   - an end-to-end test with the network off: create, reload, item still there, reconnect, item reaches a fake server;
   - a two-edit conflict test that ends with both versions kept;
   - a two-device test that proves IDs never repeat;
   - a file-after-record order test;
   - a test that cuts the connection halfway through a send and ends with one copy on the server.
10. Run the offline check from AGENTS.md and name each feature it covered.

## When a send is cut off
- Resend a cut-off change with the same ID, so the server ignores a repeat. The server keeps every ID it has seen.
- On app start, move anything stuck in sending back to waiting.
- Mark a change done only after the server confirms it, never when the request leaves the phone.

## Done checklist
- [ ] The first write is always local.
- [ ] IDs are made on the device and tested for repeats.
- [ ] The outbox has order, states and retries.
- [ ] A conflict keeps both versions and shows a choice.
- [ ] The badge and the sync screen counts match the outbox.
- [ ] Every test listed in step 9 exists and passes.
- [ ] A cut-off send ends with exactly one copy on the server.
- [ ] The report names the features checked offline.

## Example
Weight saved offline for animal 0412: it lands in the local store and the badge says saved on device. The outbox row reads waiting. On reconnection it becomes sending, then done. If a colleague edited the same weight meanwhile, both versions are kept and the vet is asked to choose.
