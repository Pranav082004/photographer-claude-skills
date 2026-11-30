---
name: gear-checklist-artifact-and-sheet
description: Use when a studio needs a role-wise wedding gear checklist as a tick-able artifact for the crew, linked to a Google Sheet master list for gear, events and packing status.
---

# Gear Checklist: Artifact + Google Sheet

Give the crew a phone-friendly tick checklist (artifact) backed by a Google Sheet so no camera, battery or card is forgotten.

## Before you start, ask for
- Gear inventory with quantities and the roles in the crew.
- Event date, couple and venue, travel mode (car, train, flight).
- Whether Google Sheets is connected and where the sheet should live.
- Special needs: night event, drone, destination, monsoon.

If something is missing, make a reasonable assumption, label it clearly, and continue instead of stalling.

## Steps
1. Build the checklist data by role: core gear, redundancy (spare body, batteries, cards), consumables, power, data offload.
2. Add pre-event, in-event and post-event checks (offload and backup at the end of each day).
3. Open assets/gear-checklist.html, replace the DATA block with the studio's real list, and publish it as an artifact.
4. Prepare the Google Sheet using references/google-sheet-structure.md and import references/gear-sheet-template.csv; if the Google Sheets connector is available, create the sheet and fill the tabs after the owner agrees where to save it.
5. Explain the sync flow: Sheet is the master; the artifact is the on-site tick view; use Copy as CSV or ask Claude to write final ticks back.
6. Give a short packing briefing for the crew: pack and verify the night before, label cards and batteries by number.

## Variations
Pick the variation that matches the request, or combine them. If the user doesn't say, offer the two most relevant.
- **Standard wedding list**: Indoor and outdoor wedding day.
- **Destination / flight list**: Weight-optimised, carry-on strategy.
- **Video team list**: Gimbal, audio, lighting, drone.
- **Night event list**: Sangeet and reception low-light kit.
- **Monsoon list**: Rain covers, silica gel, backups.
- **Multi-event sheet**: One master sheet with a packing tab per event.

## Bundled files
- `assets/gear-checklist.html`
- `references/gear-sheet-template.csv`
- `references/google-sheet-structure.md`

## Output
A published checklist artifact, a ready Google Sheet (or its CSV and layout if no connector), and a one-page crew packing note.

## Quality checks
- Never write to the owner's Drive without telling them the file name and location first.
- Assume something will fail: always list spare batteries, cards and a backup body.
- Label every card and battery by number to avoid confusion on the day.
- Re-read the output as the client or the crew member would: is every line clear and usable without extra explanation?

## Studio context
Studio context: write for Indian wedding photographers and studio owners in peak wedding season. Use simple English, and Hinglish when the audience is a family or WhatsApp. Use INR (₹), UPI, GST and Indian ritual terms correctly. Never invent facts, prices, availability, reviews or legal/tax certainty: leave [placeholders] and ask the owner. The owner approves anything sent to a client.
