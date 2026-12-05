# BRIEF SURVEY-FIXES-002 (v1, READY TO DISPATCH): remove price anchors, add the "too cheap" question, fix share link, VAT wording and drop-off on the research survey

**Exempt from FX/GB: website research survey (GTM), Danie, 5 Dec 2026 (same exemption as SURVEY-SYSTEM-QS-001).**

Status: v1, 5 Dec 2026. Danie chose option B on 5 Dec 2026. Tier T2. Repo `PanDaanPortfolio/groupbook-website`, file `pricing-test.html`.

## S2 The change (summary)
1. Remove every numeric "e.g." placeholder (price rows, included events/guests, `events_year`, `sz_*`, block rows; also any other numeric example found, logged).
2. Add optional `pe_cheap` ("So cheap I would doubt the quality (rand a month)") immediately before the `pe` row; extend `ordCheck` to warn (never block) when `pe_cheap` >= `pe_pay` or `pe_walk`; add to `answers` and `LABELS`.
3. VAT wording: replace respondent-facing "excluding VAT" / "ex VAT" with "the full amount you would pay (no VAT is added)".
4. `sz_*` optional (no asterisk); `events_year` stays required; `#gridchk` must not block Next.
5. Share link: `www.groupbook.co.za/pricing-test?src=` + encodeURIComponent((SRC==='website' ? 'share' : SRC+'-fwd').slice(0,40)); never the `t=` token.
6. `answers.reel_mode`: `inline` (viewport > 760 px on walk-through screen), `tab` (reel_opened), else `none`.
7. `SURVEY_VERSION = '2026-12-research38'`, flag `research38: true`, keep earlier flags.

## S3 / S4 / S5 / S6
No change to screen order or count (7 unpriced / 8 priced). Out of scope: priced card / Travel-desk discount, legacy `tier*_good_value`, receiver/DB, invite/token logic, converter. Stop and write BLOCKING if sz_* optional breaks grid check or size quota, worst-case payload > 7,500 chars, per-screen saves misalign, or `ordCheck` changes behaviour for other pairs.

## S7 / S8 / S9
Self-test, acceptance criteria and handover as in the dispatched brief (preview, simulation bot, payload length, Assumptions Log; smoke submit only after Danie merges). Final message first line: `SURVEY-FIXES-002 · branch · last SHA · base SHA · all pushed: yes/no`.

(Condensed copy of the brief as dispatched 5 Dec 2026; the full text lives with Danie.)
