# Multi-Agent Debate (`/debate`)

A Claude Code plugin that runs a **structured N-persona debate** on any topic — opening positions, rebuttals, cross-examination, steel-manning, then a final synthesis. Personas are generated dynamically per topic, stay rigidly in character, and disagree by name.

**No API key required.** It runs entirely inside your existing Claude Code session by spawning parallel subagents through the built-in `Agent` tool.

---

## Why

A single Claude reply averages opinions and hedges. A single expert is one viewpoint. A debate among 10 incentive-misaligned roles — the VC, the engineer, the customer, the regulator, the contrarian — surfaces the strongest arguments on every side and forces a defensible final recommendation.

Use it for:

- **Validating a startup idea** — `/debate is a multi-agent code reviewer a viable B2B SaaS in 2026?`
- **Choosing an architecture** — `/debate should we adopt event sourcing for the payments service?`
- **Scoping a build** — `/debate build me a chess game`
- **Stress-testing a hypothesis** — `/debate microlending in Indonesia is a good investment thesis`
- **Career / life decisions** — `/debate 3 should I quit my job to go freelance?`

---

## Install

### From this GitHub repo (recommended)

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

After install, restart Claude Code. The `/debate` command and its two subagents (`debate-persona`, `debate-synthesizer`) become available globally.

---

## Usage

```
/debate <topic>
/debate <N> <topic>
```

`<N>` is an optional integer between **2 and 10** (default **10**). Lower N means a tighter, cheaper debate; higher N means more diverse perspectives at the cost of more subagent calls.

### Examples

```
/debate is a multi-agent code reviewer viable B2B SaaS in 2026?
/debate 5 build me a chess game
/debate 3 should I migrate from Postgres to ScyllaDB?
/debate 2 should I quit my job?
```

### What you'll see

```
🏛  Debate opened with N=5 personas: build me a chess game

🎭 Cast (5 personas):
  - senior-engineer — Staff engineer who's shipped 3 multiplayer games
  - chess-grandmaster — IM-titled player with coaching practice
  - target-user — Casual player who quit Chess.com over UX
  - indie-publisher — Founder of a 2-person game studio
  - contrarian — Argues "don't build this; the market is owned"

📣 [contrarian] Marcus Vale: Don't build it. Chess.com owns this market...
⚔️  [chess-grandmaster] rebuts @contrarian: "owns this market" — Chess.com owns the *general* market...
🔥 [contrarian] cross-examined on "the market is owned": [defends or concedes]
🛡️  [senior-engineer] steel-mans @contrarian: ...

🏛  SYNTHESIS
=========
# Synthesis: build me a chess game

## Final recommendation
Don't build a general chess client. Build a chess *variant* (bughouse or fog-of-war) for an underserved niche. MVP scope: $40k, 12 weeks, web-first...
```

A full transcript is saved under `./debates/<timestamp>-<slug>/` in your current working directory:

```
debates/2026-04-24-1830-chess-game/
├── topic.md
├── personas.json
├── round1/                  # opening positions
│   ├── senior-engineer.md
│   ├── chess-grandmaster.md
│   └── ...
├── round2/                  # rebuttals
├── round3/                  # cross-examination (only contested claims)
├── round3_5/                # steel-manning
├── _bucketed.md             # pre-synthesis claim summary
├── SYNTHESIS.md             # final recommendation
└── withdrawals.log          # any persona that timed out or failed validation
```

---

## How it works

Four rounds plus a casting step:

| Round | What happens | Subagent calls |
|---|---|---|
| **0 — Casting** | Main Claude generates `N` personas tailored to the topic. Each gets a slug, role, stance bias, key concerns, and a `forbidden_phrase` (anti-hedge anchor). | 0 |
| **1 — Openings** | Each persona writes 3 numbered claims + ≤200 words. Run in parallel batches of 5. | N |
| **2 — Rebuttals** | Round-robin: each persona rebuts `min(3, N-1)` opponents' weakest claims. | N |
| **3 — Cross-exam** | The most contested claims get cross-examined; the original claimant must defend or concede. | up to 5 |
| **3.5 — Steel-man** | Each persona articulates the strongest version of the view it most opposes. Kills groupthink. | N |
| **4 — Synthesis** | A separate `debate-synthesizer` agent reads the bucketed transcript and writes the final recommendation. | 1 |

**Cost (rough subagent calls per debate):**

| N | Total calls | Approx wall time |
|---|---|---|
| 2 | ~7 | 2–3 min |
| 3 | ~10 | 3–4 min |
| 5 | ~17 | 5–7 min |
| 10 | ~28 | 8–12 min |

All artifacts are persisted to disk between rounds, so a crash or rate-limit doesn't lose work — the orchestrator can resume from the last completed round.

---

## Design choices worth knowing

- **Personas are generated per topic.** A debate about a chess game gets a chess grandmaster; a debate about a startup gets a VC. No fixed cast.
- **Personas are anchored against drift** with a `forbidden_phrase` (e.g., "you must not say 'it depends'") restated in every round's prompt.
- **Quorum-based progression.** A round advances when ≥`ceil(N × 0.7)` personas return valid output. Any persona that times out or fails validation is marked `withdrew` and the debate continues.
- **Round-robin opponents** in Round 2 (each persona rebuts 3 specific others) — avoids the quadratic context blow-up of every-persona-reads-every-other.
- **Pre-synthesis bucketing.** The orchestrator reads the full transcript and emits a `_bucketed.md` summary (consensus / contested / dissents / steel-mans). The synthesizer reads the buckets, not the raw transcript — produces tighter, more decisive synthesis.

---

## Repo layout

```
claude-debate/
├── .claude-plugin/
│   └── plugin.json           # plugin manifest
├── commands/
│   └── debate.md             # /debate slash command (the orchestrator)
├── agents/
│   ├── debate-persona.md     # subagent that plays one persona
│   └── debate-synthesizer.md # subagent that writes the final synthesis
├── debates/                  # output directory (auto-created in user CWD)
├── README.md
├── LICENSE
└── .gitignore
```

---

## Limitations & honest caveats

- **Personas are LLM simulations, not real domain experts.** They can be wrong about specific facts (numbers, dates, regulations). Treat the debate as a structured thinking aid, not a citation source.
- **Token cost scales with N.** N=10 burns ~28 subagent calls. On Claude Code Pro plans you may hit per-minute rate limits during large debates — drop to N=5 or N=3.
- **The synthesizer can still hedge if you let it.** If the final recommendation feels wishy-washy, re-invoke with a more pointed topic ("decide between X and Y" beats "thoughts on X").
- **No streaming inside subagents.** Each persona's output appears all at once when its subagent returns; you don't see them think live. The orchestrator streams between rounds.

---

## Contributing

PRs welcome. Particularly interested in:

- Better persona casting heuristics for specific topic shapes (legal, medical, geopolitical)
- A `--quick` mode that skips Round 3.5 for ~25% cost reduction
- Format improvements to `SYNTHESIS.md` (tables, decision matrices)

---

## License

MIT. See [LICENSE](LICENSE).

---

## Credits

Built by [@puspak2n](https://github.com/puspak2n) inside Claude Code, using Claude Code's own `Agent` tool to orchestrate the debate. Pattern inspired by AutoGen / CAMEL / Society of Mind, but adapted to run zero-infrastructure inside the Claude Code harness.
