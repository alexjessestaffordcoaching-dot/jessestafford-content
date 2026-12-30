# Jesse Review Report

**Draft:** drafts-agy/2026-12-19-ai-drafts-review-own-rating/ (Website written first: site-article.md; Medium rewrite: medium-article.md)
**Date:** 2026-12-24
**Word count:** Website 1,635 (~7 min read) | Medium 1,295
**Titles:** Website "Using AI to Write Performance Reviews the Right Way" | Medium options in metadata.json
**Scheduled publish:** TBD (Jesse-owned)

---

## Outline (Arc Brief)
**Thesis:** Using AI to write performance reviews works only when you use it to sharpen your thinking before the conversation, because the score is just HR paperwork and the moment you let a tool do the judging for you, you lose the ability to explain your feedback without looking at your notes.
**Reader outcome:** After reading this, the reader can run a four-step review process that uses AI to deepen their feedback while keeping the rating judgment, the behavioral evidence, and the face-to-face conversation squarely in their own hands.
**Agenda:**
1. What Happens When Both Sides Use AI to Write Performance Reviews
2. The Score Is HR's Spreadsheet. Your Job Is the Feedback.
3. Pass the "No-Notes" Test Before You Walk Into the Room
4. Monday action: On Monday Look For Where You Are Outsourcing Judgment

**Outline score:** 72/80 CLEAR

| Dimension | Score |
|---|---|
| Thesis & promise | 9/10 |
| Agenda & signposting | 9/10 |
| Transition logic | 9/10 |
| Story-to-claim fit | 9/10 |
| Application usability | 9/10 |
| Hook potential | 9/10 |
| Platform distinctness | 9/10 |
| Voice potential | 9/10 |

**Deviations from outline:** None.
**Parking lot:** Story 88 (AI survey data) and Story 96 (AI SOW summary) cut because Jesse's 2026-12-21 discovery reply gave direct 2-year AI review workflow material; generic prompt/PII checklists cut; detailed 50% PIP success mechanics cut.

## Story Used
Jesse's 2026-12-21 discovery reply (`jesse-discovery-reply.md`): everyone on Jesse's team has used AI for performance reviews for 2 years, spotting AI slop in self-reviews, his 4-step workflow (working stack-rank -> saved AI review instructions asking deeper questions -> honest rating -> align to stack rank), and his "explain without reading your notes" manager test. Paired with Story 101 (inheriting a low performer with 20 years of glowing reviews), Story 52 (fixed-budget compensation tradeoffs), Story 54 (SBI feedback formula), and Story 29 (narrowing to 2-3 key behaviors).

## Sources Referenced
- `drafts-agy/2026-12-19-ai-drafts-review-own-rating/jesse-discovery-reply.md`: Jesse's 2026-12-21 discovery reply
- `memory/stories/story-101-low-performer-20-years-glowing-reviews.md`: Story 101
- `memory/stories/story-52-compensation-decisions-from-inside.md`: Story 52
- `memory/stories/story-54-transitioning-new-manager-feedback-formula.md`: Story 54
- `memory/stories/story-55-50-percent-pip-success-rate.md`: Story 55
- `memory/stories/story-29-inherited-manager-feedback-overload.md`: Story 29
- Highwire "Who's Managing Whom" report (Oct 2026, via HR Leader): 78% of U.S. managers used AI for feedback/reviews, 16% of employees told
- The Talent Strategy Group 2026 Performance Management Report (via HR Dive): 82.5% tie performance outcomes to merit increases, 19.2% require manager training
- Lattice & Worknice 2026 guides on AI-assisted reviews

---

## Karen Flagged for Jesse
Nothing flagged (0 violations on Pass 2 and Pass 3 after fixes; all `rules-lint.js` checks CLEAR).

## Jordan Flagged for Jesse
Nothing flagged (all priority flags resolved in Sam Pass 2 and Pass 5).

## Cold Read (Dale)
- **Website (`cold-read-site.md`):** 5 flags (2 High, 3 Medium) — all 5 fixed by Sam in Pass 3.6 (`cold-read-fixes-site.md`): reconciled the score-vs-spreadsheet contradiction, unified Section 3 around the no-notes test + behavioral formula, replaced developer jargon (`custom AI skill`, `architecture review`) with plain business terms (`saved set of review instructions`, `quarterly planning meeting`), added a concrete AI follow-up question example, and varied repeated `without looking at your notes` phrasing.
- **Platforms (`cold-read-platform.md`):** 9 flags (5 High, 4 Medium) — all 9 fixed by Sam in Pass 5.6 (`cold-read-fixes-platform.md`): tied Highwire 78%/16% to secrecy/disclosure rather than prose detection, reconciled the HR spreadsheet vs. merit pay phrasing, clarified the working stack-rank order, replaced `"unlocked"` and the unsupported `"no longer in the right role"` claim in `medium-article.md`, aligned `linkedin-post.md` around pay/calibration + bridged the closing no-notes question, and removed the unintroduced 20-year-file reference and `"Why?"` jump in `linkedin-post-2.md`.

## Reader Score (Reese)
| Dimension | Score |
|---|---|
| Hook strength | 9/10 |
| Structural clarity | 9/10 |
| Argument density | 9/10 |
| Tone consistency | 9/10 |
| Closing strength | 9/10 |

Platforms: Medium 9/9/9/9/9 CLEAR | LinkedIn #1 9/9/9/9/9 CLEAR | LinkedIn #2 9/9/9/9/9 CLEAR.

All dimensions cleared the 7+ bar after Reese's review.

## Voice Score (Cass)
Website: **133/150** — All 15 dimensions scored 8 or above (Honest uncertainty 8, Emotional reality 8, all others 9).
Platforms: Medium **134/150** CLEAR | LinkedIn #1 **133/150** CLEAR | LinkedIn #2 **134/150** CLEAR.

All 15 dimensions scored 8 or above.

## Medium Difference
Medium is **92.3%** different from the Website; Quick Bridge (19% overlap), opening (11% overlap), and closing question (8% overlap) are all their own.

## SEO Check (Sage)
SEO check cleared at **85/100** (`using ai to write performance reviews`; search description 144 chars; slug `using-ai-write-performance-reviews`). Note: `seo-check.js` scores `Internal links` 0/15 until `(LINK:...)` markers resolve to full URLs in Step 13 / publish.

## Links Waiting on Another Piece
`node scripts/link-markers.js resolve` resolved 1 marker (`two or three key behaviors` in `medium-article.md`). **7 unresolved markers remain** (wait for target, swap target, or drop before `/medium-draft` / `/site-draft`):
- `medium-article.md`: `[20 years of glowing performance reviews]` -> `LINK:hist-2025-12-19-the-performance-management-mistake-that-cost-me-a-team-membe` (NOT PUBLISHED YET on Medium; Website Published Live 2025-12-19)
- `medium-article.md`: `[specific behavioral feedback]` -> `LINK:2026-07-22-your-feedback-is-vague` (Published Live 2026-12-15, Medium URL not yet in `internal-links.md`)
- `medium-article.md`: `[Related: The Performance Management Mistake That Cost Me a Team Member]` -> `LINK:hist-2025-12-19-the-performance-management-mistake-that-cost-me-a-team-membe` (NOT PUBLISHED YET on Medium)
- `site-article.md`: `[20 years of glowing performance reviews]` -> `LINK:hist-2025-12-19-the-performance-management-mistake-that-cost-me-a-team-membe` (Website Published Live 2025-12-19, website slug not found in `internal-links.md`)
- `site-article.md`: `[specific behavioral feedback]` -> `LINK:2026-07-22-your-feedback-is-vague` (Website Published Live 2026-11-01, website slug not found in `internal-links.md`)
- `site-article.md`: `[narrowing feedback down to two or three key behaviors]` -> `LINK:hist-2026-01-27-stop-giving-more-feedback-start-giving-better-feedback` (NOT PUBLISHED YET on Website; Medium Published Live 2026-01-27)
- `site-article.md`: `[Related: The Performance Management Mistake That Cost Me a Team Member]` -> `LINK:hist-2025-12-19-the-performance-management-mistake-that-cost-me-a-team-membe` (Website Published Live 2025-12-19, website slug not found in `internal-links.md`)

## Judgment Calls Made
- Replaced `"custom AI skill"` with `"saved set of review instructions in my AI tool"` so non-developer managers understand the workflow immediately (per Dale's cold read).
- Reconciled the `"score only exists for HR's spreadsheet"` framing with the reality that scores still drive merit pay and calibration, keeping both truths intact without contradiction.
- Kept all internal links as named `(LINK:<content-folder>)` markers where `internal-links.md` lacks the target platform URL/slug.

---

## Before Approving — Review These Specifically
1. **Your 4-step workflow & AI prompt description:** Confirm `"saved set of review instructions in my AI tool"` and the sample follow-up question (`"Where is the specific example behind that praise..."`) accurately represent how your custom AI skill works.
2. **Score vs. feedback framing:** Confirm the updated phrasing (`"the real value of the review is the conversation we have about their work, not the number HR puts into a spreadsheet"`) matches what you tell your team without contradicting your compensation-budget tradeoffs.
3. **Unresolved internal link markers:** Decide whether to swap/drop the 7 unresolved `(LINK:...)` markers or populate their Website slugs / Medium URLs in `memory/internal-links.md`.
4. **Hero image concept:** Pick Concept 1 (The Evidence), Concept 2 (The Room), or Concept 3 (The Reframe) from `image-prompt.md` when replying.
