# ADR-001: Deliberate Monolithic Architecture

**Status:** Accepted  
**Date:** 2026-06-01  
**Deciders:** Core Team (1 person with extremely high conviction)

## Context

We are building CleanPlayAI — a play-to-earn, educational gambling platform centered on real-world trash collection in Los Angeles, combined with deep in-game economies and three sophisticated games.

The primary constraints and goals are:
- Extremely low barrier to entry for new contributors and players (one file = instant understanding)
- Maximum creative velocity and iteration speed
- Strong narrative and aesthetic cohesion across all systems
- Educational clarity (the entire system must be grokkable)

## Decision

We will maintain the core application as a **single Swift file** (`CleanPlayAI.swift`).

This is not a lack of discipline. It is an intentional architectural choice.

## Rationale

### Positive Consequences
- **Zero cognitive overhead** when onboarding (no package managers, no module boundaries to learn)
- Extremely fast global refactoring and feature integration
- Forces ruthless simplicity and cohesion in design
- The "messy monolith" itself becomes part of the artistic statement
- Perfect for a project where lore, mechanics, and aesthetics must evolve together

### Negative Consequences (and Mitigations)
- File becomes very large → Mitigated by excellent organization via MARK comments and clear sectioning
- Harder to parallelize work → Accepted trade-off (this is currently a solo/high-conviction project)
- Risk of merge conflicts → Mitigated by strong ownership and small, frequent commits
- Testing surface area → We accept that full automated testing is secondary to rapid creative iteration for now

## Alternatives Considered

1. **Traditional multi-module SPM package** — Rejected. Too much ceremony for current goals.
2. **Clean Architecture with many files** — Rejected. Would slow down the rate of world-building.
3. **Hybrid (monolith + extracted core)** — Possible future evolution, but not today.

## When We Will Reconsider

We will move away from the monolith when one of these becomes true:
- We have multiple active full-time contributors who are blocked by file size
- We need to ship production iOS + potential backend + analysis tooling simultaneously
- The educational value of the monolith itself decreases

Until then, the monolith is a feature, not a bug.

## Notes

This decision is heavily inspired by projects like:
- SQLite (single-file C amalgamation)
- Some of the most successful single-file research codebases in quant finance
- Certain legendary game jams and creative coding projects

The monolith forces us to keep the entire system in our heads. For this particular project, that constraint is valuable.
