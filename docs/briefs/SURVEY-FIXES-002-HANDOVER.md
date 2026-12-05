# HANDOVER SURVEY-FIXES-002

**STATUS: BUILT, READY FOR DANIE'S CHECKS. Not merged. Vercel preview, simulation bot and smoke submit are NOT DONE (see below).**

Branch `claude/survey-fixes-002`, base `38efa69` (origin/main). Diff: `pricing-test.html` plus the brief and this file in `docs/briefs/`. The brief file is the full text as dispatched.

## What changed (all in `pricing-test.html`)
1. All numeric `e.g.` placeholders removed (price rows, block rows, project rows, included events/guests, `events_year`, `sz_*`).
2. New optional `pe_cheap` row (`prow('pec', ...)`) before the `pe` row; in `answers` and `LABELS`. `ordCheck` warns (never blocks) when `pe_cheap` >= `pe_pay` or >= `pe_walk`; all other pairs take the unchanged code path.
3. VAT wording: five respondent-facing strings now say "the full amount you would pay (no VAT is added)".
4. `sz_*` optional, no asterisk; `events_year` still required.
5. Share link: `?src=share` with no `src`, else `<src>-fwd` (cut to 40, URL-encoded); the `t=` token is never included.
6. `answers.reel_mode` = `inline` / `tab` / `none`. `inline` is recorded when the walk-through screen is rendered at viewport width > 760 px.
7. `SURVEY_VERSION = '2026-12-research38'`, `research38: true`, earlier flags kept.

**Flag: the VAT wording is only true while PanDaan (Pty) Ltd is not VAT-registered. It must change if it registers.**

## Self-test (S7), headless Chromium, local file, network blocked
1. No `e.g.` placeholder on any input across all 7 screens (modules rsvp+sourcing, per-guest and block blocks shown): PASS. Vercel preview: NOT DONE.
2. Package block order: `pe_cheap`, `pe_pay`, `pe_walk`. `pe_cheap` 5,000 against expect 4,000 shows the warning; 1,000 clears it. Other pairs still warn as before (module pay 9,000 vs walk 100 warns): PASS.
3. No "excluding VAT" / "ex VAT" in any rendered screen: PASS. The only remaining mentions are a code comment (line 240) and the `price_unit` description string in the payload, which respondents do not see.
4. `sz_*` not in `REQ`; `events_year` is. With `events_year` filled and brackets blank, `missing()` lists no `sz_*` / `events_year` keys: PASS by `missing()`. I did not click Next in a browser run.
5. `?src=ct-mice&t=abc` gives `...?src=ct-mice-fwd` with no token. The no-`src` case follows from the code and was not run separately.
6. `reel_mode`: width 1200 gives `inline`; 390 with the button state set gives `tab`; 390 untapped gives `none`. The tap was simulated by setting `S.reel_opened`, not by clicking.
7. Simulation bot: NOT DONE. The bot is not in this repo. My own script checked the payload only.
8. Smoke submit: NOT DONE, after merge.
- Screen count: 7 (unpriced). Priced count (8) not exercised; screen list code is unchanged.

## Payload (S6 stop line is 7,500)
Worst case (every free-text box 700 characters, all four modules, every number filled, `pe_cheap` included):
- Raw `JSON.stringify(answers)`: **7,805**, which is over 7,500 but is never sent.
- As sent, after the existing submit-time clip (`t` entries cut to 100 when over 3,900): **4,205**, under both 7,500 and the 8,192 receiver cap.
I judged the stop line on the as-sent figure. If you read S6 as applying to the raw figure, treat this as a BLOCKING flag.

## Assumptions Log
- `users` placeholder `e.g. 4` was not in the S1 list; removed per S5.
- Project rows (`proj_s/m/l`) also had numeric examples (4000/8000/15000 and 8000/16000/30000); removed per S5.
- "no VAT charged" in the priced card text was left as is: it does not tell the respondent to exclude VAT.
- A VAT mention in a code comment and the `price_unit` payload description were left; neither is respondent-facing.
- The `pe_cheap` row has its own title line ("...so cheap you would doubt the quality? (optional)") above the single box with the brief's caption, with a dash in the second cell.
- `reel_mode` uses a `reel_inline` flag in saved state, set when the screen renders wide. Inline wins over tab if both happened.
- First commit of the brief was a condensed copy; the second commit replaced it with the full text. The branch history shows both.
