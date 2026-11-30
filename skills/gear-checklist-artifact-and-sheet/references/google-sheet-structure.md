# Google Sheet layout for the gear checklist

Create one spreadsheet named "Gear Checklist - [Studio]" with three tabs:

1. **Gear** (master list): Role, Item, Qty, Condition, Owner. Import references/gear-sheet-template.csv here.
2. **Events**: Date, Couple, Venue, Crew, Gear set (which roles go), Status.
3. **Packing Status**: Date, Couple, Role, Item, Qty, Packed (Yes/No), Checked_By, Notes.

Rules: one row per item per event in Packing Status; Packed uses a dropdown (Yes/No); freeze the header row; add a filter on Date.

## Sync flow (honest version)
- The Google Sheet is the master list and record.
- The HTML artifact is the on-site tick view built from the sheet's Gear tab.
- Sheet to artifact: ask Claude to read the Gear tab through the Google Sheets connector and rebuild the artifact's DATA block.
- Artifact to sheet: tap "Copy as CSV" in the artifact and paste into Packing Status, or tell Claude the final ticks and Claude writes them to the sheet.
- If the artifact needs live read/write to the sheet, check the artifact capabilities first (describe_capabilities) and use only what is offered.
