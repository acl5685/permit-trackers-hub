# BBS Desk

Board of Building Standards and Building Appeals workspace, served from this hub at `bbs/`.
It uses the same sign-in as the permit trackers (Firebase project `permit-staff-tracker`).

| Tab | What it does |
|---|---|
| Dashboard | Live appeals queue from the city's `Complaint_Violation_Notices` layer: every notice whose status is *BBS/BOZA Appeal* or *BBS Appeal*, with filters, KPIs and the status history. **Start case →** opens Intake pre-filled from the notice. |
| Intake | New case: violation look-up (city GIS) and county owner look-up, then **Save** claims the next docket number. |
| Cases | Cases grouped by hearing date. |
| Agenda | Hearing agenda + memo to the CBO, Word download. |
| Resolutions | Resolution letter in the Board's format (City letterhead, footer, wording from the 2026 resolutions), Word download. |
| Settings | Hearing schedule (seeded with the Board's 2027 tentative dates), docket counter, chairman, council members by ward, chairman's signature (this browser only), backup export / import. |

Every hearing-date box (Intake, Cases, Agenda, Resolutions) picks from the hearing schedule and shows how many cases are
already set for each date; "Other date…" allows a special meeting. Choosing an agenda date fills in the previous hearing
for the minutes, and a resolution's adoption date defaults to the hearing after the one it was heard at.

Accela uses one status for BBS and BOZA appeals, so zoning appeals can appear in the queue.

## Shared storage (turn it on once)

Cases, hearing dates, settings and the docket counter are stored in Firestore collections `bbs_cases` and `bbs_meta`.
Firestore rules for the trackers' project live in the Zoning repo (`permit-type-look-up/firestore.rules`), so add this
block there, next to the other `match` blocks, and publish the rules from that repo:

```
    // BBS Desk (permit-trackers-hub/bbs)
    match /bbs_cases/{id} { allow read, write: if request.auth != null; }
    match /bbs_meta/{id}  { allow read, write: if request.auth != null; }
```

Until the rules are published, the Desk works but keeps everything **in each person's browser** (the header says
"saved in this browser", and a banner explains it). Settings → Export backup / Import backup moves cases between
browsers, and Import on the shared Desk later copies a browser's cases into Firestore.

Docket numbers are claimed in a Firestore transaction against `bbs_meta/counter`, so two people saving at the same
moment never get the same number. Deleted cases never free their number.

## Files

- `index.html` — the whole app (no build step).
- `desk.css` — the Planning Desk stylesheet, copied as is so the Desks look the same. BBS colors are set at the top of `index.html`.
- `assets/cle-logo.png` — City of Cleveland letterhead logo used on resolutions.
- `jszip.min.js` — JSZip 3.10.1 (MIT), builds the Word files in the browser.

The chairman's signature is never stored in this repo or in Firestore: each user can add the image in Settings,
and it stays in that browser.

`?offline` skips the sign-in and uses browser storage only (for testing; the GIS data is public).
