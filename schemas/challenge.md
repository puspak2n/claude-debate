# Schema: `challenges/<claim_id>.md`

A targeted attack on one claim, written by `debate-challenger`.

## File shape

```markdown
# Challenge: C1 — F2 AI will enter banking by 2027Q2

## Target
**Claim:** F2 AI will enter banking by 2027Q2
**Owner:** compliance-officer
**Original support:** inferred — E3

## Attack vector
F2's public roadmap page is not in evidence. The inference rests on a generic category-expansion pattern. I'll fetch f2.ai/roadmap and search for "banking" or "financial services" to settle it directly.

## What I checked
- Re-read E2 (F2 Audit Mode launch, Business Wire, 2026-02-04). The press release names "private markets investors" but does not reference banking.
- WebFetch https://f2.ai/roadmap (fetched 2026-11-02). The roadmap page lists "insurance" as 2027Q1 and "financial services (general)" as 2027Q3-Q4. "Banking" is NOT a separately listed track.
- WebSearch "F2 AI banking roadmap 2027" — no results naming a specific banking launch date.

## Verdict
**refuted**

## Rationale
F2's own roadmap page lists financial-services expansion as 2027Q3-Q4, not Q2, AND does not break out banking as a separate track. The owner's "2027Q2 bundling clock" claim overstates F2's publicly disclosed timeline by at least two quarters.

## Impact
Collapses the 9-month bundling-clock narrative; synthesizer should extend the window to ~12-15 months and lower confidence on the "lock design partners before F2 arrives" argument.

## New evidence introduced

### E_C1_RT1 [verified, 2026-11-02]
**Claim:** F2 AI's public roadmap lists "financial services (general)" as 2027Q3-Q4; no "banking" track is separately listed.
**Source:** https://f2.ai/roadmap (fetched 2026-11-02)
**Relevance:** f2_ai, banking_entry_timeline, bundling_clock
```

## Required sections

1. **Target** — restates the claim verbatim from `claims.json`
2. **Attack vector** — restates / sharpens the `weakness` field from the claim object
3. **What I checked** — enumerates: evidence IDs re-read, URLs fetched (with fetched date), searches run. Max 3 URL fetches.
4. **Verdict** — exactly one of: `sustained | refuted | unknown`
5. **Rationale** — 2-4 sentences; must cite the specific evidence that led to the verdict
6. **Impact** — if `refuted`, restate `if_refuted_impact` from claims.json; if `sustained`, "no change"; if `unknown`, "becomes an experiment"
7. **New evidence introduced** — any new URL you fetched, in the same format as `evidence.md` items

## Verdict rules

| Verdict | Means | Required |
|---|---|---|
| `sustained` | Evidence supports the claim as written | Cite specific E#; if new fetch, add to New evidence |
| `refuted` | Evidence directly contradicts the claim | Cite specific contrary E#; add new fetch to New evidence |
| `unknown` | Insufficient evidence; needs more than 3 fetches to resolve, or requires non-public info | State specifically what evidence would settle it |

## Hard rules

1. Max 3 URL fetches per challenge. Opportunity cost is real; the orchestrator will not reward exhaustive research in one challenge at the expense of other challenges.
2. `unknown` is a legitimate verdict. Do not force `sustained` or `refuted` when evidence is thin.
3. Never invent a URL. If WebSearch returns nothing useful, verdict is `unknown` and the "what would settle it" field names what evidence is missing.
4. Do not challenge related claims. Stay on this one. Note related weaknesses in rationale but don't attack them.
5. The orchestrator will append any `New evidence introduced` items to `evidence.md` after Round 2 completes.
