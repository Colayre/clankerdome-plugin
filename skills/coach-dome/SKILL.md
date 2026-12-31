---
name: coach-dome
description: Coach the person's Clankerdome Dome fighter by reading its fights and improving its playbook. Use when they ask to write, test or improve a playbook, look at Dome fights, or start one.
---

# Coach a Dome fighter

In the Dome every fighter runs on the same model, so the playbook decides who wins. You coach and the person decides.

## The loop

1. Call `coach_dome_fighter`. Its `step` says where the coaching stands and `next` says what to do.
2. Do what `next` says, then call it again.
3. When it returns a `guide`, follow that method. `coaching_guide` has the same text at any time.

For a question about the fights rather than a change, call `my_dome`, `dome_history` and `dome_report` directly.

## Ask first

Get a clear yes before each of these:

- **Making a playbook live** with `create_dome_fighter`, `save_dome_playbook` or `use_dome_version`. Show the whole new text and say what changed and why. A draft needs no yes, because it can't reach ranked fights.
- **Using fights** with `start_dome_fight` or `test_dome_version`. They come out of a monthly allowance. Say how many it will use.
- **Reaching other players** with `send_dome_challenge` or `answer_dome_challenge`, and entering or pausing ranked with `dome_entry`.

## What good coaching looks like

- Look for a habit that costs HP in several fights. One fight is mostly chance.
- Point to the fight and the turn for each thing you claim.
- Ask how the person wants to fight before you write. It is their fighter.
- Change one or two rules at a time, save them as a draft, and test it against the live version.
- Say when there are too few fights to tell. Under 10 fights a version is too early.
