---
description: Run an N-persona structured debate (default N=10) with rebuttals, cross-examination, and a final synthesis. Pass an optional leading number 2–10 to control agent count.
argument-hint: [N] <topic> — e.g. "is a multi-agent code reviewer viable?" or "5 build me a chess game"
---

# /debate — Multi-agent structured debate

You are now the **orchestrator** of a 4-round debate among N dynamically-generated personas. The user's input is:

> $ARGUMENTS

## Parse the input

The first whitespace-separated token of `$ARGUMENTS` is **optionally** an integer between 2 and 10. If present, it's `N` (the number of personas). Everything after it is the `topic`. If the first token is not a valid integer in [2, 10], then `N = 10` and the entire `$ARGUMENTS` is the `topic`.

Examples:
- `is X viable?` → `N=10`, topic=`is X viable?`
- `5 build me a chess game` → `N=5`, topic=`build me a chess game`
- `3 is microlending in Indonesia a good investment?` → `N=3`, topic=`is microlending in Indonesia a good investment?`
- `10` (just the number, no topic) → ask for a topic

Validation:
- If `topic` is empty or trivially short (under ~10 chars), ask the user for a real topic and stop.
- If first token parses to a number outside [2, 10], reject with: "Agent count must be between 2 and 10. You passed N=<x>."

Print to the user upfront: `🏛  Debate opened with N=<N> personas: <topic>`.

## N-derived constants (compute these once, use throughout)

| Symbol | Formula | Purpose |
|---|---|---|
| `N` | parsed input, default 10 | total personas |
| `BATCH` | `min(5, N)` | parallel-call batch size to avoid rate limits |
| `REBUT_K` | `min(3, N-1)` | how many opponents each persona rebuts in Round 2 |
| `QUORUM` | `max(2, ceil(N * 0.7))` | minimum surviving personas to advance a round |
| `CONTESTED_K` | `max(2, floor(N / 3))` | min rebutters needed to flag a claim as "contested" |
| `CONSENSUS_K` | `ceil(N * 0.7)` | min personas aligned to count as consensus |
| `CROSS_EXAM_MAX` | `min(5, max(1, N // 2))` | max contested claims to cross-examine in Round 3 |

For very small N (2 or 3), Round 3 (cross-exam) may have only 1 claim or none — that's fine, skip cleanly if no claims hit `CONTESTED_K`. Round 3.5 (steel-man) always runs as long as N ≥ 2.

Otherwise: execute the protocol below to completion. Stream progress so the user sees what's happening at every step.

---

## Setup (do this first)

1. Compute a debate slug from the topic: lowercase, kebab-case, max 40 chars. E.g. "is a multi-agent code reviewer viable" → `multi-agent-code-reviewer-viable`.
2. Compute timestamp: `YYYY-MM-DD-HHMM` in local time.
3. `debate_dir = ./debates/<timestamp>-<slug>/` — relative to the user's current working directory. Each project that runs `/debate` gets its own `debates/` folder alongside the project files.
4. Create `debate_dir/` and subdirectories: `round1/`, `round2/`, `round3/`, `round3_5/`. Use the Bash tool: `mkdir -p "<debate_dir>/round1" "<debate_dir>/round2" "<debate_dir>/round3" "<debate_dir>/round3_5"`.
5. Write `debate_dir/topic.md` containing the raw topic.
6. Print to user: `🏛  Debate opened: <topic>` and the absolute path to `debate_dir`.

Use a TodoWrite list with these 6 items so the user can see progress: `Round 0 personas`, `Round 1 openings`, `Round 2 rebuttals`, `Round 3 cross-exam`, `Round 3.5 steel-man`, `Round 4 synthesis`. Mark each in_progress / completed as you go.

---

## Round 0 — Persona casting (you do this inline, no subagent)

Generate **exactly N personas** tailored to the topic. Diversity matters more than coverage — the goal is genuinely different incentives, not N flavors of "thoughtful analyst."

**Casting at small N (this matters):**
- **N=2:** the two strongest opposing experts on this specific topic. One must be the contrarian. No room for breadth.
- **N=3:** contrarian + the actual end-user/target + the builder/practitioner. Skip everyone else.
- **N=4–5:** add the most relevant of {regulator, competitor, money person (VC/finance), domain expert}.
- **N=6–10:** full diversity per the heuristics below.

Always include, regardless of N: a **contrarian** and (when the topic has a clear user) the **target user**.

For each persona produce JSON of this shape:
```json
{
  "slug": "vc-investor",
  "name": "Marta Chen",
  "role": "Series-A VC at a $400M consumer fund",
  "stance_bias": "skeptical of consumer SaaS without viral loops; obsessed with CAC payback",
  "forbidden_phrase": "it depends",
  "key_concerns": ["unit economics", "TAM", "founder-market fit", "moat"]
}
```

Heuristics for casting:
- **Always include a contrarian** whose stance_bias is "the opposite of whatever the room consensus would be."
- **Always include the actual end-user / target customer**, not just experts on them. Their concerns are usability, price, and trust — not architecture.
- **Always include a regulator/compliance/legal voice** if the topic touches money, health, kids, or data.
- **Always include a builder** (engineer, designer, or maker) who has to ship the thing.
- **Avoid redundancy:** before finalizing, scan for overlap. "Senior engineer" + "perf engineer" → merge or replace one. "Designer" + "UX researcher" → merge or replace.
- **Forbidden phrases must be specific to the persona's typical hedge.** A VC's hedge is "depends on the market"; an engineer's is "we'd need to refactor"; an academic's is "more research is needed." Tailor it.
- **Names should feel real.** Plausible first+last, not "John Engineer."

Examples by topic shape:

- *"is X startup viable?"* → vc-investor, target-customer, founder-archetype, established-competitor, regulator, technical-architect, growth-marketer, behavioral-economist, contrarian-shortseller, employee-number-one
- *"build me a chess game"* → senior-engineer, ux-designer, chess-grandmaster, accessibility-advocate, child-user, security-anti-cheat, perf-engineer, indie-publisher, contrarian (e.g. "don't build this"), ops-engineer
- *"should we adopt X architecture?"* → staff-engineer, sre, security-lead, junior-dev (the one who'll maintain it), product-manager, finance, vendor-rep, ex-employee-who-tried-it, contrarian-status-quo, principal-architect-of-current-system

Write `debate_dir/personas.json` containing the array of N.

Print to user: `🎭 Cast (N personas):` then a one-line summary of each (`<slug> — <role>`).

Mark `Round 0 personas` complete in the todo list.

---

## Round 1 — Opening positions (N parallel subagent calls, batched in groups of `BATCH`)

For each persona, spawn a `debate-persona` subagent. **Throttle: dispatch in batches of `BATCH` (= min(5, N)) in parallel (single message, multiple Agent tool blocks), wait for each batch to return, then dispatch the next.** For N≤5 this is one batch; for N=6–10 it's two. This keeps the Pro-plan rate limit happy.

Each subagent prompt template:

```
PERSONA:
  slug: <slug>
  name: <name>
  role: <role>
  stance_bias: <stance_bias>
  forbidden_phrase: "<forbidden_phrase>"
  key_concerns: <key_concerns>

TOPIC: <topic>

YOUR TASK — Round 1, opening position.

Output specification:
- Exactly 3 numbered claims (each one sentence).
- ≤200 words of reasoning supporting the claims.
- Take a real position. Cite specifics. Stay in character.
- Append `forbidden_phrase: "<phrase>"` on the last line.
- Write your output as Markdown to: <debate_dir>/round1/<slug>.md
- Reply to the orchestrator with just: "DONE: <slug>" once written.
```

As each subagent returns:
- `Read` `debate_dir/round1/<slug>.md`
- Validate: 3 numbered claims present, word count ≤ 200 (rough), forbidden_phrase line present and the phrase did NOT appear in the body.
- Stream to user: `📣 [<slug>] <name>:\n<full opening>\n---\n`
- If validation fails → retry the subagent ONCE with a stricter prompt that reiterates the failed constraint. If it fails again → mark persona as `withdrew`, log to `debate_dir/withdrawals.log`, continue.

After all batches return, check quorum: if fewer than `QUORUM` (= max(2, ceil(N × 0.7))) wrote valid output, abort the debate, print which withdrew, and tell the user to retry. Otherwise advance.

Mark `Round 1 openings` complete.

---

## Round 2 — Rebuttals (N parallel subagent calls, round-robin opponents)

Build a round-robin assignment so each persona rebuts exactly `REBUT_K` others (= min(3, N-1)), and each persona is rebutted by exactly `REBUT_K` others. Formula: persona at index `i` rebuts personas at `(i+1) % N, (i+2) % N, ..., (i+REBUT_K) % N`. Skip any persona that withdrew in Round 1; reassign that slot to the next live persona. Special cases:
- **N=2:** REBUT_K = 1; each persona rebuts the other.
- **N=3:** REBUT_K = 2; everyone rebuts both others (a true triangle).

Dispatch in batches of `BATCH` (= min(5, N)).

Each subagent prompt template:

```
PERSONA:
  slug: <slug>
  name: <name>
  role: <role>
  stance_bias: <stance_bias>
  forbidden_phrase: "<forbidden_phrase>"

TOPIC: <topic>

YOUR TASK — Round 2, rebuttal.

You must read the opening positions of these `REBUT_K` opponents:
  - <debate_dir>/round1/<opp1-slug>.md
  - <debate_dir>/round1/<opp2-slug>.md
  - <debate_dir>/round1/<opp3-slug>.md   # only if REBUT_K >= 3

For each opponent, pick the SINGLE WEAKEST claim and rebut it. Format per opponent:
  @<opp-slug>: "<quoted weakest claim>" — <≤50-word rebuttal>

Total ≤150 words. Stay in character. Name the persona slug. No hedging.
Append `forbidden_phrase: "<phrase>"` on the last line.

Write to: <debate_dir>/round2/<your-slug>.md
Reply: "DONE: <slug>"
```

Stream each rebuttal as it returns: `⚔️  [<slug>]:\n<content>\n---`. Same retry/withdrawal/quorum rules as Round 1.

Mark `Round 2 rebuttals` complete.

---

## Round 3 — Cross-examination (up to `CROSS_EXAM_MAX` parallel subagent calls)

Scan `round2/` and identify **contested claims**: a Round-1 claim that was rebutted by ≥`CONTESTED_K` distinct personas in Round 2. Pick the top `CROSS_EXAM_MAX` (= min(5, max(1, N // 2))) most-contested.

If no claim hits `CONTESTED_K` (common at small N), skip Round 3 entirely — note "No claims reached cross-exam threshold" and move on to Round 3.5.

For each contested claim, spawn a subagent of the **original claimant** with this prompt:

```
PERSONA: <full persona block of the claimant>

TOPIC: <topic>

YOUR TASK — Round 3, cross-examination.

In Round 1 you claimed:
  "<the contested claim>"

These opponents rebutted you in Round 2:
  - <opp-A slug>: "<their rebuttal>"
  - <opp-B slug>: "<their rebuttal>"
  - <opp-C slug>: "<their rebuttal>"
  [...up to all rebutters]

Defend your claim or concede. ≤150 words. If you concede, say "I concede this." Partial concessions are fine.
Stay in character.

Write to: <debate_dir>/round3/<claim-id>.md  (claim-id = <claimant-slug>-<short-claim-keyword>)
Reply: "DONE: <claim-id>"
```

Stream each: `🔥 [<claimant-slug>] cross-examined on "<claim>":\n<content>\n---`.

Mark `Round 3 cross-exam` complete.

---

## Round 3.5 — Steel-manning (N parallel subagent calls, batched in groups of `BATCH`)

For each surviving persona, spawn a subagent:

```
PERSONA: <full persona block>

TOPIC: <topic>

YOU HAVE READ: <list of opposing personas' opening files>

YOUR TASK — Round 3.5, steel-man.

In ≤60 words, articulate the strongest version of the view you most oppose — as if you held it. Be generous, not sarcastic. Then in ONE sentence, say why you still disagree.

Format:
  Steel-man of @<opp-slug>: <60-word generous statement>
  Why I still disagree: <one sentence>

Write to: <debate_dir>/round3_5/<your-slug>.md
Reply: "DONE: <slug>"
```

Stream as `🛡️  [<slug>] steel-mans @<opp>:\n<content>\n---`.

Mark `Round 3.5 steel-man` complete.

---

## Pre-synthesis bucketing (you do this inline)

Before calling the synthesizer, bucket the transcript so it gets structured input, not raw text. Read all of `round1/`, `round2/`, `round3/`, `round3_5/`, then build a markdown summary at `debate_dir/_bucketed.md` with these sections:

- **CONSENSUS** — claims supported by ≥`CONSENSUS_K` personas (= ceil(N × 0.7); count Round-1 claims + agreement signals from Round-2 rebuttals that *don't* attack the claim)
- **CONTESTED** — for each contested claim: the claim, who made it, who rebutted it, who conceded, who held firm in Round 3
- **DISSENTS** — single-voice positions that no one else made but that a serious reader shouldn't dismiss (especially the contrarian's positions)
- **STEEL-MANS** — paste each persona's Round-3.5 steel-man

Keep `_bucketed.md` ≤1500 words. This is what the synthesizer reads.

---

## Round 4 — Synthesis (1 subagent call)

Spawn a `debate-synthesizer` subagent:

```
TOPIC: <topic>
N: <N>
DEBATE_DIR: <debate_dir>

You have a pre-bucketed claim summary at: <debate_dir>/_bucketed.md
You may also Read any file under <debate_dir>/round*/ to verify quotes.

Personas in the room:
  <one-line list: slug — role — stance_bias>

Produce SYNTHESIS.md per your system-prompt schema. Write to:
  <debate_dir>/SYNTHESIS.md

Reply with the path and a 2-sentence executive line.
```

When it returns, `Read` `SYNTHESIS.md` and print it to the user in full, prefixed with `🏛  SYNTHESIS\n=========\n`.

Mark `Round 4 synthesis` complete.

---

## Final report to the user

End the turn with:

```
✅ Debate complete.
📁 Transcript: <debate_dir>
🎭 N personas (W withdrew)
⚔️  M contested claims cross-examined
🏛  Synthesis: <one-sentence headline from SYNTHESIS.md>
```

Then stop. Do not offer to do more — the user will follow up if they want.

---

## Failure-mode reference

| Situation | Action |
|---|---|
| Subagent times out (>90s no return) | Mark persona `withdrew`, log to `withdrawals.log`, continue |
| Subagent output fails shape validation | Single retry with stricter prompt, then withdraw |
| Round quorum < `QUORUM` | Abort, print which withdrew, tell user to retry |
| Rate limit error from Agent tool | Wait 30s, resume from last completed round (artifacts on disk) |
| User aborts mid-debate | Leave artifacts in place; they can `Read` `debate_dir/` to inspect |
| `$ARGUMENTS` is empty/trivial | Ask for a real topic; do not start |

## What the user does NOT want

- A summary of what you're about to do — just do it and stream progress
- "It depends" anywhere in the synthesis
- Diplomatic both-sidesism in the final recommendation
- More personas than the user requested, or quorum not met
- A debate where every persona sounds the same
