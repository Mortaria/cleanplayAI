# CleanPlayAI

> A deliberate, messy, single-file SwiftUI monolith exploring real-world labor, gambling psychology, and education.

[![Swift](https://img.shields.io/badge/Swift-5.9+-orange.svg)](https://swift.org)
[![Platform](https://img.shields.io/badge/platform-iOS%2017%2B-blue.svg)](https://developer.apple.com/ios/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-active%20experiment-critical.svg)](#)

**CleanPlayAI** is a play-to-earn system where the primary way to earn is by cleaning real streets in Los Angeles, documented with video proof. That money can then be risked in three sophisticated, educational games inside The Hydra Grand.

The entire application exists in **one Swift file**.

## Why This Exists

Most play-to-earn projects are extractive.  
Most gambling products are predatory.  
Most educational games are boring.

We are trying to build something that is honest about all three.

## Core Loop

```
Real Streets → Video Proof → Earned Capital → The Three Games → (Optional) Cash Out or Real Impact
```

## The Three Games

| Game              | Core Lesson                        | Style                  | Status     |
|-------------------|------------------------------------|------------------------|------------|
| **Risk Ladder**   | When to stop (negative EV)         | Push-your-luck         | Playable   |
| **Rarity Bazaar** | Market psychology & winner's curse | Auction / Trading      | In Design  |
| **The Long Con**  | Compounding vs short-term thinking | Multi-round strategy   | In Design  |

All games are free. You may only bet money you have earned from documented real-world cleaning (or future real deposits, with heavy friction and disclaimers).

## Architecture

This project is a **deliberate monolith**.

See the full rationale and trade-off analysis:

- [ADR-001: Monolithic Architecture](docs/decisions/001-monolithic-architecture.md)
- [Philosophy](docs/PHILOSOPHY.md)

We believe that for this specific creative + educational goal, forcing the entire system to live in one file produces better results than traditional modular architecture.

## Project Structure

```
.
├── CleanPlayAI.swift          # The entire application (the monolith)
├── docs/
│   ├── PHILOSOPHY.md
│   └── decisions/
│       └── 001-monolithic-architecture.md
├── tools/                     # Analysis & quant tooling (future)
├── archive/                   # Historical versions
└── README.md
```

## Getting Started

See the [How to Run](#how-to-run) section in the full documentation (or just open the `.swift` file in Xcode or Swift Playgrounds).

**Recommended experience:** Physical iPhone 17 Pro or newer running the latest iOS.

## Current Status

This is an active, evolving experiment.

The highest priority right now is making the three games genuinely fun while remaining educationally honest.

## Contributing

We welcome contributions, but please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

Because of the monolith, large changes require discussion.

## License

MIT — do what you want with it.

---

**Built with excessive ambition and insufficient files.**

The Red Saint is always watching.
