# BRIEF SURVEY-FIXES-002 (v1, READY TO DISPATCH): remove price anchors, add the "too cheap" question, fix share link, VAT wording and drop-off on the research survey

**Exempt from FX/GB: website research survey (GTM), Danie, 5 Dec 2026 (same exemption as SURVEY-SYSTEM-QS-001).**

**Status:** v1, 5 Dec 2026. Danie chose option B on 5 Dec 2026 ("B") after an outside review of the survey. Facts in S1 read by Claude from the live page `https://www.groupbook.co.za/pricing-test` on 5 Dec 2026.
**Tier:** T2. Website repo only, public survey page, additive payload keys, no receiver or database change.
**Repo:** `PanDaanPortfolio/groupbook-website`, file `pricing-test.html` (local `C:\Users\loeri\groupbook-website`).
**Golden Rule (D79):** not applicable (marketing-website survey, not GroupBook 2.0).
**Why now:** the live version (`2026-11-research37`, since 11 Nov) has 0 answers on PROD (checked 5 Dec). Club Travel is about to send it to its MICE members (`src=ct-mice`). Changing the questions now costs nothing.

## S0 Decisions (Danie, 5 Dec 2026)
1. Scope = option B: quick fixes plus ONE extra price question on the package ("so cheap I would doubt the quality"). Not the full four-question method on every row.
2. The priced card / Travel-desk discount mismatch is OUT of scope (only shows on `src` containing `priced`, none in use). Logged for a later brief.
3. Brief and handover: Code commits this brief to `docs/briefs/SURVEY-FIXES-002.md` on its branch as the first commit, handover beside it (as SURVEY-SYSTEM-QS-001).

## S1 Verified facts (Claude, live page, 5 Dec 2026)
- `SURVEY_VERSION = '2026-11-research37'`; flag `research37`. Changing the version resets saved state (`if(S._v!==SURVEY_VERSION){ S={_v:SURVEY_VERSION} ...}`).
- `var SRC = (new URLSearchParams(location.search).get('src')) || 'website';` The receiver stores `source` cut to 40 characters (edge function `survey` v3, PROD; answers cap 8,192 characters).
- Numeric "e.g." placeholders present (one each): `e.g. 4000` / `e.g. 12000` (package `pe_pay` / `pe_walk`, via `prow('pe', ...)`), `e.g. 30` / `e.g. 80` (per guest `pg_pay` / `pg_walk`), `e.g. 2500` / `e.g. 6000` (each module, `mod_<x>_pay` / `_walk`), `e.g. 60` / `e.g. 2000` (`inc_events` / `inc_pool`), `e.g. 40` (`events_year`), `e.g. 2` (every `sz_<bracket>`), plus the block-price rows (match by name). `e.g. 35 000` appears only in a code comment.
- Helpers: `prow(key,title,a,b,req,unit)` (a, b = `[datakey, caption, placeholder]` or null for a dash); `lrow(label,key,ph,req,dec)`; `num(key,label,hint,ph,required,dec,unit)`. `REQ[key]=true` marks a field required.
- Size brackets: `BK.map(... lrow('Events of '+BKL[k]+' guests','sz_'+k,'e.g. 2',true))` = all required; `events_year` is required (`num(... ,true, ...)`).
- `ordCheck(el,k,val)` warns (never blocks) when `<x>_pay` > `<x>_walk`.
- Wording "excluding VAT" appears in several `UNIT(...)` / prompt strings and in the package prompt ("Enter an amount in rand a month, excluding ..."). PanDaan (Pty) Ltd is NOT VAT-registered (Danie, 26 Sep 2026).
- Payload: `var gv=null, te=tf?n(S.pe_walk):null;` so `tier*_good_value` are always null; the expected price lives in `answers.pe_pay`. Leave this as is (S4); the converter reads `answers` (separate task a79).
- Thank-you screen: `var share = 'www.groupbook.co.za/pricing-test?src=share';` used in both end views.
- Walk-through: below 760 px the iframe (`.reelwrap`) is hidden and a button (`.reelmob`) opens `/in-motion` in a new tab, setting `S.reel_opened=true`. On desktop nothing records that the inline walk-through was shown.

## S2 The change
1. **Remove every numeric example** from placeholders listed in S1 (price rows, included events/guests, `events_year`, `sz_*`, block rows). Placeholder becomes empty. Do not add other examples.
2. **Add one question to the package price block**, immediately before the existing `pe` row, same screen:
   - key `pe_cheap`, label "So cheap I would doubt the quality (rand a month)", caption on the same package ("for this whole package"), empty placeholder, **optional** (not in `REQ`). Use `prow('pec', '<title>', ['pe_cheap','So cheap I would doubt the quality (rand a month)',''], null, false)` or equivalent without changing `prow`'s behaviour for other rows.
   - Extend `ordCheck` so it also warns (never blocks) when `pe_cheap` >= `pe_pay` or `pe_cheap` >= `pe_walk`, with plain wording, e.g. 'Please check: "So cheap I would doubt the quality" (R…) is not below "I would expect" (R…).'
   - Add `pe_cheap` to `payload().answers` and `LABELS`.
3. **VAT wording:** replace every respondent-facing "excluding VAT" / "ex VAT" with "the full amount you would pay (no VAT is added)". Keep the rest of each sentence. (True while PanDaan is not VAT-registered; flag in the handover that this must change if it registers.)
4. **Size brackets optional:** `sz_*` rows no longer required (pass `req=false`), remove their asterisks. `events_year` stays required. The `#gridchk` check must not block Next when brackets are blank.
5. **Share link keeps its source:** `share = 'www.groupbook.co.za/pricing-test?src=' + encodeURIComponent((SRC==='website' ? 'share' : SRC + '-fwd').slice(0,40))`. Never include the `t=` token. (A forward from `ct-mice` arrives as `ct-mice-fwd`; from `review-clubtravel` as `review-clubtravel-fwd`, still excluded from analysis by the `review` prefix.)
6. **Record how the walk-through was seen:** add `answers.reel_mode` = `'inline'` if the respondent reached the walk-through screen with viewport width > 760 px (iframe shown), `'tab'` if `reel_opened` is true, else `'none'`. Do not block Next.
7. **Version:** `SURVEY_VERSION = '2026-12-research38'`, add flag `research38: true`, keep earlier flags.

## S3 Implementation notes
- Match by name, not line number.
- No change to screen order or count (7 unpriced / 8 priced); per-screen progress saves must still line up.
- Payload grows by under 100 characters; Code measures the worst case and reports it.

## S4 Out of scope
Priced card prices and the Travel-desk discount (`TDESK`, `pkgPrice`); legacy `tier*_good_value` columns; receiver, database, Edge Functions; invite/token logic; any copy change not listed in S2; the converter `survey32_to_model.py` (separate task a79: must read `pe_pay`, `pe_cheap`, `pe_walk`, `reel_mode`).

## S5 Decision tree
- An example placeholder not listed in S1 is found on a numeric input: remove it too and list it in the Assumptions Log.
- A "VAT" mention appears in a non-price sentence: change it only if it tells the respondent to subtract or exclude VAT; log it.
- `SCREENS` count or `SURVEY_VERSION` differs from S1: record the actual values; continue only if S2 still fits.

## S6 BLOCKING
Stop and write BLOCKING if: making `sz_*` optional breaks the grid check or the size quota logic; the worst-case payload exceeds 7,500 characters; per-screen saves stop lining up; or extending `ordCheck` changes behaviour of any other pair.

## S7 Self-test
1. Branch preview for the last SHA (READY) and locally: no numeric "e.g." placeholder on any input (search the rendered DOM for `placeholder="e.g.`).
2. Package block shows three boxes in order: too cheap, expect, too expensive; `pe_cheap` optional; out-of-order values warn but do not block.
3. Every price prompt shows the new VAT wording; no "excluding VAT" left in respondent-facing text.
4. Leave all size brackets blank with `events_year` filled: Next works.
5. Thank-you screen with `?src=ct-mice&t=abc`: share text reads `...?src=ct-mice-fwd` with no token; with no `src`: `...?src=share`.
6. `reel_mode`: desktop width → `inline`; 390 px width with the button tapped → `tab`; 390 px without tapping → `none`.
7. Survey release rule (27 Oct): run the simulation bot, every answer arrives as typed, report the worst-case payload length.
8. One smoke submit on `https://www.groupbook.co.za/pricing-test?src=smoke` happens only AFTER Danie merges (previews cannot submit: CORS). Claude checks the row and deletes it with Danie's explicit yes.

## S8 Acceptance criteria
1. No numeric example placeholders remain.
2. `pe_cheap` exists, optional, in `answers` and `LABELS`; order warnings cover all three package values.
3. No respondent-facing "excluding VAT"; new wording present.
4. `sz_*` optional; `events_year` required; Next not blocked by the grid check.
5. Share link carries the source as specified, never the token.
6. `answers.reel_mode` present with the three values.
7. `SURVEY_VERSION` is `'2026-12-research38'`, `research38: true`.
8. Screen counts unchanged (7 / 8); progress saves line up.
9. `git diff --stat` shows `pricing-test.html` only (plus brief and handover under `docs/briefs/`).
10. Simulation bot run; worst-case payload reported and under 7,500 characters.

## S9 Handover and Danie's steps
Handover file with commit SHA, preview READY state, self-test results, payload length and the Assumptions Log. Cloud session, push after each fix; first line of the final message: `SURVEY-FIXES-002 · branch · last SHA · base SHA · all pushed: yes/no`. Danie merges the website repo himself in PowerShell; Claude then checks the live page, runs the smoke submit (S7.8) and only then hands Karen the members' note and the `src=ct-mice` link.
