# Provenance: United States, 119th Congress (2025-2027)

The live data repo for one Congress, still being updated. This file records where the data came from, so that a
reader can trace any bill, action or vote back to the scrape that produced it.

    country:us/state:usa/sessions/119/

| | |
|---|---|
| Bills (2026-12-31) | 21,054: HR 11,618 · S 6,088 · HRES 1,711 · SRES 1,013 · HJRES 231 · SJRES 222 · HCONRES 130 · SCONRES 41 |
| Bills with roll-call votes | 573 (1,208 roll calls) |
| Bill scraper | Since 2026-12-31: govbot's fix of OpenStates' scraper (see "Where this data comes from" in the README), image `ghcr.io/govbot-openstates-scrapers/openstates-scrapers@sha256:005083830162e34fd11b7c334fdb311fce5ef7763bff77f23a2852cfc1d2c000`, run daily on govbot's home runner. Before that: OpenStates' own, `openstates/scrapers:latest`, on GitHub's runners through a proxy |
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
6. **2026-12-31, first run of govbot's fix**
   ([`76e8ebdc`](https://github.com/govbot-data/usa-119/commit/76e8ebdc)): 257 roll calls added (Senate 165,
   House 92), mostly votes on amendments, on 35 bills. Subjects are now on 5,338 bills, summaries on 5,706 and
   policy area on 20,682. These lines show `first_seen` 2026-12-31T13:54:38Z, that run's time.

## Things to know (2026-12-31)

- **`first_seen` is when a scrape first had the line**, not when the action or vote happened (that's in the line's
  own date).
- **Subjects and summaries are only on bills that have them.** Congress's researchers (CRS) add subjects and
  summaries some time after a bill is introduced, so many recent bills have none yet. Policy area is on almost
  every bill.
- **A few roll calls on bills are still missing.** Of the 490 Senate roll calls on bills that senate.gov listed on
  2026-12-30, 9 are procedural motions (to recess, adjourn, table…) that GPO's bill-status files don't list on the
  bill. 8 House roll-call numbers are missing too. When senate.gov fails to send a roll call, the scrape skips it
  and picks it up a later night: on 2026-12-31, 10 Senate roll calls were skipped this way and aren't here yet.
- **Substance lags for bills with no subjects or summaries yet** (about 13,000): their `substance.jsonl` still
  says subjects and summaries are "stopped" until each bill is next rebuilt. Their `metadata.json` is right. A
  rebuild of every bill after a settings change isn't built yet.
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
