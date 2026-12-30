# Provenance: United States, 119th Congress (2025-2027)

The live data repo for one Congress, still being updated. This file records where the data came from, so that a
reader can trace any bill, action or vote back to the scrape that produced it.

    country:us/state:usa/sessions/119/

| | |
|---|---|
| Bills (2026-12-30) | 21,054: HR 11,618 · S 6,088 · HRES 1,711 · SRES 1,013 · HJRES 231 · SJRES 222 · HCONRES 130 · SCONRES 41 |
| Bills with roll-call votes | 573 (951 roll calls) |
| Bill scraper | OpenStates' own, `openstates/scrapers:latest`, run daily on GitHub's runners through a proxy |
| Sources | GPO's bill-status files ([BILLSTATUS](https://www.govinfo.gov/bulkdata/BILLSTATUS/119)) and bill texts on GovInfo; roll calls from senate.gov and clerk.house.gov |
| Raw scrapes | [`govbot-openstates-scrapers/usa-119-scraper`](https://github.com/govbot-openstates-scrapers/usa-119-scraper), daily since 2025-11-27 |

## Where the data came from, in order

1. **Raw scrapes, 2025-11-27 to 2026-12-12**, kept in the scraper repo, one commit per scrape. They were formatted
   into govbot's one repo for the United States, now
   [`govbot-history/usa-legislation-pre-fresh-2026-12-12`](https://github.com/govbot-history/usa-legislation-pre-fresh-2026-12-12)
   (formatted from 2026-07-21). On 2026-11-25 its action and vote logs were rebuilt from the full raw history, so a
   line can show a `first_seen` from before 2026-07: it's the time of the scrape that first had it.
2. **Fresh repo, 2026-12-12** ([`f96eb70d`](https://github.com/govbot-data/usa-119/commit/f96eb70d)): this repo
   was made from that one at
   [`c3009e04`](https://github.com/govbot-history/usa-legislation-pre-fresh-2026-12-12/tree/c3009e041121775875425f60288974bb6c4fc698),
   with its data unchanged. The originals (bill texts and documents) moved to `refs/govbot/files`.
3. **Daily scrapes and formats since 2026-12-12**, from OpenStates' own scraper. None from 2026-12-19 to 2026-12-21.
4. **2026-12-30, votes filed under their real bill**
   ([`b3d13622`](https://github.com/govbot-data/usa-119/commit/b3d13622), govbot's formatter fix
   [chihacknight/govbot#623](https://github.com/chihacknight/govbot/pull/623)):
   - Senate votes name resolutions in mixed case ("SJRes 204"); the bills are "SJRES 204". So the formatter had
     made 109 empty placeholder bills, one per name.
   - Their votes are now filed under the real bill, and the 109 placeholders are gone.
   - The same run logged 14 votes that only the placeholders held, and 86 corrected Senate vote times.
5. **2026-12-30, 191 Senate vote lines removed**
   ([`8a7069b0`](https://github.com/govbot-data/usa-119/commit/8a7069b0)), a one-time exception to append-only.
   Senate roll-call times before 2026-10-26 had been logged 12 hours early: the scraper ignored AM/PM
   (fixed by [openstates-scrapers#5921](https://github.com/openstates/openstates-scrapers/pull/5921) on 2026-10-26).
   The early lines were
   removed and each roll call's corrected line kept. Those 191 show `first_seen` 2026-11-27, when the corrected time
   was first logged; the early lines (first seen 2025-11-27 to 2026-10-03) are in git history.

## Things to know (2026-12-30)

- **`first_seen` is when a scrape first had the line**, not when the action or vote happened (that's in the line's
  own date).
- **No subjects or summaries on any bill, and no policy area.** OpenStates' scraper reads an older layout of GPO's
  bill-status files. A fix is being tested here; see "Where this data comes from" in the README once it runs.
- **Amendment roll calls are missing.** OpenStates' scraper reads roll calls only from a bill's own actions, not from
  its amendments'. On 2026-12-30 senate.gov listed 490 Senate roll calls on bills; OpenStates' scrape that day had 304 of them. About 100
  of the House's 745 roll-call numbers are missing the same way. The fix being tested adds them.
- **Senate roll calls with no bill.** Nominations and similar votes aren't on any bill, so they aren't here.
- **Vote classification is "passage" for every vote**, amendment and procedural votes included. The motion's own
  words are in `motion_text`.
- **Action logs keep superseded wording.** Congress.gov edits action texts (e.g. "CR S4685: 1" becomes "CR S4685"),
  and the append-only log keeps both: 1,282 extra lines in 833 bills on 2026-12-12. `metadata.json` holds only the
  current wording.
- **Committee hearings aren't here.** The formatter fails to link them to bills (a known govbot bug).
- **Every bill has a `substance.jsonl`**: 21,054 on 2026-12-30. On 2026-12-12 every bill with a text version had
  its text; bills introduced in the last days wait for GPO's text. PDF links for enrolled (`/uslm/`) versions lead
  to a GovInfo error page, so those PDFs aren't read; the XML text is.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
