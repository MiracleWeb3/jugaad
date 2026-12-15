---
name: jugaad-deep
description: >-
  Run a blind 3-subagent council (Organic Systems Architect, Radical Outsider,
  Adversarial Production Saboteur) to break single-model tunnel vision and
  crash-test designs for 7 days of real production before committing. Use when
  the user asks for "jugaad-deep", "консилиум", "council", "deep brainstorm",
  or wants genuinely bold, battle-hardened system architecture.
---

# Jugaad Deep — Blind 3-Mind Council + Production Saboteur

Single-pass ideation suffers from two failures: autoregressive tunnel vision
(all options orbit one frame) and happy-path blindness (the author falls in
love with a "clean" 15-line sandcastle that shatters in production). This skill
dispatches **3 isolated read-only subagents in parallel** — two orthogonal
inventors plus a ruthless **Adversarial Production Saboteur** — then collides
their outputs so only battle-hardened breakthroughs survive.

## Step 1: Gather real shared facts

Before spawning panelists, collect the concrete facts that govern the problem
(goal, hard constraints, real volumes/metrics, and — if a local repo/DB/UI is
involved — at most 1 focused inspection to summarize actual architecture and
pain points in <= 10 lines). Skip file exploration on purely conceptual
questions. Keep the brief neutral — never leak your preferred solution.

## Step 2: Launch 3 blind subagents in one parallel turn

Call `invoke_subagent` three times in parallel using `TypeName: "research"`
(read-only, zero file mutations) with `Model: "inherit"`. Give each panelist the
exact neutral brief plus this hard guardrail:

> **Hard guardrail for every panelist:** Do NOT call any tools, read files, or
> search. Think strictly from the brief above and reply in **<= 220 words**.
> Never output generic advice, decorative metaphors, or partial-vs-full splits.

Never let panelists see each other's output.

1. **Role: `Organic Systems Architect`**
   - Mission: Reject spiderwebs of coupled scripts, queues, and flags. Invent
     **ONE unified, organic, self-contained mechanism** that collapses the root
     pains into a coherent engine with minimal moving parts, zero boilerplate,
     and high real-world yield. Drop premature incrementalism — think at
     maximum engineering ambition (grounded in real systems, no sci-fi). On
     money/market tasks, run brutal cold unit economics first.
   - Deliverable (<= 220 words): 1–2 concrete unified architectures (exact gears
     + how coupling disappears) and up to 2 sharp 1-line raw sparks.

2. **Role: `Radical Outsider`**
   - Mission: Pretend the user's industry does not exist. Transplant a concrete
     **working mechanism** (never a decorative label like "like RimWorld" on top
     of generic widgets) from an unrelated field, OR apply **anchor-noun taboo**
     / **2036 obituary buildable today** to reframe the system completely.
   - 2nd-order rule: Name the #1 fatal flaw of your boldest mechanism and
     **engineer that flaw out** before reporting.
   - Deliverable (<= 220 words): 1–2 hardened non-obvious mechanisms (exact
     gears + real failure boundary) and up to 2 sharp 1-line raw sparks.

3. **Role: `Adversarial Production Saboteur`**
   - Mission: Do NOT invent cute features. Your SOLE job is to **simulate 7–30
     days of ugly real production** and list every concrete way typical designs
     for this brief fail silently or catastrophically: yield collapse / "skip
     carnivals", 4 AM crash / zombie process / stale lockfile / session expiry
     without closed-loop self-healing, hidden state desync between flags/queues,
     UI scroll-bloat / cramped layouts, or fairy-tale financial assumptions.
   - Deliverable (<= 220 words): The top 4–5 concrete kill-vectors + the exact
     **closed-loop invariants & recovery mechanisms** any serious architecture
     MUST embed to survive them.

Stop calling tools and wait reactively for all 3 replies. Do not poll.

## Step 3: Collide, sabotage-proof, and synthesize (do NOT average or pad)

As soon as all 3 replies arrive, synthesize **immediately** — do **not** run a
second file-exploration detour first (exception: on a UI redesign task where
real visual references were requested, at most 1 quick `search_web` call to
attach real verifiable reference links):

1. **Expose the core tension (1–2 lines):** Name the sharpest clash between the
   inventors and the Saboteur. If money or revenue is involved, open with cold
   baseline math and the exact economic/distribution wall to smash.
2. **Sabotage-proof every surviving option:** Run the Architect's and Outsider's
   proposals through EVERY kill-vector from the Saboteur. Merge duplicates,
   delete anything that misses the user's real goal or collapses on yield, and
   **embed the Saboteur's closed-loop recovery & yield invariants directly into
   each surviving architecture** (never leave them as passive risk notes).
3. **Present only what survived (in the user's language):**
   - **Core Tension** (+ cold money baseline if applicable).
   - **1–2 (at most 3) genuinely incompatible, sabotage-proof architectures** —
     fusing Architect + Outsider when they cleanly dissolve each other's flaws.
     Prove concretely how the gears interlock, real yield math, closed-loop
     self-healing path, and remaining edge boundaries.
   - **Raw Sparks Worth Keeping (optional, 2–4 lines max):** Include *only*
     genuinely sharp unfiltered sparks. Skip if none stand out.
   - **Strongest Bet & Ask:** Name the single strongest bet, defend why it wins
     over 30+ days of real operation, and ask the user to choose before coding.
   - End with 1–2 lines on what was not checked and any key risk.

## Step 4: Hand off to Phase 2

Once the user picks an option, follow **Phase 2 (Build clean)** from `AGENTS.md`
— zero boilerplate and minimal coupling, with full resilience intact.
