# During the trip

The page is not finished at launch. Travellers keep sending things for weeks: a boarding pass, a new booking, a
list in another language, "where are the secrets?". This file covers that phase. Every change still goes
the same way: edit the trip file, rebuild, republish **to the same Artifact**.

## Check-in reminders

Offer this when the flights are in: "Want a reminder when each check-in opens?" If your environment can
schedule a message (a scheduled task, a reminder, a calendar entry), set one per flight, timed for when
**that airline's** online check-in opens, in the departure city's time zone. Windows differ: many open 24 hours
before, some 30, 48 or 72. Check the airline's own page rather than assuming. If you cannot confirm it, say so in
the reminder ("usually opens 24 hours before; try again in an hour if it is not open yet").

A good reminder is three lines: the flight (number, route, day, time), the booking reference, and where to
check in (the airline site or app). Add anything time-critical for that day that is still open, such as a
transfer that is not booked yet or a hotel with no late checkout. Keep it short. They read it on a phone.

## Boarding passes

When a traveller checks in and sends the passes (PDF, screenshot or photo):

1. Save one file per traveller in `docs/` (for example `boarding-pass-ex101-alex.pdf`).
2. Set `boarding_pass="..."` on that traveller's `pax` entry of the flight (`references/data-schema.md`).
3. Read the seat, zone or group, boarding time and gate times off the pass. Update `seat`, and add a short
   `note` to that day: "Checked in: seats 14A and 14B, boarding at 07:30, gate on the screens. Boarding
   passes are on the flight card."
4. Rebuild and republish. The pass then appears on the flight card in the Wallet and the Journey. On the
   Today "Next up" card it **replaces** the ticket, because that card is what they open at the gate.

Look in all three places before you say it is done. "I don't see the boarding pass" usually means the traveller
is looking at a card you did not check.

## New bookings and changes

- A booking confirmed by email or chat goes into the trip file as a fact, the same as before the trip. A
  transfer that was a to-do ("Book the taxi to the mountains") becomes a day note or a `TRANSFERS` entry, and
  the to-do is ticked or reworded (below).
- Change only what they told you. If a trip has two legs (out and back) and they booked one, keep the other open
  and ask about it.
- Entry forms, visas and insurance go in `PAPERS`, with any multi-page PDF listed in `DOC_PAGES`.

## Changing live lists

To-dos, packing and the other lists belong to the travellers once the page is open
(`references/collaboration.md`). Two ways to change them:

- **A database tool**, if your environment has one for Artifacts: read the row, then write with the version you
  read, so you never overwrite a tick someone made in the meantime. Use it for one-off fixes such as ticking a
  to-do they say is done, rewording one, or adding rows from a list they sent.
- **A seed patch**, otherwise. Same result, applied when each phone next opens the page.

When they send a list to merge (packing in another language, a friend's recommendations), translate it, drop
what is already there, add only new rows, and **never untick or remove anything they ticked.** Say what you
added and what you skipped as a duplicate.

## A shared map list

Travellers often keep places in a shared list in a maps app. If they share the link and your environment can
open it, read the place names, their notes and coordinates. A headless browser that records the page's network
responses is often the only way, because such lists are drawn by script. If it cannot be opened (network
rules, sign-in), ask them to paste or export the names instead. Never guess at them.

Add new places to the wishlist (`pick` rows, credited to whoever keeps the list) on the chapter where they
are. Skip the hotels they are staying in and places that are already there. Point out any that are not in a
chapter's area: a pin dropped in the wrong town is common.

## Questions about the secrets

The person who asked for the page will sometimes ask for hints. Be careful where you answer:

- **Never answer in an Artifact comment.** Every traveller can read comments. Reply there only to say the
  answer is coming privately, then answer in the private chat with the builder.
- Check what has been found: the `found` collection in the database (keyed by secret id) shows which ones
  and by whom. Give hints for the rest, gentle first ("the traveller in one of the scenes likes a long press"), and
  exact triggers if they ask again.
- A date-locked secret (the moon) that has passed unseen can be opened again: add a date to `also` on the
  `moon` secret, rebuild and republish. If it is late in the day, add tomorrow as well, so they are not racing
  midnight.
- Remind them about any sealed letters that are about to open.

## The end of the trip

The last flight gets a check-in reminder like the others. After the trip the Today view becomes a keepsake
summary on its own. Leave the page and its lists as they are, since they are part of the memory now.
