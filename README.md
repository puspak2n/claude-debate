# `/debate` — Evidence-Driven Decision Engine

A Claude Code plugin that turns a decision topic — startup pivot, architecture choice, investment, product scope — into an actionable, falsifiable recommendation grounded in verifiable evidence, not persona theater.

- **Research phase** gathers primary sources with URLs + fetched dates; nothing is fabricated.
- **Every claim is labeled** `[verified]`, `[inferred]`, `[assumed]`, or `[unknown]`.
- **Blind openings** — 4-10 participants write their positions without seeing each other first.
- **Claim-based challenges** — the weakest-supported load-bearing claims get attacked with targeted web lookups, not round-robin assigned opponents.
- **Independent red team** reads the draft decision (not the full transcript) and hunts for overlooked failure modes.
- **Decision schema** — final output is **Go / No-Go / More-Evidence** with the cheapest validation experiment, success criterion, and gate.

**Zero API key required.** It runs entirely inside your Claude Code session using the built-in Agent tool.

---

## Why v2 is different from "AI debate" tools

Most multi-agent debate systems are entertainment: 10 personas with "forbidden phrases" argue past each other and vote. The transcript is fun; the decision is unanchored.

v2 of this plugin was built after running v1 on a real startup pivot and auditing where it misled:

| v1 (the entertainment version) | v2 (this version) |
|---|---|
| Fixed cast of 8-10 personas | Scoper picks 4-10 roles per topic with written rationale |
| Agents argue from priors | Research phase first → shared `evidence.md` with URLs + labels |
| Round-robin rebuttals ("agent N attacks N+1, N+2, N+3") | Claim-extractor ranks load-bearing claims; weakest-supported get challenged |
| "Forbidden phrases" ban hedging → agents over-commit | Evidence labels — honest uncertainty is first-class |
| Synthesizer picks a winner from the transcript | Draft → red team → final; red team attacks the proposed decision as a stranger |
| Ends with "ship it in 30 days" (a plan) | Ends with Go/No-Go/More-Evidence + cheapest experiment under 14 days |
| Prompts claim "retries" and "timeouts" the harness can't enforce | Honest about what the orchestrator does vs. what the harness enforces |
| No resume | `state.json` + `/debate --resume <dir>` |

See [DESIGN-V2.md](DESIGN-V2.md) for the full design rationale.

---

## Install

### From GitHub

```
/plugin install puspak2n/claude-debate
```

### From a local clone

```bash
git clone https://github.com/puspak2n/claude-debate.git
```

Then in Claude Code:

```
/plugin install /absolute/path/to/claude-debate
```

Restart Claude Code after install. The `/debate` command and its seven subagents become available globally.

---

## Usage

```
/debate <topic>
/debate <N> <topic>              # cap participants at N (4-10)
/debate --resume <debate_dir>    # resume an interrupted debate
```

### Examples

```
/debate should we migrate from Postgres to ScyllaDB for the events pipeline?
/debate 6 is a multi-agent code reviewer a viable B2B SaaS in 2026?
/debate ship Tabula v0.2 for banking regulatory submissions, or pivot to revenue leakage recovery?
/debate --resume ./debates/2026-11-02-1830-tabula-pivot/
```

### What you'll see

```
🏛  Debate opened: ship Tabula v0.2 for banking regulatory submissions...
🎭 Cast (6 roles): bank-mrm-head, f2-ai-pm, solo-founder-reality, seed-vc, technical-feasibility, skeptic-dont-build
📚 Evidence: V=11 I=4 A=5 U=4  (solid)
📣 Openings: 6/6 submitted · 23 total verified-labeled claims
🔍 Claims extracted: C1, C2, C3, C4 (priority 1: "F2 AI will enter banking by 2027Q2")
⚔️  Challenges: 1 sustained, 2 refuted, 1 unknown
🤝 Concessions: 2 conceded, 0 contested
🛡️  Red team: 4 failure modes · verdict: defensible pending 2 checks

🏛  SYNTHESIS
=========
# Decision: ship Tabula v0.2 or pivot

## Verdict
**More-Evidence** — Ship Tabula v0.2 scaffolding this week, but gate the full
build on a 10-day cold-email test to bank-MRM contacts.

[... full synthesis document ...]

✅ Debate complete.
📁 Transcript: ./debates/2026-11-02-1830-tabula-pivot/
🎭 6 participants · 6 openings valid · claims extracted: 4 (sustained 1, refuted 2, unknown 1)
🛡️  Red team: 4 failure modes · verdict: defensible pending 2 checks
🏛  Final: More-Evidence · confidence: medium
🧪  Experiment: 10 days, criterion: ≥2 bank-MRM replies to cold outbound
💰  Agent calls: 15
```

The full transcript lives on disk — one directory per debate:

```
debates/2026-11-02-1830-tabula-pivot/
├── topic.md                       # the question verbatim
├── state.json                     # orchestrator state (resumable)
├── scoping.json                   # participants + rationale
├── evidence.md                    # labeled evidence base, every URL + date
├── positions/                     # blind openings, one per role
│   ├── bank-mrm-head.md
│   ├── f2-ai-pm.md
│   └── ...
├── claims.json                    # ranked load-bearing claims
├── challenges/                    # verdicts on each claim
│   ├── C1.md
│   ├── C2.md
│   └── ...
├── concessions/                   # conceded or contested
│   └── C2.md
├── draft_synthesis.md             # pre-red-team draft (not shown to user)
├── red_team.md                    # 3-5 failure modes
└── SYNTHESIS.md                   # the final decision document
```

---

## How it works

Nine phases plus setup:

| Phase | Agent | What it does | Model |
|---|---|---|---|
| 0. Setup | — | mkdir, write state.json, parse args / resume | — |
| 1. Scoping | `debate-scoper` | Pick 4-10 roles tailored to the topic + rationale | haiku |
| 2. Research | `debate-researcher` | Fetch primary sources, build `evidence.md` with labels | default |
| 3. Blind openings | `debate-participant` ×N | Each role writes its position; cannot see others | default |
| 4. Claim extraction | `debate-claim-extractor` | Rank 3-6 load-bearing claims across openings | haiku |
| 5. Challenges | `debate-challenger` ×K | Attack each claim; verdict ∈ {sustained, refuted, unknown}; up to 3 fetches | haiku |
| 6. Concessions | `debate-participant` (owner) | For each refuted claim: concede or defend in ≤80 words | default |
| 7. Draft synthesis | `debate-synthesizer` (pass 1) | Produce `draft_synthesis.md`; not shown to user | default |
| 8. Red team | `debate-red-teamer` | Attack the draft as a stranger would; 3-5 failure modes | default |
| 9. Final synthesis | `debate-synthesizer` (pass 2) | Incorporate red-team findings; produce `SYNTHESIS.md` | default |

**Agent calls per debate:** roughly 1 + 1 + N + 1 + K + (0-K) + 1 + 1 + 1 = **8-20 subagent dispatches** depending on complexity.

**All artifacts are persisted to disk between phases.** A crash, rate-limit, or user interrupt means you can `/debate --resume <dir>` and pick up at the first incomplete step.

---

## What makes v2 "evidence-driven"

Three disciplines, baked into the agent prompts and validated by the orchestrator:

**1. Labels on every claim.** Participants must end every load-bearing claim with `[verified E#]`, `[inferred from E#+E#: derivation = …]`, `[assumed: standard-industry|load-bearing|user-stated]`, or `[unknown]`. The claim-extractor refuses claims without labels.

**2. Resolvable attacks.** Round 2 is not "pick my 3 opponents and rebut." It's: the extractor ranks the weakest-supported load-bearing claims; one challenger per claim runs up to 3 web lookups to settle it. The verdict is explicit: `sustained | refuted | unknown`.

**3. Red team on the draft, not the transcript.** The red-teamer sees only the proposed decision + the evidence base. It attacks the decision as a stranger would. Its failure modes must cite specific evidence or specific absence-of-evidence AND propose a check under $500 or 1 week.

The result: the synthesis's `## Confidence` section has to defend both directions (why not higher AND why not lower), the risks all point at specific `E#`s, and the final deliverable is a cheap test — not a 30-day build plan.

---

## Honest limits (what Claude Code can't enforce)

v1 of this plugin claimed timeouts and retries that the harness doesn't actually support. v2 is explicit:

- **No per-agent timeouts.** Agents return when they return. The orchestrator checks file existence; if a file is missing after dispatch, that role is skipped.
- **No automatic retries by the harness.** The orchestrator dispatches once more with a corrective prompt on validation failure. After two attempts, it surfaces the problem to the user.
- **No live streaming during an Agent call.** Progress is reported between phases, not within.
- **No file locking.** Writes use the atomic-rename pattern (`write path.tmp` then `mv path.tmp path`); the orchestrator skips dispatching if the output file already exists.

The debate directory is append-mostly after each phase, so partial failures leave inspectable artifacts you can read, hand-edit, and resume.

---

## When to use `/debate` (and when not to)

**Good fits:**
- Startup pivot decisions ("should I ship product A or product B?")
- Architecture choices with named incumbents ("should we adopt event sourcing?")
- Investment / allocation decisions with clear comparables
- Scope decisions ("ship v0.2 of X or start v0 of Y?")
- Hypothesis stress-tests before a go-to-market investment

**Bad fits:**
- Pure questions-of-fact that one WebSearch answers (just WebSearch)
- Tiny tactical choices ("rename this variable?") — overkill
- Decisions where you've already decided and want validation theater (use v1 if you want that)
- Topics requiring deep private company data no public source can provide — the system will correctly flag "shallow evidence" but the decision has to lean on `assumed` labels

---

## Verification — did the system work?

Every debate's confidence rating comes from the synthesizer's `## Debate hygiene summary`:
- Evidence base: `V / I / A / U` counts and `solid` vs `shallow` flag
- Participants / openings / verified-claim counts
- Claims extracted / sustained / refuted / unknown
- Red team failure modes + verdict

If the hygiene is weak, the verdict should be `More-Evidence` with an experiment that would strengthen the evidence base. If the synthesizer returns `Go` or `No-Go` on shallow evidence, something's wrong — file an issue.

---

## Design doc

See [DESIGN-V2.md](DESIGN-V2.md) for the full architectural rationale, including every design principle, phase-by-phase execution plan, and the explicit scope cuts.

---

## License

MIT. See [LICENSE](LICENSE).

---

## Credits

Built by [@puspak2n](https://github.com/puspak2n) using Claude Code's native Agent tool. v1 was multi-agent theater; v2 is an evidence-driven decision engine. The redesign came from auditing a v1 run that produced a confident recommendation on partially fabricated inputs — see DESIGN-V2.md section 1 for the specific failures that drove the rewrite.
