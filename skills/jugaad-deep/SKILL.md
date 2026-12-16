---
name: jugaad-deep
description: >-
  ONLY invoke when the user explicitly asks for "jugaad-deep", "break attractor",
  "kill attractor", "shatter", "council", "deep council", "go nuclear",
  "nuclear", "hard reset", "clean room", "heavy artillery", "max depth",
  "сломай аттрактор", "убей аттрактор", "консилиум", "разнеси", "ядерный режим",
  "на максимум", "максимум глубины", "тяжёлая артиллерия", "чистая комната",
  "полный сброс", or "переизобрети до основания". Never auto-trigger on normal
  prompts. Runs a 2-stage Causal Depth + Elegance Relay: Subagent 1 bans naive
  defaults and clever symptom-imitation; Subagent 2 invents at full unbound
  depth; Lead demolishes only plumbing add-ons while preserving 100% of the core
  depth.
---

# Jugaad Deep — 2-Stage Causal Depth + Plumbing Elegance Relay

Putting cost/tool caps on the inventor shrinks bold depth; skipping elegance
compression produces 6-service Rube-Goldberg plumbing. This relay separates the
two: Subagent 2 invents at full unbound depth, then the Lead compresses ONLY
the plumbing around that core without weakening the breakthrough.

## Step 1: Map & Ban Both False Attractors (Subagent 1)

Distill the user's goal into a 4-line neutral brief (zero legacy file names).
Call `invoke_subagent` with `TypeName: "research"`, `Model: "inherit"`,
`Role: "Attractor Mapper"`:
- Hard guardrail: Do NOT call any tools, read files, or search. Reply in <= 150 words.
- Mission: Name BOTH (a) Attractor #1 (naive automation playbook) AND
  (b) Attractor #2 (clever surface-imitation: stochastic timers, fake moods/energy,
  "diaries", persona prompts, or proxy relays that still only fake outward patterns).

Stop calling tools and wait reactively for Subagent 1.

## Step 2: Invent the Deep Root-Cause Engine at Full Unbound Depth (Subagent 2)

Once Subagent 1 replies, call `invoke_subagent` with `TypeName: "research"`,
`Model: "inherit"`, `Role: "Unbound Root-Cause Inventor"`:
- Hard guardrail: Do NOT call any tools, read files, or search. Reply in <= 320 words.
- Feed it the user's neutral brief PLUS Subagent 1's ENTIRE output inside a
  `HARD-BANNED (NO SYMPTOM SIMULATION)` block.
- Mission: Do NOT fake outward patterns and do NOT hold back for fake cheapness
  caps. Ask where the desired quality *actually comes from in real life* and
  invent **1–2 deeply alive, concrete engines** driven by real activity, real
  world friction, stakes, lived memory of consequences/failures, and real
  feedback loops. Show exact concrete gears. **STRICT BAN on academic/Greek
  jargon** (plain builder language only). Include 2–3 sharp 1-line sparks.

Stop calling tools and wait reactively for Subagent 2.

## Step 3: Plumbing-Only Elegance Compression + Day-30 Stress-Test

Once Subagent 2 replies, synthesize immediately (in the user's language):
1. State the banned Attractor #1 + #2 in 2 crisp lines.
2. **Plumbing-Only Compression (PRESERVE 100% OF CORE DEPTH):**
   - Keep every core mechanism that creates the real "wow" depth (including
     lived failure memory, real hands-on world checks, or 1 essential sandbox/API
     if it IS the engine).
   - **Demolish ONLY redundant plumbing add-ons** around it: collapse 5
     microservices + separate Watchdog daemons into 1 clean idempotent loop + 1
     state DB (crash-safe by design) with cheap deterministic pre-filtering so
     LLMs fire only on real diffs.
   - Verify Day-30 survival (real daily yield, structural + closed-loop
     recovery, cold ban/money math with an honest 2-tier cost: *lean start* vs
     *full depth*).
3. Present tightly in plain builder language (zero academic jargon, ~12–16 KB
   max): core breakthrough + concrete gears + honest 2-tier cost & survival +
   2–3 sharp sparks if truly strong + strongest bet & ask. End with 1 line on
   what was not checked and real risk.
