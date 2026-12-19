---
format: https://specscore.org/features-index-specification
---

# Features

Feature specifications for this project.

## Index

| Feature | Status | Description |
|---------|--------|-------------|
| [Telegram Rock-Paper-Scissors bot (vs AI/Random, running score)](telegram-rps-bot/README.md) | Draft | Play **Rock-Paper-Scissors** against a built-in opponent — a **pattern-predicting AI** or **Random** — inside a Telegram chat, keeping a **running win–draw–loss score**. The whole game state (opponent mode, score, and the human's per-move counts for the AI) travels in the button **callback data**, so there is no server-side storage. This is the second game in SneatBot's `/games` (after [Reversi](https://github.com/sneat-games/reversi/blob/main/spec/features/telegram-reversi-bot/README.md)), built to the same pattern: a framework-light play layer (`rpsplay`) driven by any Sneat bot. |

## Open Questions

None at this time.

---
*This document follows the https://specscore.org/features-index-specification*
