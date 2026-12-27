---
name: payments-integration
description: Use when building or changing payments, plans or billing: card or USSD checkout, bank transfer confirmation, provider events, test mode, plan limits. Keywords: payment, billing, plan, webhook, USSD, card, bank transfer, F26, S21. Covers `src/features/`, `src/lib/`, `tests/`.
---
Load when: a task touches checkout, plan changes or payment confirmation.
Skip when: the task only shows the current plan's name on screen.

# payments-integration

## Purpose
Change a plan only when a payment is truly confirmed, once, and never handle card details.

## Steps
1. Confirm that Q7 is answered and a provider is chosen. If not, stop and ask. Read the provider's test-mode documents and list every event it can send: success, failed, cancelled, pending and repeated.
2. Use the provider's own payment page for cards, so card details never enter VetCare code.
3. Change a plan only from a provider event that passes the provider's check that it is genuine, or from an administrator action for bank transfers. Never change a plan because the browser came back to a success page. Before any change, check that the paid amount and currency match the plan's price.
4. Make event handling safe to repeat. Store each provider event ID. Handling the same event twice must change nothing.
5. Bank transfer: the vet submits a transfer reference, an administrator confirms it, then the plan changes and the action is logged with who and when.
6. Failure states: failed and cancelled leave the plan as it was. Pending shows a waiting message.
7. Check plan limits in one function that is called whenever an animal or farm is added. The upgrade prompt follows F26.
8. Write tests against the provider's test mode:
   - one test per event type;
   - the same event sent twice changes the plan once;
   - a forged event with a wrong signature is rejected;
   - an event with the wrong amount does not upgrade;
   - a browser return without an event does not upgrade;
   - a bank transfer upgrades only after the administrator confirms;
   - an order whose event never arrives is settled by the status check;
   - a late paid event after an unconfirmed order upgrades the plan once;
   - an older pending event arriving after paid changes nothing;
   - two taps make one order, and two devices at the plan limit leave one winner.
9. Payment code is ask-first too (AGENTS.md section 8). Run its checks when done.

## When events go wrong
- Missing event: once an order has been pending for 2 minutes, ask the provider for its status directly. Repeat every 5 minutes. After 30 minutes, stop and mark the order unconfirmed, not failed, and tell the administrator. A verified late event still moves an unconfirmed order to paid.
- Out of order: store the provider's status time with the order. Apply an event only if it is newer than the stored one, and never move paid back to pending.
- Double tap: allow one open payment per vet. A second tap returns the same open order.
- Two devices at once: count and add in one step on the server, so two devices cannot both take the last slot. Ask Pamela what happens to an offline change that would pass the limit at sync, because no PRD line says.
- Dropped connection: when the vet returns, show the order's real state from the status check, never a guess.
- The 2, 5 and 30 minute values are approved starting values. Keep them in one setting and check them against the chosen provider's documents once Q7 is answered.

## Done checklist
- [ ] Provider and test-mode documents were read.
- [ ] Cards go through the provider's own payment page only.
- [ ] Plans change only from a verified event or an administrator action.
- [ ] Repeated events change nothing.
- [ ] Limits are checked in one function.
- [ ] Every test in step 8 passes.
- [ ] The paid amount and currency are checked against the plan's price.
- [ ] A missing, late or out-of-order event ends in the right plan state, with a test for each.
- [ ] Double taps and limit races give one result.
- [ ] The report links Pamela's go-ahead for the payment change.

## Example
Dr. Bello pays for a larger plan. The provider sends "paid" for order 881 and then sends the same event again. The first run upgrades the plan and stores the event ID. The second run finds the ID already stored and does nothing. A test replays the event and expects one change.
