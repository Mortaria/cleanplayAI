# Contributing to CleanPlayAI

First of all: thank you for being interested in this project.

## Philosophy

CleanPlayAI is intentionally built as a **deliberate monolith**. This is not laziness — it is a conscious creative and technical decision (see [docs/decisions/001-monolithic-architecture.md](docs/decisions/001-monolithic-architecture.md)).

We optimize for:
- Speed of iteration
- Narrative and mechanical cohesion
- Low barrier to understanding the entire system
- Educational clarity

## How to Contribute

### Small Improvements / Bug Fixes
- Feel free to open issues or pull requests for:
  - Balancing issues in the three games
  - UI/UX polish
  - Educational content improvements
  - Bug fixes
  - New rare items, scents, or lore that fit the world

### Large Changes
Because of the monolith nature, large changes can have wide ripple effects.

**Please open an issue first** before doing major work. Describe:
- What you're trying to achieve
- Why it needs to be done in the monolith (or if you're proposing extracting something)
- How it serves the educational + gambling + real-world play-to-earn vision

### Style Guidelines

- Keep the "stupid simple on the surface" principle
- New systems should feel like they belong in the same universe as the Red Glitch Saint, Hydrasyntheticmorphism, and the three games
- When adding gambling mechanics, always consider the educational angle
- Prefer clarity over cleverness in the code (the file is already large)

## Commit Messages

We use conventional commits where possible:
- `feat:` new feature or game mechanic
- `fix:` bug fix
- `docs:` documentation only
- `refactor:` code change that neither fixes a bug nor adds a feature
- `chore:` maintenance

Example: `feat: add bankroll management feedback to Risk Ladder`

## Questions?

Open an issue with the `question` label. We're happy to talk through ideas.

---

This project is weird on purpose. We like weird.
