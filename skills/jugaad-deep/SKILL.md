---
name: jugaad-deep
description: >-
  ONLY invoke when the user explicitly asks for "jugaad-deep", "чистая комната",
  "clean-room", "консилиум", or "council". Never auto-trigger on normal
  prompts. Dispatches a Clean-Room Inventor (blind to legacy code so it cannot
  anchor on existing hacks) in parallel with a Reality Breaker, then lands the
  breakthrough cleanly into the real project.
---

# Jugaad Deep — Clean-Room Inventor + Reality Breaker

Reading legacy code before ideating anchors an LLM to existing files, queues,
and hacks — making real invention nearly impossible. This skill physically
breaks anchoring by isolating a **Clean-Room Inventor** from the existing
codebase, running a **Reality Breaker** in parallel, and only then landing the
breakthrough into the real system.

## Step 1: Write a pure-outcome brief (ZERO legacy architecture)

Distill the user's real desire into **4–6 neutral lines**:
- What must happen in the real world (exact outcome & target daily yield).
- Hard external constraints (platform rules, budget, viewport/device, timeline).
- **Strip out ALL existing filenames, module names, DB tables, old queues, and
  current hacks.** Do not leak the current codebase into the brief.

## Step 2: Launch 2 blind subagents in one parallel turn

Call `invoke_subagent` twice in parallel using `TypeName: "research"`
(read-only, zero file mutations) with `Model: "inherit"`. Give both the exact
pure-outcome brief plus this hard guardrail:

> **Hard guardrail:** Do NOT call any tools, read files, or inspect any repo.
> Think strictly from the brief above and reply in **<= 260 words**.

1. **Role: `Clean-Room Inventor`**
   - Mission: Pretend no legacy code exists and industry conventions are wrong.
     Invent **1–2 radically organic, self-contained mechanisms** from scratch
     that solve the user's desire so cleanly and powerfully they react *"holy
     shit, I wouldn't even have thought of that"*.
   - Rules: Pure invention, zero timid incrementalism, zero decorative
     metaphors on generic widgets, no sci-fi. Show concretely how the living
     mechanism works end-to-end (if money/markets are involved, anchor to cold
     real economics).

2. **Role: `Reality & Edge-Case Breaker`**
   - Mission: Do NOT design features. Simulate 7–30 days of ugly real operation
     for this outcome and expose the top 4–5 concrete kill-vectors: yield
     collapse / skip carnivals, 4 AM crash / zombie / lockfile / session
     recovery gaps, hidden state desync, UI scroll-bloat, or fake financial
     math — plus the exact closed-loop invariants required to survive them.

Stop calling tools and wait reactively for both replies. Do not poll.

## Step 3: Harden and land the breakthrough

As soon as both replies arrive:

1. **Harden the invention:** Test the Clean-Room Inventor's boldest mechanism
   against every kill-vector from the Reality Breaker. Engineer closed-loop
   self-healing and real yield math directly into the mechanism — **without**
   shrinking its ambition back into a boring patch.
2. **Land into reality (only if working in an existing repo):** Now compare the
   hardened organism against the current codebase (at most 1 focused read if
   not already in context) and show the cleanest way to *replace* the tangled
   parts rather than duct-taping them. On UI redesigns, attach real verifiable
   reference links via `search_web` if needed.
3. **Present concisely (in the user's language):**
   - **1** dominant organic breakthrough (or **2** genuinely incompatible bets —
     never pad, never split partial vs full) showing how the gears interlock,
     how it survives 4 AM failures and hits real yield, and how it replaces the
     old tangle.
   - Optional 2–3 sharp unfiltered 1-line sparks *only* if truly worth keeping.
   - Ask the user to confirm or tweak before touching code.
   - End with one line: what was not checked and any real risk.
