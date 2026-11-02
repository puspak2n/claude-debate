# Schema: `scoping.json`

The participant list produced by `debate-scoper`. Drives Round 1 dispatch.

## File shape

```json
[
  {
    "role_slug": "bank-mrm-head",
    "role_name": "Head of Model Risk Management at a $10-50B regional bank",
    "rationale": "The primary buyer and budget holder for banking AI governance evidence packs; must say whether the proposed product would clear their 2027 regulatory cycle.",
    "must_cite_tags": ["banking_mrm", "sr_11_7", "regulatory_deadlines"]
  },
  {
    "role_slug": "f2-ai-pm",
    "role_name": "PM at F2 AI (named incumbent)",
    "rationale": "Named direct competitor in the topic; their banking entry timing defines our bundling clock.",
    "must_cite_tags": ["f2_ai", "banking_entry_timeline"]
  }
]
```

## Fields

| Field | Required | Rules |
|---|---|---|
| `role_slug` | yes | lowercase, hyphen-separated, unique within the file, max 40 chars |
| `role_name` | yes | specific; names a title/size tier/geography if relevant; max 100 chars |
| `rationale` | yes | ONE sentence; must be topic-specific; swapping this role for another should materially change the debate |
| `must_cite_tags` | yes | 1-3 tags used by the researcher to prioritize evidence collection |

## Rules

1. 4 ≤ `len(array)` ≤ `max_n` (passed in by orchestrator; default 10)
2. For startup / product / investment topics, the cast must include unless the topic explicitly excludes:
   - A customer / buyer role
   - A competitor / incumbent role
   - A technical-feasibility role
   - A unit-economics role
   - A distribution / go-to-market role
   - A skeptical critic (adversarial by role, not by persona)
3. `role_slug` values must be unique.
4. No `rationale` begins with "someone who" or ends with "..."; be concrete.

## Validation (orchestrator applies on read)

- Shape conforms (array of objects with required fields)
- 4 ≤ N ≤ max_n
- All role_slugs unique
- No empty rationale strings
- On failure: dispatch scoper ONCE more with the specific error cited; if still failing, abort with error pointing at `scoping.json`
