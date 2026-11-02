# Schema: `claims.json`

Ranked list of load-bearing claims across all openings, produced by `debate-claim-extractor`. Drives Round 2 (challenges).

## File shape

```json
[
  {
    "id": "C1",
    "text": "F2 AI will enter banking by 2027Q2",
    "owner_role": "compliance-officer",
    "owner_position_file": "positions/compliance-officer.md",
    "support_type": "inferred",
    "support_references": ["E3"],
    "weakness": "The inference derives from the generic category-expansion pattern (adjacent-vertical SaaS expansions within 18 months of Series A). F2's actual roadmap page is not in evidence. A targeted WebFetch of f2.ai/roadmap could verify (banking listed with date) or weaken (banking absent) this claim.",
    "challenge_priority": 1,
    "if_refuted_impact": "Collapses the 9-month bundling-clock narrative that drives the owner's High-confidence recommendation; synthesizer would lower confidence and extend the design-partner close timeline."
  },
  {
    "id": "C2",
    "text": "Regional banks have mandated MRM budget",
    "owner_role": "compliance-officer",
    "owner_position_file": "positions/compliance-officer.md",
    "support_type": "assumed",
    "support_references": [],
    "weakness": "Not sourced to any specific bank's 2027 budget disclosure or industry survey. If regional banks under $20B assets treat MRM as discretionary spend (not mandated), the proposed $75K POC falls outside the pre-approved purchase threshold and procurement cycle extends to 12+ months.",
    "challenge_priority": 2,
    "if_refuted_impact": "The 90-120 day first-paid-dollar path collapses; the synthesizer must either rescope to a smaller segment or recommend More-Evidence."
  }
]
```

## Fields

| Field | Required | Rules |
|---|---|---|
| `id` | yes | `C1`, `C2`, ..., sequential, unique |
| `text` | yes | the claim verbatim from the owner's position, max 200 chars |
| `owner_role` | yes | matches a `role_slug` from scoping.json |
| `owner_position_file` | yes | path relative to debate_dir, must exist on disk |
| `support_type` | yes | one of `verified | inferred | assumed` — matches owner's label |
| `support_references` | yes | array of E#s or empty for `assumed` |
| `weakness` | yes | specific attack vector for the challenger (3-5 sentences) |
| `challenge_priority` | yes | integer 1..N; lower number = higher priority |
| `if_refuted_impact` | yes | ONE sentence; what the owner's recommendation looks like if refuted |

## Ranking rules

Challenge priority is a scoring function: `priority = weight × support_strength × resolvability`

- **Weight**: how load-bearing is the claim for its owner's recommendation (1-3; 3 if the recommendation collapses without it)
- **Support strength**: `verified = 1`, `inferred = 2`, `assumed = 3` (higher = weaker = more interesting to challenge)
- **Resolvability**: 1-3; 3 if a single targeted WebFetch could settle it, 1 if it's about internal company state

Top 3-6 scored claims become the Round 2 challenges.

## Rules

1. 3 ≤ N ≤ 6 claims. Fewer than 3 means the debate had no real disagreement (rare); more than 6 bloats Round 2.
2. Prefer diversity across roles. If 4+ claims come from one participant, re-rank to spread the load.
3. Don't duplicate claims. If two participants assert the same fact, pick the strongest form and attribute to one owner.
4. The `weakness` field is the actual challenger brief — be specific and name a check if possible.

## Validation (orchestrator applies on read)

- Array of 3-6 objects
- All IDs unique
- All owner_role values exist in scoping.json
- All owner_position_file paths exist
- All E# references in support_references actually exist in evidence.md
