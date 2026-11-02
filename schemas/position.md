# Schema: `positions/<role_slug>.md`

An opening position from one participant, grounded in the evidence file. Written by `debate-participant`.

## File shape

```markdown
# Opening position — <role_name>

## Recommendation
<ONE sentence stating what you'd do if the decision were yours. If the evidence doesn't support a confident position, say so and name the specific missing evidence that would resolve it.>

## Confidence
<low | medium | high> — because <ONE sentence citing which evidence items anchor this level>

## Load-bearing claims
1. <claim> [verified E3]
2. <claim> [inferred from E5+E6: derivation = ...]
3. <claim> [assumed: standard-industry]
4. <claim> [assumed: load-bearing]
(3-6 claims; every one has a label in brackets.)

## Unknowns that would change my position
- <specific question> — if answer = X, I'd move to Y; if answer = Z, I'd move to W
- <specific question> — ...

## What I need to be wrong about to change my mind
<ONE specific condition that, if true, flips my recommendation>

## Position-specific risks for the proposed path
1. <risk tied to my role's perspective> — [E12 or absence-of-evidence for ...]
2. ...
```

## Label grammar

Every load-bearing claim MUST end with ONE of:

- `[verified E#]` — directly supported by evidence item E#
- `[verified E#+E#]` — supported by multiple verified items
- `[inferred from E#+E#: derivation = <ONE sentence>]` — logical derivation; show your step
- `[assumed: standard-industry]` — a norm you treat as true (e.g., "SOC2 Type II takes 6 months")
- `[assumed: load-bearing]` — an assumption that if wrong would flip your recommendation; the synthesizer treats these as risks
- `[assumed: user-stated]` — the user asserted this in the topic; cite the topic sentence

**Claims without labels are rejected by the claim-extractor and the owner's position is flagged as `malformed` in state.json.**

## Rules

1. 3-6 load-bearing claims. Too few means the position is unsupported; too many means something isn't actually load-bearing.
2. **Blind opening:** do not read other `positions/*.md` files. Reading other participants' positions in Round 1 contaminates the "independent voices" invariant.
3. **Take a position.** `More-Evidence` isn't an option here; that's the synthesizer's call. State your recommendation; mark confidence honestly.
4. Confidence `high` requires at least 2 `verified` claims.
5. Confidence `low` with 3+ `assumed` claims is correct and expected on thin evidence; synthesizer compensates by weighing other positions more.
6. **Stay in role.** First person. Reason from the role's incentives and expertise. You are NOT Claude; you are the role.

## Validation (orchestrator applies on read)

- Required sections present (Recommendation, Confidence, Load-bearing claims, Unknowns, What I need to be wrong about, Risks)
- 3 ≤ claim count ≤ 6
- Every claim has a label matching the grammar above
- Confidence is one of `low | medium | high`
- Non-malformed positions proceed to Round 2; malformed are flagged and skipped
