# Handoff

Read this after `CLAUDE.md` and `docs/content-rules.md`. Whoever finishes a job updates this file in the same PR: what went live, what is waiting and on whom. Keep it short; delete items once they're done.

Last updated: 2026-12-04 (after PR #237)

## State

- `main` is live. The working branch `claude/push-main-origin-ji9wu2` is reset to `main` after every merge, so it should hold only unmerged work.
- Nothing on the branch.
- Pending brief, not started: YouTube playlist embed on the Chicago article.

## Recently live (newest first)

- **#237 (Dec 4):** Chicago reel card cover swapped to George's 4:5 crop (1080x1350) on `/ig` and `/fb`.
- **#235 (Dec 4):** Chicago reel card at the top of `/ig` and `/fb` (`chicago-reel`, links to the Chicago article top, no `#slides`; cover `assets/chicago-reel/01-cover.png`). This handoff file and its `CLAUDE.md` pointer.
- **#234 (Dec 2):** best-time page December title ("December Is the Quietest Month to Buy in St. Louis. There's One Catch."), December description, Quick Answer now "November through January… December is the quietest", December carousel cover. `/ig` and `/fb` have a December card on top (dated Dec 2, `best-time-december`); the November card keeps its own cover, `assets/best-time-pack/01-cover-november.jpg`.
- **#233 (Nov 24):**
  - Retitles: neighborhoods index (91 pages, no "84"), Federal Pacific, home inspection.
  - Zillow page:
    - retitled "I Was a Zillow Premier Agent. Your Tour Request Goes to Someone Like Me."
    - contact-flow interactive after the H1, using George's Glenpark listing as it looked while for sale, routed to a Zillow Preferred agent or the call center
    - referral-brokerage opening, "Inside Flex" (George's account: 33% off the top then, tracked funnel, lead volume tied to closings, booted for missing metrics), "Zillow Preferred: The Same Model, a Higher Bar"
    - 18 FAQ questions in sync
- `/articles/zillow-pay-to-play-system` has 301'd to the Zillow page since Oct 17 (PR #69). No action needed; old GSC impressions predate the redirect.

## Waiting on George

- **Zillow wording elsewhere.** The Zillow privacy-offer rule in `docs/content-rules.md` and the one-line `zl-tease` teasers on other pages still say "an agent who paid Zillow for that ZIP code." The Zillow page now uses "an agent who pays Zillow, usually a share of their commission at closing" (Preferred) plus the call center. Needs George's OK to update the rule, then the teasers.
- **Zillow Preferred standards source.** The "Higher Bar" section's requirements (invite-only, Zillow Pro, closed-sales record, Follow Up Boss, standards to stay eligible) came from search summaries of zillow.com/preferred and agent guides; the session couldn't open those pages. No metric numbers are published on the page. Confirm with George or a readable source.
- **Zillow Q3 2026 figures** (about two-thirds of connections to Preferred, more than 75% by end of 2026, 100% in H1 2027) also came from search quotes of Zillow's SEC shareholder letter, not the letter itself.
- **"Sells the connection."** The content rule says don't describe Zillow as selling leads, so the page says "connecting you to an agent who pays Zillow." George would have to change the rule to use "sells."
- **December ig/fb card date.** Dated Dec 2 because the real post date wasn't known. Fix if George posts on another day.
- **Southampton** "without the name premium" claim, and the **Patch $148K (63111)** figure: George's call on each.
- **Quick Answers collapse site-wide** (the `.qa-fold` used on the price-reduction and bigger-problem pages): offered as a pilot, not approved.
- **Monthly title reminder** for the best-time page: offered, not set up. The Dec 1 reminder was a one-off scheduled task.

## Waiting on data

- **MARIS lease export:** for a sourced house rent on both rent pages. Rent stays $1,298 until then.
- **CWE condo export:** the Central West End page is on hold until it comes (George: "CWE should get condo").
- **November closings (early December) and Nov–Dec 2025 sales:** for the master sheet.
- **Property Sub Type column** added to George's saved Realty Tools search.

## On hold (needs George's go)

- Home inspection price-by-size and termite price (Set B).
- Ritenour and Fort Zumwalt data.
- Single-family InfoSparks re-pull.
- The Oct 30 tool refresh.
- Chicago mover costs.
- Before You Offer rebuild with Jefferson County year-built (the master sheet now has it).
- Quick Answers for school-district pages; Quick Answers for 43 neighborhood pages that lack them.
- MHDC rates section (waiting on George's lender).
- Refresh the St. Louis County school-district study to Oct 30 MLS data.

## Master sales sheet ("STLHJ Market Stats", George's Drive)

- Google Sheet id `1Tiu8I2dTlmltNz3tugq8OX38NUNDa_M9jFN3-gFkO4o`, folder `1RhMbqUrV0lit7aGHfcAOTvxlhQ8H0OeI`.
- Tabs:
  - **Stats:** formulas; blank under 5 sales.
  - **Settings:** B1 is the latest close date, B2 is 12 months back, B3 is the minimum sales (5).
  - **Sales:** one row per sale.
  - **Notes.**
- Loaded:
  - St. Louis County QA-clean (2,873 sales)
  - Jefferson County Realty Tools + AppraisalWorld (758)
  - October 2026 export for both counties (414 new)
  - St. Louis City vacant/owner-occupied single-family (625)
- Excluded: condos, current-tenant listings, manufactured homes.
- City sales are placed in neighborhoods by map point against the 88 official boundaries (SLU openGIS `stl_boundary_nhood`). Dogtown = Clayton-Tamm + Franz Park + Hi-Pointe.
- The build script lived in the session scratch folder and is gone. A rebuild means re-deriving it from the Sales tab layout above. Raw MLS files never go in the repo.

## How a job ships

1. Work on `claude/push-main-origin-ji9wu2`. Commit and push there; don't open a PR until George says "push."
2. On "push":
   - open the PR and squash-merge it with `gh api` (REST only; `gh pr` doesn't work in cloud sessions)
   - reset the branch to `origin/main` and force-with-lease push
   - check `commits/<sha>/check-runs` for Cloudflare Pages
3. After content changes, run the scripts `CLAUDE.md` names:
   - `build-search.py` after any content change
   - `build-og.py` after a title change. It re-renders every card and deletes cards for noindex pages, so either revert the unrelated card diffs, or render just the changed page's card by calling its `title_of` / `eyebrow` / `has_calc` / `slug` and `scripts/og/render.js`.
   - `build-site-index.py`, `fold-tables.py` and `build-lesson-strip.py` as `CLAUDE.md` says.
4. Head tags must sit on one line each. `build-site-index.py` and `build-og.py` skip or duplicate tags that wrap across lines.
5. Check every changed page at 390px:
   - no sideways scroll
   - no JS errors
   - links resolve
   - JSON-LD parses
   - FAQ schema matches the visible questions

   A local server that honors `_redirects` is needed to test redirects. `python3 -m http.server` is enough for everything else.
6. dateModified moves only on substantial content changes (20+ words, or 2+ numbers within 8 words). Retitles and wording fixes don't count.
