# Xinje PLC + HMI Agent

An AI agent that turns a machine description into a complete, compilable
industrial automation project: a Xinje PLC program plus its HMI screens.

Built by an industrial automation engineer who got tired of writing the same
alarms, interlocks, permission screens and recipe pages for every machine —
and of AI-generated control code that looks right but fails on timing edge
cases.

## What it does

Given a structured description of a machine (process steps, IO, actuators,
sensors, safety requirements), the agent produces:

- **PLC program** — process state machine, safety interlocks, alarm handling,
  manual/auto modes, production statistics
- **HMI project** — operation, parameter, recipe, alarm and permission
  screens with consistent bindings to PLC variables
- **Evidence pack** — audit results, simulation results and compile logs for
  both sides, so a human engineer can review before anything reaches a machine

## How it works

1. **Structured specification first.** Intent, process steps, IO list and
   assumptions are written down and audited before any code exists.
2. **Audited template library.** Fixed blocks (alarms, safety interlocks,
   permissions, recipes, statistics, analog filtering) are versioned,
   hash-locked templates. New machines assemble them; they are never rewritten
   from scratch. If a template hash changes, it goes through review again.
3. **Full state-transition matrix.** Every process step × ten event types
   (start, stop, pause, resume, E-stop, reset, timeout, NG, manual request,
   power recovery) must be filled in. Empty cells fail the audit.
4. **Skeleton generation.** The state machine skeleton is generated from the
   matrix, so the code cannot silently disagree with the design table.
5. **Static audit.** 76 rules check things like single-writer step registers,
   latched late events, same-scan priority, manual-action gating and
   sensor stuck-on detection.
6. **Closed-loop simulation.** Simulation cases are generated from the matrix
   and run against a device model — not against a hand-written mirror of the
   program, so the test cannot just agree with itself.
7. **Independent review.** A second model reviews the result; blockers are
   fixed and distilled back into templates, audit rules or simulation cases.

## Blind tests

The agent is evaluated on machine types it has never seen, scored on
first-version quality, blocker count, elapsed time and model quota used —
not on the polished score after repair rounds.

| # | Machine type | Notes |
|---|--------------|-------|
| 1 | Dual-station servo press | First blind test, drove the first rule pack |
| 2 | Automatic inspection & sorting line | Camera IO handshake, NG reject |
| 3 | Automatic labeling machine | |
| 4 | Filling & capping machine | True ST simulation replaced mirror tests |
| 5 | Carton sealing & packing machine | |
| 6 | Automatic screw-locking machine | |
| 7 | Automatic dispensing machine | Drove the full-matrix redesign |
| 8 | Airtightness (leak) tester | Blockers dropped from 7 to 4 |
| 9 | Laser marking machine | Drove hard review-round limits |
| 10 | Ultrasonic welding machine | Deep-think + sub-agent cluster variant |
| 11 | Heat-seal packaging machine | Single-model variant, A/B comparison |

Honest status: final versions deliver and compile, but first versions still
miss concurrent timing combinations (same-scan priority, latched late NG
events, pause/resume edge cases, manual release-restart locks). That gap is
exactly what I am working on — and where I want better models in the loop.

## Why Grok

I am evaluating Grok Build as the coding agent for state-machine generation,
Grok Bot for long-running review and regression tasks, and the Grok API for
structured specification checks. In return I can provide concrete,
reproducible feedback on long-context code generation, tool use, and
reasoning about concurrent timing logic in industrial control code.

## What is not published here

This repository documents the system and its evaluation method. Customer
projects, customer names, production parameters, core audit rules and
generated machine programs are not published here.

## Contact

- X: [@Xujikeen](https://x.com/Xujikeen)
