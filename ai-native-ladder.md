# The AI-Native Ladder — one page

*Stage version. 10 minutes, founder audience, teaser not course.*
*Source framework: Boris Cherny, "Steps of AI Adoption," July 2026.*

---

## The one sentence

**Every rung is a 10x jump in what one person can produce. Most companies are stuck on rung 1 and think they've "adopted AI."**

---

## The ladder

*Rung names and agent counts are Cherny's, verbatim — don't drift from them on stage.*

```
  RUNG                  YOUR ROLE          WHAT IT LOOKS LIKE           WHAT BLOCKS YOU
  ──────────────────────────────────────────────────────────────────────────────────────
   4  AI-NATIVE         Steering by        You state an outcome.        Knowing what's
      ~1,000+ agents    intent             A fleet runs it. You         worth doing at all
                                           monitor by exception.
      ▲
   3  SUPERVISED        Manager of         Nobody starts the work.      Trust in the loop;
      AUTONOMY          managers           It starts itself. People     team decision speed
      ~100 agents                          handle what breaks.
      ▲
   2  PARALLEL          Orchestrator       One person runs 5-10         Review. You're
      ~10 agents                           agents at once. Machine      reading six streams
                                           checks work before you see it.
      ▲
   1  ASSISTED          You + an agent,    One person, one chat,        Your own attention.
      ~1 agent          a pair             one task. You watch          You can't look away
                                           every word.
      ▲
   0  GATED             Nobody             "We're still evaluating."    Security, legal,
      0 agents                             Team uses AI on phones anyway. IT approvals
```

**Rung 1 is the trap.** Everyone with a ChatGPT license is at rung 1 and calls it done. Rung 1 is 1x. You bought a license and got a faster typist.

---

## What each rung actually means

| Rung | The tell | The economics |
|---|---|---|
| **0 — Gated** | AI is banned or gated. People use it on their phones anyway. | Risk you can't see |
| **1 — Assisted** | One person, one session, watching every word. | 1 person = 1 person |
| **2 — Parallel** | One person, many agents, a machine check gating the output. | 1 person = 10 people |
| **3 — Supervised autonomy** | Nobody starts the work. It starts itself. Humans do exceptions. | 1 person = 100 people |
| **4 — AI-native** | You steer by intent. "Launch in Germany." | 1 person = a department |

**Cherny's unlock lines** (good verbatim stage quotes):
- Rung 1: "A change that used to fill an afternoon becomes something you finish between meetings."
- Rung 2: "A backlog that used to take the team weeks becomes one engineer's afternoon of orchestration."
- Rung 4: "The quarter-long migration becomes a workflow you kick off and check on."

**The rung-3 culture shift:** "Did you read the code?" becomes "What context was the model missing, and how do we solve it for next time?"

---

## How a department climbs one rung

**The whole ladder is gated by one thing: can the machine check its own work in a way you trust?**

Engineering gets this nearly free — tests, build, lint. Nothing else does. There is no compiler for a contract and no test suite for a brand. **Building that check IS the work.**

Four questions translate the ladder into any department:

```
  1. What is this department's "tests pass"?
     → the check that lets a human stop reading everything

  2. What is the queue that never shrinks?
     → where you prove it first

  3. What events should start work automatically?
     → your rung 3

  4. What must stay human, permanently?
     → the line that lets an executive say yes
```

Answer those four and you have climbed a rung. That's it.

---

## The company-level frame

**A company is not on one rung.** Engineering might be at 2, support at 1, finance at 0.

Your AI-native grade is a heatmap, not a number. Applied across every department = an AI-native company.

```
  Engineering   ██████████░░░░░  2
  Support       █████░░░░░░░░░░  1
  Sales         █████░░░░░░░░░░  1
  Finance       ░░░░░░░░░░░░░░░  0
  Legal         ░░░░░░░░░░░░░░░  0
```

---

## The one warning

**Don't skip rungs.** Scaling agent count before the loop has earned trust is how pilots die. You can't buy autonomy your verification loop hasn't earned.

---

## The quiet AuraPath beat

One slide, no pitch: *this is what we do — grade the org on the ladder, then climb it with them.* The path is in the name. Move on.

---

## Decisions locked (Travis, Jul 18)

- **Departments:** Engineering (the reference — check is free) → Support → Sales.
  Engineering leads because it's relatable to most of the room, then two
  non-technical departments that have to *build* the check.
- **AuraPath beat:** one line + "Grab me at the break →". No services list, no CTA slide.
- **Source:** artifact URL 404'd; Travis pasted the full Cherny table directly.
  Rung names and agent counts above are verbatim from it.

## Built

8 slides at `master-deck/sections/ai-native.html` — cover → ladder → the trap →
the gate → three departments → four questions → heatmap → AuraPath beat.

## Swap-in if an example doesn't land

Finance is the strongest alternate for Sales: the queue is the monthly close,
the check is tie-out to source systems, and "continuous close" is a vivid rung 3.
Slightly less relatable to an early founder than Sales, which is why it's the reserve.
