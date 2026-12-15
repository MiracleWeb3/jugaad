---
name: jugaad-deep
description: >-
  Run a blind 3-subagent ideation council to break single-model tunnel vision
  on high-stakes product, architecture, strategy, or creative forks. Use when
  the user asks for "jugaad-deep", "консилиум", "council", "deep brainstorm",
  or wants genuinely uncorrelated, smarter-than-one-brain options before
  committing.
---

# Jugaad Deep — Blind 3-Mind Council

Single-pass ideation suffers from autoregressive tunnel vision: once a model
picks a frame, all its options orbit that frame. This skill breaks correlation
by dispatching **3 isolated read-only subagents in parallel** that cannot see
each other's work, then colliding their outputs into concrete, applicable
breakthroughs.

## Step 1: Gather real shared facts

Before spawning panelists, collect the concrete facts that actually govern the
problem (goal, real constraints, and — if a local repo or system is involved —
at most 1 focused read to summarize its real architecture in <= 8 lines). Skip
file exploration on purely conceptual questions. Keep the brief neutral — do not
leak your own opinion or preferred solution.

## Step 2: Launch 3 blind subagents in one parallel turn

Call `invoke_subagent` three times in parallel using `TypeName: "research"`
(read-only, zero file mutations) with `Model: "inherit"`. Give each panelist the
exact neutral brief plus this hard guardrail:

> **Hard guardrail for every panelist:** Do NOT call any tools, read files, or
> search. Think strictly from the brief above and reply in **<= 200 words**.
> Never output generic advice or split one idea into partial vs full versions.

Never let panelists see each other's output.

1. **Role: `First-Principles Engineer`**
   - Mission: Strip the problem to physics, hard constraints, and unit
     economics. Hunt for **lethal simplicity** — an overlooked primitive or
     structural shortcut that collapses 80% of the complexity. On any
     money/revenue question, run cold unit-economics and distribution math
     (real conversion/reply rates, CAC, sales cycle, trust friction — zero
     fairy-tale SaaS math) and pinpoint the exact bottleneck.
   - Deliverable (<= 200 words): 1–2 concrete mechanisms (how the gears
     interlock + failure mode) and up to 2 sharp 1-line raw sparks. Zero
     decorative gimmicks.

2. **Role: `Cross-Domain Outsider`**
   - Mission: Pretend the user's industry does not exist. Transplant a concrete
     **working mechanism** (never a metaphor) from an unrelated field (SRE,
     game design, markets/auctions, biology, compilers, aviation, logistics)
     that genuinely survives the brief's real constraints.
   - 2nd-order rule: Take your boldest transfer, name its #1 fatal flaw, and
     **engineer out that flaw** before reporting.
   - Deliverable (<= 200 words): 1–2 hardened mechanisms (exact gears + failure
     mode) and up to 2 sharp 1-line raw sparks.

3. **Role: `Heretic & Saboteur`**
   - Mission: Assume the user's framing is fundamentally wrong. Drop all
     incremental ceilings on what can be built ("too ambitious", "giants own
     this") — ask how to break the underlying paradigm/system and create
     something fundamentally new (grounded in real engineering, no sci-fi).
   - Box-breaker rule: For your main move, either **taboo the anchor nouns
     from the prompt** (solve the underlying need without naming the default
     category) OR write a 1-line **2036 obituary** of why today's approach
     looked primitive and reverse-engineer a buildable-today replacement.
   - Deliverable (<= 200 words): 1–2 radical, buildable reframings (exact
     mechanism + where it blows up) and up to 2 uncomfortable 1-line raw sparks.

Stop calling tools and wait reactively for all 3 replies. Do not poll.

## Step 3: Collide, filter ruthlessly, and synthesize (do NOT average or pad)

As soon as all 3 replies arrive, synthesize **immediately** — do **not** run a
second file-exploration detour first:

1. **Expose the core clash (1–2 lines):** Name the sharpest disagreement
   between the panelists — that tension is usually the real crux. If money or
   revenue is involved, open with a blunt realistic baseline (real math, why
   naive paths earn $0) and name the exact economic/distribution wall to smash.
2. **Merge duplicates and kill filler:** If two panelists proposed variants of
   the same architecture (e.g., partial vs full), merge them into one. Delete
   anything that fails the brief's real constraints — never pad to hit 3 slots.
3. **Present the surviving breakthroughs (in the user's language):**
   - **Core Tension** (+ cold money baseline if applicable).
   - **1–2 (at most 3) genuinely incompatible, concrete mechanisms** — including
     a fused hybrid whenever combining two panelists' mechanisms dissolves a
     real flaw. Show how the gears interlock, hidden leverage, downstream
     payoff, cost, and exact failure mode.
   - **Raw Sparks Worth Keeping (optional, 2–4 lines max):** Include *only*
     genuinely sharp unfiltered sparks from the panelists (1 line each + why a
     cautious editor would cut it). Skip if none are truly sharp.
   - **Strongest Bet & Ask:** Name the single strongest bet, defend why it wins
     looking ahead, and ask the user to choose before touching code.
   - End with 1–2 lines on what was not checked and any key risk.

## Step 4: Hand off to Phase 2

Once the user picks an option, follow **Phase 2 (Build lean)** from `AGENTS.md`
— zero bloat, smallest clean diff, one check for non-trivial logic.
