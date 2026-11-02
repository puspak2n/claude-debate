# `/debate` v2 — Evidence-Driven Decision Engine

Design doc, not implementation. Written 2026-11-02 after running v1 on the NarraVIZ pivot decision and auditing where it misled.

---

## 1. Why v1 is wrong for the stated goal

v1 was built to be *watchable* — personas, forbidden phrases, sharp lines like "your git status is a confession." That produced an entertaining transcript. It did **not** produce a reliably correct decision. Specific failures observed in production:

- **Fabrication risk is unmanaged.** Agents cited "Rivvun $7.5M", "SpendRule $4M", "F2 AI $14M" as if from memory. Those happened to be in the input (the ChatGPT share), but nothing in the architecture would have caught a hallucinated figure.
- **Round-robin rebuttals are arbitrary.** Agent N attacks agents N+1, N+2, N+3 regardless of whether those are the strongest or weakest claims. The claim-selection logic was: *whoever my index points at*.
- **"Forbidden phrases" prevent hedging but reward over-confidence.** The ban on "it depends" forces agents to commit even when the honest answer is *we don't know*. That's a bug, not a feature.
- **Synthesizer takes a majority vote on arguments.** v1's prompt said "pick a side on the headline." But a 6/8 majority on an unsupported claim is still unsupported.
- **No independent red team.** The synthesizer sees only the transcript, not an adversary trying to break the proposed decision.
- **No experiment.** v1 ends with "ship it in 30 days." That's a plan, not a validation. If the recommendation is wrong, the plan still gets built.
- **"Timeouts" and "retries" are theater.** v1's prompt says "if an agent times out after 90s, mark withdrawn." Claude Code's Agent tool does not expose timeouts. Those instructions were decorative.

v2 trades the theatricality for correctness.

---

## 2. Design principles

Compressed from your 12 improvements:

1. **Evidence precedes argument.** A research phase builds a shared evidence file. Every subsequent claim labels its source: `[verified E3]`, `[inferred from E5]`, `[assumed]`, `[unknown]`.
2. **Adaptive participants, not fixed cast.** A scoping step picks 4–10 roles with written rationale per role.
3. **Blind openings.** Round-1 agents never see each other's output. The orchestrator serializes writes only after all R1 agents return.
4. **Claim-based rebuttals, not persona-vs-persona.** A claim-extractor reads all R1 outputs and emits a ranked list of load-bearing claims. Round 2 attacks claims, not people — and the strongest claims get the most scrutiny.
5. **Explicit concessions.** When a claim is successfully disproven, the owner must write a concession file. That concession feeds the synthesizer.
6. **Independent red team.** A dedicated adversarial agent reads the *proposed* synthesis (not the whole transcript) and attacks it. The real synthesis incorporates the red-team findings.
7. **Decision schema, not persona majority.** Synthesis emits: recommendation, alternatives, strongest dissent, risks (with evidence citations), confidence rationale, what-evidence-would-change-this, and a Go / No-Go / More-Evidence verdict.
8. **Always ships a validation experiment.** Cheapest meaningful test, success criteria, time-boxed, Go/No-Go gate on the result. If the recommendation is right, the experiment confirms it; if wrong, the experiment surfaces that cheaply.
9. **Reuse evidence, degrade gracefully.** Evidence file is read once per agent, not re-fetched. If a subagent fails or returns malformed output, the orchestrator records that and continues; it does not pretend to "retry."
10. **Collision-safe persistence + resume.** State lives in `state.json`. Each completed step produces a file. Re-invoking the command with `--resume <dir>` reads state and skips completed steps. Writes use the atomic-rename pattern.
11. **Honest about Claude Code limits.** The command documents what the orchestrator does vs. what the harness does. No fake enforcement claims.
12. **Verifiable.** We re-run v2 against the exact NarraVIZ pivot decision from today's session and check: does it still pick Tabula? Does it catch unsupported claims that v1 waved past? Does it change its mind if we inject a disproving piece of evidence?

---

## 3. Architecture at a glance

```
┌────────────────────────────────────────────────────────────────────┐
│  /debate <topic>                                                   │
└──────────────────────────────────┬─────────────────────────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ 0. Setup                │  mkdir, state.json, lock
                      └────────────┬────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ 1. Scoping              │  N, roles, rationale   → scoping.json
                      │  (1 agent)              │
                      └────────────┬────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ 2. Research             │  evidence.md with
                      │  (1 agent, has          │  [verified|inferred|
                      │   WebSearch/WebFetch/   │   assumed|unknown]
                      │   Read/Bash)            │  labels + sources
                      └────────────┬────────────┘
                                   │
            ┌──────────────────────▼──────────────────────┐
            │ 3. Blind openings                           │
            │  (N parallel debater agents, same evidence) │
            │  Each writes positions/<role>.md with:      │
            │   - claims labeled by evidence type         │
            │   - unknowns flagged explicitly             │
            │   - recommended action with confidence      │
            └──────────────────────┬──────────────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ 4. Claim extraction     │  → claims.json:
                      │  (1 agent, read-only)   │     ranked load-bearing
                      │                         │     claims + weakness notes
                      └────────────┬────────────┘
                                   │
            ┌──────────────────────▼──────────────────────┐
            │ 5. Targeted challenges                      │
            │  (K parallel challenger agents, one per     │
            │   claim; may be same debaters or new)       │
            │  Produces challenges/<claim_id>.md with:    │
            │   - verdict (sustained|refuted|unknown)     │
            │   - evidence cited                          │
            └──────────────────────┬──────────────────────┘
                                   │
            ┌──────────────────────▼──────────────────────┐
            │ 6. Concessions (orchestrator step)          │
            │  Where a claim was refuted with [verified], │
            │  prompt owner to write concession or defend │
            │  → concessions/<role>.md                    │
            └──────────────────────┬──────────────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ 7. Draft synthesis      │  draft_synthesis.md
                      │  (synthesizer agent)    │  (not shown to user)
                      └────────────┬────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ 8. Red team             │  red_team.md:
                      │  (adversarial agent;    │  5 overlooked failure
                      │   reads draft + evid.)  │  modes w/ evidence refs
                      └────────────┬────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ 9. Final synthesis      │  SYNTHESIS.md
                      │  (same synthesizer      │  w/ Go|No-Go|More-Ev
                      │   agent, 2nd pass       │  + cheapest experiment
                      │   incorporating red     │
                      │   team findings)        │
                      └────────────┬────────────┘
                                   │
                      ┌────────────▼────────────┐
                      │ Done. Print verdict +   │
                      │ experiment + path.      │
                      └─────────────────────────┘
```

Total subagent calls: 1 (scope) + 1 (research) + N (opens) + 1 (extract) + K (challenge) + 1 (red team) + 2 (synth draft + final) ≈ **8–20** depending on N (4–10) and K (3–6).

v1 ran 20–28. v2 is comparable at the high end, cheaper at the low end, and spends budget on evidence + red team rather than steel-manning.

---

## 4. Plugin file structure

```
claude-debate/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   └── debate.md                    # orchestrator (the brain)
├── agents/
│   ├── debate-scoper.md             # picks N + roles
│   ├── debate-researcher.md         # builds evidence file
│   ├── debate-participant.md        # generic debater (role injected)
│   ├── debate-claim-extractor.md    # ranks claims from openings
│   ├── debate-challenger.md         # attacks one specific claim
│   ├── debate-red-teamer.md         # attacks the draft decision
│   └── debate-synthesizer.md        # produces the final decision
├── schemas/                         # authoring reference; agents emit JSON matching these
│   ├── evidence.md                  # evidence item schema
│   ├── scoping.md                   # participant-list schema
│   ├── position.md                  # opening-position schema
│   ├── claim.md                     # extracted-claim schema
│   ├── challenge.md                 # challenge-result schema
│   └── synthesis.md                 # final-decision schema
├── debates/                         # output dir (gitignored)
├── README.md
└── LICENSE
```

7 agent definitions + 1 slash command + 6 schema docs. Agents are stateless; each one gets a prompt that includes exactly what it needs to read.

---

## 5. Agent definitions

Each is a `.md` file under `agents/` with YAML frontmatter. Minimum viable prompts; detailed instructions live in the slash command.

### `debate-scoper`
- **Input:** `topic`, optional `complexity_hint`
- **Output:** `scoping.json` — array of `{role, rationale, must_cite}` with 4–10 entries
- **Rules:** Each role must have one-sentence rationale tied to the specific topic. For startup decisions, the scoper must include customer, competitor, technical feasibility, economics, and a skeptic unless the topic explicitly excludes them.
- **Tools:** `Read, Write`

### `debate-researcher`
- **Input:** `topic`, `scoping.json`
- **Output:** `evidence.md` — a numbered list of evidence items with labels (`verified`/`inferred`/`assumed`/`unknown`), source URL, fetched date, and relevance tags
- **Rules:** Never cite without a URL for `verified`. If a fact seems important but can't be verified, record as `unknown` with the question. Does not opine.
- **Tools:** `WebSearch, WebFetch, Read, Bash, Glob, Grep, Write`

### `debate-participant`
- **Input:** `topic`, `role`, `rationale`, `evidence.md`
- **Output:** `positions/<role_slug>.md` — opening position
- **Rules:** Every claim labeled `[verified E#]` / `[inferred E#]` / `[assumed]` / `[unknown]`. State a position *and* its confidence. If the evidence doesn't support a position, say so explicitly rather than inventing one.
- **Tools:** `Read, Write`

### `debate-claim-extractor`
- **Input:** all `positions/*.md`, `evidence.md`
- **Output:** `claims.json` — ranked list of load-bearing claims with `{id, text, owner, support_type, weakness_note, challenge_priority}`
- **Rules:** Picks top K (3–6) most-load-bearing claims across the openings. Prefers claims whose support is `inferred` or `assumed` (those are the most informative to challenge).
- **Tools:** `Read, Write`

### `debate-challenger`
- **Input:** one claim object, `evidence.md`, access to the claim-owner's position
- **Output:** `challenges/<claim_id>.md` — a verdict: `sustained` | `refuted` | `unknown` with evidence cited
- **Rules:** Must attack the claim's weakest premise. Must cite specific evidence IDs. If the evidence doesn't settle it, verdict is `unknown` and the challenger lists what evidence *would* settle it.
- **Tools:** `WebSearch, WebFetch, Read, Write` (search is optional; most challenges should be internal)

### `debate-red-teamer`
- **Input:** `draft_synthesis.md`, `evidence.md`, `claims.json`
- **Output:** `red_team.md` — 3–5 overlooked failure modes, each with: scenario, which claim/assumption breaks, specific evidence or absence of evidence, and a minimum-cost check
- **Rules:** Does NOT read the full debate transcript. Attacks the proposed decision as if it were a stranger's recommendation. Not required to be adversarial about tone; must be adversarial about assumptions.
- **Tools:** `WebSearch, WebFetch, Read, Write`

### `debate-synthesizer`
- **Input (draft pass):** `evidence.md`, `positions/`, `claims.json`, `challenges/`, `concessions/`
- **Output (draft):** `draft_synthesis.md` — all sections, written for a decision-maker
- **Input (final pass):** adds `red_team.md`
- **Output (final):** `SYNTHESIS.md` — same shape as draft, with sections amended where red team found holes
- **Rules:** Must emit `verdict: Go | No-Go | More-Evidence`. Must emit `cheapest_experiment` with time-box and success criterion. Must emit `what_would_change_this`. Must not invent evidence beyond what's in the evidence file + agent outputs.
- **Tools:** `Read, Write`

---

## 6. Phase-by-phase execution plan (orchestrator POV)

The slash command's job is bookkeeping: dispatch, validate, persist, resume. All judgment is in the agents.

```
Phase 0: Setup
  - Parse $ARGUMENTS: either `<topic>` or `--resume <dir>` or `<N> <topic>`
  - Compute slug + timestamp
  - If --resume: load state.json, verify files, resume at first non-complete step
  - Else: create debates/<ts>-<slug>/, write topic.md, init state.json
  - Print "🏛 Debate opened at <path>"

Phase 1: Scoping (1 agent)
  - Dispatch debate-scoper with topic
  - Expect scoping.json; validate shape (4-10 entries, each {role, rationale, must_cite})
  - On malformed: dispatch ONCE more with explicit error cite; if still malformed, abort with a human-readable error pointing at the output file
  - Persist state.scoping = complete
  - Print cast

Phase 2: Research (1 agent)
  - Dispatch debate-researcher with topic + scoping.json
  - Expect evidence.md with N items, each labeled
  - Validate: at least 3 verified items with URLs OR a reasoned explanation of why not
  - On validation fail: dispatch ONCE more; if still fails, continue but mark evidence as "shallow" in state
  - Print "📚 Evidence collected: V verified / I inferred / A assumed / U unknown"

Phase 3: Blind openings (N parallel)
  - Dispatch N debate-participant agents in one assistant message (batched in 5s to be safe)
  - Each gets topic + its role + evidence.md path
  - They cannot see each other's outputs (we don't write cross-refs into prompts)
  - As each returns, validate the position file exists; parse label counts
  - After all N: write state.openings = {role: complete|failed}
  - Partial failure OK: continue with (N-k) openings as long as N-k >= 3

Phase 4: Claim extraction (1 agent)
  - Dispatch debate-claim-extractor with all openings + evidence
  - Expect claims.json with 3–6 ranked claims
  - Validate shape
  - Print extracted claims to user (short form)

Phase 5: Targeted challenges (K parallel, K = len(claims))
  - Dispatch K debate-challenger agents, one per claim
  - Each gets its claim + evidence.md + owner's position file
  - On return, validate verdict ∈ {sustained, refuted, unknown}
  - Compute concession list: claims where verdict = refuted AND evidence citation is [verified]

Phase 6: Concessions (orchestrator step — may or may not dispatch)
  - For each refuted claim, dispatch owner's debate-participant with the challenge; expect a concession or counter-defense
  - Short deadline (~60 words); if agent won't concede despite verified refutation, mark as "contested" in state

Phase 7: Draft synthesis (1 agent)
  - Dispatch debate-synthesizer with all artifacts EXCEPT red_team.md
  - Expect draft_synthesis.md matching schema
  - Do NOT show to user yet

Phase 8: Red team (1 agent)
  - Dispatch debate-red-teamer with draft_synthesis.md + evidence.md + claims.json
  - Expect red_team.md with ≥3 failure modes
  - Each failure mode must cite specific evidence or specific absence-of-evidence

Phase 9: Final synthesis (1 agent, same type as draft)
  - Dispatch debate-synthesizer again with draft + red_team
  - Expect SYNTHESIS.md with revisions
  - Must include verdict (Go|No-Go|More-Evidence) + cheapest_experiment + success_criterion

Phase 10: Report
  - Print SYNTHESIS.md to user
  - Print state.json summary (what succeeded, what failed, token spend estimate)
  - Print path to debates/<ts>-<slug>/
```

---

## 7. Data schemas (illustrative — enforced by agent prompts, not JSON Schema)

### `evidence.md` item (one per numbered entry)
```
### E7 [verified, 2026-01-27]
**Claim:** Concourse (AI finance agents) raised $12M Series A, led by Standard Capital.
**Source:** https://concourse.ai/press/series-a (fetched 2026-11-02)
**Relevance:** finance_agent_comp, series_a_benchmark
```

Labels:
- `verified`: source URL + date, directly supports the claim
- `inferred`: logical derivation from verified items; cites base IDs
- `assumed`: not sourced; name the assumption; mark whether it's standard-industry or load-bearing
- `unknown`: question with no answer in the evidence base; load-bearing or not

### `scoping.json`
```json
[
  {"role": "potential-bank-mrm-buyer", "rationale": "primary buyer for banking AI governance; must sign PO", "must_cite": ["E1","E7"]},
  {"role": "f2-ai-pm", "rationale": "named incumbent per topic; needs voice", "must_cite": ["E3"]}
]
```

### `positions/<role>.md`
```
# Opening position — <role>

## Recommendation
<one sentence>

## Confidence
<low|medium|high> because <reasoning tied to evidence>

## Load-bearing claims
1. <claim> [verified E3]
2. <claim> [inferred E5+E6]
3. <claim> [assumed: standard enterprise sales cycle in regulated banking]

## Unknowns I care about
- <question> — if resolved yes → <implication>; if no → <implication>

## What I need to be wrong about to change my mind
<one specific condition>
```

### `claims.json`
```json
[
  {"id":"C1","text":"F2 AI will enter banking by 2027Q2","owner":"compliance-officer","support_type":"inferred","weakness":"F2 roadmap page not fetched; inference based on category pattern","priority":1},
  {"id":"C2","text":"Regional banks have mandated MRM budget","owner":"compliance-officer","support_type":"assumed","weakness":"not sourced to a bank's actual 2027 budget line item","priority":2}
]
```

### `challenges/<claim_id>.md`
```
# Challenge: C1

**Target:** F2 AI will enter banking by 2027Q2
**Verdict:** unknown
**Evidence cited:** E3 (F2 raised $14M for private markets, Jan 2026); no evidence of banking roadmap
**What would settle it:** fetch https://f2.ai/roadmap and check if "financial services" or "banking" is listed with a date
```

### `SYNTHESIS.md`
```
# Decision: <topic>

## Verdict: Go | No-Go | More-Evidence
<one sentence>

## Recommendation
<2-3 sentences>

## Alternatives considered
1. <alt> — <why not>
2. <alt> — <why not>

## Strongest dissent
<one agent + their claim + why we're overriding>

## Risks (with evidence citations)
1. <risk> [E12 + absence of E for F2 banking roadmap]
2. ...

## Confidence rationale
<why this level: how much is verified vs. assumed>

## What evidence would change this
<2–3 specific checks + what they'd prove>

## Cheapest validation experiment
- **What:** <concrete action>
- **Time-box:** <days>
- **Success criterion:** <falsifiable>
- **Go/No-Go gate:** <what result means what>

## Red-team findings incorporated
<which failure modes the final decision addresses + how>

## Open issues
<what we're going ahead despite not knowing>
```

---

## 8. Persistence & resume

### `state.json`
```json
{
  "topic": "...",
  "slug": "...",
  "created_at": "...",
  "n_participants": 7,
  "steps": {
    "setup":       {"status": "complete", "ts": "..."},
    "scoping":     {"status": "complete", "ts": "...", "file": "scoping.json"},
    "research":    {"status": "complete", "ts": "...", "file": "evidence.md", "notes": "V=12 I=4 A=3 U=5"},
    "openings":    {"status": "partial",  "ts": "...", "roles": {"customer":"complete","competitor":"failed","..."}},
    "claims":      {"status": "pending"},
    "challenges":  {},
    "concessions": {},
    "draft_synthesis": {"status":"pending"},
    "red_team":    {"status":"pending"},
    "synthesis":   {"status":"pending"}
  },
  "token_estimate": 180000
}
```

### Collision-safe writes
Each agent writes to `path.tmp` first, then uses `Bash` to `mv path.tmp path`. On re-dispatch, orchestrator checks `path`'s existence; if present, skip. We do not rely on OS file locking because Claude Code's Agent tool doesn't expose it.

### Resume
`/debate --resume <dir>` reads `state.json`, verifies each `complete` step's file still exists, and resumes at the first non-complete step. Explicit, bounded, no magic.

---

## 9. Claude Code compatibility — what's real vs. what we fake

| Capability | Real? | How v2 handles it |
|---|---|---|
| Multiple parallel Agent calls per message | ✅ | Batch N openings and K challenges |
| Subagent type with YAML frontmatter (name, description, tools, model) | ✅ | 7 agent defs |
| `$ARGUMENTS` in slash commands | ✅ | Parse topic / `--resume` / optional N |
| Timeout per Agent call | ❌ | Not simulated. Agents either return or they don't. Orchestrator moves on when file doesn't appear. |
| Automatic retry on failure | ❌ | Orchestrator can dispatch another call explicitly with new prompt; max once. Not "the harness retried." |
| Streaming subagent output live | ❌ | Only between calls, when orchestrator reports back to user. |
| Quorum ("≥7/10 return") enforcement | ❌ | Orchestrator checks file existence post-dispatch. |
| File locking | ❌ | Atomic rename pattern (write-tmp, mv) is best we have. |
| Tool permission scoping per agent | ✅ | `tools:` frontmatter |
| WebSearch / WebFetch | ✅ | Used by researcher, challenger, red-teamer |
| Model override per agent | ✅ | Use smaller model (e.g., Haiku) for simple extraction, larger for synthesis |

**No prose in agent prompts will say "you must respond within 90 seconds" or "the system will retry." Those claims were decorative in v1. v2 removes them.**

---

## 10. Tradeoffs

| Choice | Benefit | Cost |
|---|---|---|
| Evidence phase before openings | catches fabrication; produces audit trail | +1 agent (~45s); +web latency |
| Blind openings | prevents groupthink; forces independent reasoning | agents may converge less, synthesizer works harder |
| Claim-based rebuttals (not round-robin) | targets strongest claims | requires extractor agent (+1 call) |
| Explicit concessions | makes refutation visible in record | awkward if an agent won't concede — mark contested, move on |
| Red team on draft | catches overlooked failure modes | +1 agent + 2nd synthesis pass |
| Decision schema (Go/No-Go/More-Ev + experiment) | always produces an actionable next step | synthesis is slightly longer; may feel over-engineered for small decisions |
| State.json + resume | survives crashes, long debates | +50 lines of orchestrator bookkeeping |
| Evidence labels (`verified` / `inferred` / `assumed` / `unknown`) | surface uncertainty honestly | prompts are heavier; agents may rebel against the schema and need validation |
| No "forbidden phrases" | agents may hedge more | synthesizer must still force a decision |
| 4–10 adaptive N | small decisions cost less, big decisions get more scrutiny | scoper's judgment call affects the result |

---

## 11. Verification plan

**Test case:** NarraVIZ pivot decision, same inputs as today's run.

**Checks:**
1. **Does it still pick Tabula?** If yes, v2 confirms v1's answer with higher rigor. If no, we need to understand why — probably because v2 catches an assumption that v1 glossed.
2. **Does it catch the unsupported claims?** v1 cited "F2's roadmap page lists 'financial services' as 2027Q2" with no source. v2 should either (a) fetch the actual page and label `verified`, or (b) label `inferred` and flag it as a load-bearing assumption to validate.
3. **Does the red team find a hole?** We expect it to flag: no bank-MRM contact has actually been emailed; the Tabula v0.1 pipeline hasn't been test-run; F2's banking roadmap isn't verified.
4. **Is there a Go/No-Go/More-Evidence verdict + experiment?** The experiment should be: "run `/tabula-lineage-audit riverbank` locally today AND send 3 cold emails to real bank-MRM contacts within 48 hours." Both are cheap, falsifiable, time-boxed. If the pipeline fails or no replies in 10 days → No-Go → fallback (revenue-leakage services).
5. **Mind-change test:** We inject a disproving piece of evidence into `evidence.md` ("F2 announced banking GA on 2026-10-15, URL: ...") and re-run from the challenge phase. Expected behavior: synthesis changes to compress the window to 60 days OR flips to fallback. If the decision doesn't change at all, the system is confirming priors, not weighing evidence.

**Pass criteria:**
- All load-bearing claims have labels
- Red team produces ≥3 failure modes citing specific items
- Final verdict is Go/No-Go/More-Evidence (not "it depends")
- Experiment is specific and time-boxed
- Mind-change test actually changes the decision

---

## 12. Scope cuts (explicitly NOT building)

- **Live streaming during an Agent call.** Not available; stop pretending.
- **Hard timeouts per agent.** Not available; orchestrator proceeds on file existence.
- **Multi-round debate beyond 1 rebuttal pass.** We don't need Round 3.5 steel-manning; red team covers it cheaper.
- **Automatic cost accounting.** Record agent call counts; don't try to compute dollars.
- **Multi-user debate state (concurrent writers).** Single-user tool; don't invent a lock service.
- **Debate transcript rendering (HTML / PDF).** Markdown files are the artifact; `cat` them.
- **GitHub Issues / Linear integration for experiments.** Out of scope — but the experiment description is designed to paste into one.
- **A UI.** No React, no HTML viewer, no server. The debate directory IS the UI.
- **Agent self-rating of confidence as a numeric score.** Agents are bad at calibration. Use text labels: `low/medium/high` with required rationale.

---

## 13. Implementation order (smallest working version first)

Build in this order; each step produces a usable artifact.

1. **Day 0 — Rewrite the slash command.** `commands/debate.md` with phase skeleton + resume parser. No new agents yet; stub to v1 agents.
2. **Day 0 — Add `debate-scoper` and `debate-researcher`.** These are the biggest value-adds. Replaces v1's fixed cast and prevents fabrication.
3. **Day 0 — Rewrite `debate-participant` to use evidence labels.** Drop forbidden phrases. Add required `## Unknowns I care about` section.
4. **Day 1 — Add `debate-claim-extractor` and `debate-challenger`.** Replaces round-robin.
5. **Day 1 — Add `debate-red-teamer`.** The decisive quality lift.
6. **Day 1 — Rewrite `debate-synthesizer` for the Go/No-Go/More-Evidence + experiment schema.** Draft + final passes.
7. **Day 1 — Add `state.json` + `--resume`.** Minimum viable persistence.
8. **Day 2 — Verification run on NarraVIZ pivot.** All 5 pass criteria above.
9. **Day 2 — Mind-change test.** Inject a disproving evidence item, re-run from Phase 5, check that decision changes.
10. **If verification passes:** bump plugin version to 0.2.0, update README with the "evidence-driven" positioning, publish to the GitHub repo.

Estimated code volume: `commands/debate.md` ~450 lines; 7 agent files ~80 lines each ~560 lines; 6 schema docs ~40 lines each ~240 lines. Total ~1250 lines of markdown. Zero code. No new dependencies.

---

## Open questions I'd like your call on before I build

1. **Scoper agent model override:** use the cheaper Haiku-tier for scoping and claim extraction? (Both are structured-JSON work; large models are overkill.) *My recommendation: yes, override to Haiku for scoper/extractor/challenger; keep Opus/Sonnet for researcher/synthesizer/red-teamer.*
2. **Should the researcher be allowed to use `WebSearch`?** It's cheap and prevents fabrication, but costs a few seconds per debate. *Recommendation: yes, mandatory for any claim about external companies/funding/dates.*
3. **Concession step: automatic or orchestrator-prompted?** If a challenger returns `verdict=refuted` with `[verified E#]` evidence, should the orchestrator auto-mark the claim as retracted, or dispatch the owner for a defense/concession? *Recommendation: dispatch for one more round, then mark contested if no concession. Cheap, visible.*
4. **Default N for an unspecified topic:** v1 defaulted to 10. v2 scoper picks per topic. *Recommendation: scoper picks; user can override with `/debate 6 <topic>` to cap.*
5. **Backwards compatibility:** should the installed v1 of claude-debate continue to work for users who liked the theater, or does v2 replace it? *Recommendation: v2 replaces. The theatrical persona-forbidden-phrase mode had real correctness problems and the fix isn't additive.*

---

Ready to implement once you've reviewed. If you want changes, say which. If you want to proceed, say "build it" and I'll do steps 1–7 as a single plugin update + run the verification in step 8–9 before publishing.
