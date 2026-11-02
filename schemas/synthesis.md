# Schema: `SYNTHESIS.md` (and `draft_synthesis.md`)

The final decision document. `draft_synthesis.md` is pass 1 (no red-team findings yet); `SYNTHESIS.md` is pass 2 (incorporates red-team).

## File shape

```markdown
# Decision: <topic (short)>

## Verdict
**Go** | **No-Go** | **More-Evidence**

<ONE sentence stating the verdict in a form that could be posted in a Slack message.>

## Recommendation
<2-4 sentences stating the exact action. If verdict = More-Evidence, state the ONE experiment that gates Go/No-Go.>

## Alternatives considered
1. **<Alternative A>** — <ONE sentence: why not>; <switch conditions>
2. **<Alternative B>** — <why not>; <switch conditions>
(0-3 alternatives; only ones actually surfaced in the debate.)

## Strongest dissent
**Role:** <role_slug>
**Claim:** <quoted from their position>
**Why we're overriding:** <ONE sentence citing specific evidence or challenge verdicts>
**What they would need to show for us to flip:** <ONE sentence>

## Risks (ranked, with evidence citations)
1. **<Risk>** — [E#, or "absence of E for <topic>"] — Mitigation: <ONE sentence, concrete>
2. **<Risk>** — ...
3. **<Risk>** — ...
(3-5 risks. Each MUST cite evidence or a specific absence-of-evidence.)

## Confidence
**low** | **medium** | **high**

**Why this level, not higher:** <ONE sentence citing the assumptions or unknowns that cap it>
**Why this level, not lower:** <ONE sentence citing what we DO know>

## What evidence would change this decision
- **If <condition>:** verdict flips to <Go|No-Go|More-Evidence>
- **If <condition>:** ...
(2-4 specific conditions. Each must point at something concretely checkable, not "if the market changes.")

## Cheapest validation experiment
**What:** <concrete action a solo person can do>
**Time-box:** <N days, where N ≤ 14>
**Cost:** <under $500 if money is involved; otherwise state effort in hours>
**Success criterion (falsifiable):** <specific measurable outcome>
**Go/No-Go/More-Evidence gate:**
- If <criterion met>: Go
- If <criterion missed by <specific margin>>: No-Go, pivot to <alternative>
- If <ambiguous>: More-Evidence, run <specific next experiment>

## Red-team findings incorporated
(Pass 2 only. On pass 1: "Pending red-team review.")

- **RT1:** <failure mode label from red_team.md>
  - **Addressed by:** <adjusted recommendation | added experiment check | accepted risk | rejected because <specific reason>>
- **RT2:** ...
(One line per red-team failure mode. If rejecting, cite specific evidence for the rejection.)

## Debate hygiene summary
- Evidence base: V=<n> I=<n> A=<n> U=<n>; <"solid" | "shallow">
- Participants: <N>; openings submitted: <M>; openings with ≥3 verified claims: <K>
- Claims extracted: <total>; sustained: <s>; refuted: <r>; unknown: <u>
- Concessions: <role_slug: claim_id> OR "none"
- Red team: <N> failure modes, verdict: <defensible|flawed|sound> (pass 2 only)

## Open issues (going ahead despite not knowing)
<Any load-bearing unknowns the experiment doesn't resolve. If none, write "none".>
```

## Hard rules

1. **Pick ONE verdict:** `Go | No-Go | More-Evidence`. `More-Evidence` is a legitimate decision; it means "run the experiment first." It is NOT a hedge.
2. **Cite evidence by ID.** Every risk, every "why not," every "what would change this" must point at an E# OR specific absence-of-evidence. No "it's known that..."
3. **No persona majority votes.** Do not count agreeing participants. Weigh their evidence.
4. **Length: 500-900 words total.** Decision-grade and scannable.
5. **Confidence has to defend both directions.** Why not higher AND why not lower. One-sided confidence is a red flag.
6. **The experiment must be falsifiable AND cheap.** No "run a 3-month pilot." No "customer interest" — use a measurable proxy like "N replies by day X."
7. **Pass 2 incorporates red team.** If the red team found a hole, either change the recommendation OR explicitly reject the critique citing specific evidence. "No change made" is only acceptable with a defense.

## Validation (orchestrator applies on read)

- Required sections present (all of the above)
- Verdict is one of `Go | No-Go | More-Evidence`
- Confidence is one of `low | medium | high`
- Risks section has 3-5 items; each cites `[E#]` or `[absence of E for ...]`
- Experiment has time-box ≤ 14 days
- Experiment has at least Success criterion AND Go/No-Go gate
- Pass 2 only: Red-team findings section lists all RT# items from `red_team.md`

Malformed synthesis is dispatched ONCE more with the specific validation error. If still malformed, write the raw file but flag it in state.json so the user knows.
