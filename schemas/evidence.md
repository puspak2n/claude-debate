# Schema: `evidence.md`

The shared evidence base built by `debate-researcher` and extended by challengers / red-teamers. Every downstream agent cites items from this file by ID.

## File shape

```markdown
# Evidence base — <topic (short)>

Collected <YYYY-MM-DD> by debate-researcher.

### E1 [verified, 2026-01-27]
**Claim:** Concourse (AI finance agents) raised $12M Series A, led by Standard Capital.
**Source:** https://concourse.ai/press/series-a (fetched 2026-11-02)
**Relevance:** finance_agent_comp, series_a_benchmark

### E2 [verified, 2026-02-04]
**Claim:** F2 AI launched "Audit Mode" with $14M Series A, focused on private-markets investors.
**Source:** https://businesswire.com/news/F2AI-audit-mode-launch (fetched 2026-11-02)
**Relevance:** audit_mode_pattern, named_incumbent

### E3 [inferred]
**Claim:** F2 AI's roadmap likely includes "financial services" expansion by 2027Q2.
**Derivation:** E2 (F2 raised on audit-mode category) + E_industry_pattern (adjacent vertical SaaS expansions typically within 18 months of Series A).
**Confidence qualifier:** load-bearing but weak — a direct fetch of F2's roadmap page would move this to verified or refuted.

### E4 [assumed]
**Claim:** Regional banks ($10-50B assets) have a budget line item specifically for Model Risk Management & Regulatory Compliance.
**Assumption type:** standard-industry
**Load-bearing:** yes (buyer-selection depends on this)
**Note:** confirmed informally by multiple sources in prior conversations but not verified against a specific bank's 2027 budget disclosure.

### E5 [unknown]
**Question:** Has F2 AI publicly announced banking GA before November 2026?
**Why it matters:** If yes, the bundling clock is 6 months not 9 — compresses the whole decision timeline.
**How to resolve:** WebFetch f2.ai/roadmap and f2.ai/blog/latest-posts; search "F2 AI banking" via WebSearch.

...

## Open questions (unknowns worth flagging)

- U1 — Does Tabula's `/tabula-lineage-audit riverbank` pipeline run end-to-end today?
  - Load-bearing if yes (then 30-day v0.2 build on top is realistic)
  - Load-bearing if no (then the "90% built" premise fails and the whole decision collapses)
  - Resolution cost: 10 minutes with `/tabula-lineage-audit riverbank` locally

- U2 — ...
```

## Label rules

| Label | Means | Required fields |
|---|---|---|
| `verified` | Direct URL fetch this session, source shown says what the claim says | **Source** (URL + fetched date), **Claim** |
| `inferred` | Derivation from one or more verified items | **Claim**, **Derivation** (naming base E#s + the derivation step), optional **Confidence qualifier** |
| `assumed` | Not sourced; treated as true | **Claim**, **Assumption type** (`standard-industry` / `load-bearing` / `user-stated`), **Load-bearing** (yes/no) |
| `unknown` | Load-bearing question with no answer in this evidence pass | **Question**, **Why it matters**, **How to resolve** (specific) |

## Rules

1. Every item has an ID: `E1`, `E2`, ..., `E12`. Challengers may add `E_C1_RT1` style IDs. Red-teamers may add `E_RT1`.
2. Dates are the source's publication date (or N/A if the item is `inferred`/`assumed`/`unknown`).
3. Fetched dates are when the researcher pulled the URL this session — always required for `verified` items.
4. Open questions live in a dedicated section at the bottom; they are referenced as `U1`, `U2`, etc.
5. **Never add an item without a label.** Items without labels are rejected on read.
6. **Never fabricate a URL.** If you remember a figure but have no URL, record as `assumed` with `source: memory, not re-verified`.

## Validation rules (the orchestrator applies these on read)

- Minimum 5 `verified` items OR flag the evidence base as `shallow` in state.json and downstream synthesis's `## Debate hygiene summary`
- Every `verified` item has a URL and a fetched date
- Every `inferred` item cites at least one base E#
- `unknown` section exists and has at least 1 entry (if there are literally no unknowns, something is wrong)
