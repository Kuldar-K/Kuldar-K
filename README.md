# Kuldar-K

Static, single-page browser tools (plus one Python CLI) for numerical work that normally gets shipped to a server: tax ledgers, poker hand-history analysis, an ICM push/fold solver, and provably-fair bet-archive verification.

Every repository is MIT-licensed, has zero runtime dependencies, and has no build step. The browser tools make no network requests at runtime: the page is a flat folder of HTML, CSS and vanilla JS, the same directory can be served from any static host, and the whole computation happens in the tab.

## Tools

| Project | What it does | Live | Source |
| --- | --- | --- | --- |
| **Casino Tax Ledger** | Stake / Stake.us bet archives, Rainbet and sportsbook CSV exports → IRS-style win/loss statement, 2026 90% gambling-loss cap and standard-deduction comparison, Koinly-ready CSV | [cryptogambling.best/tools/casino-tax-ledger](https://cryptogambling.best/tools/casino-tax-ledger/) | [casino-tax-ledger](https://github.com/Kuldar-K/casino-tax-ledger) |
| **Prediction Market Tax Ledger** | Kalshi, Polymarket, PredictIt, Robinhood and ForecastEx exports → FIFO / LIFO / HIFO cost basis, 1099 reconciliation, capital vs Section 1256 60/40 vs gambling comparison, Form 8949 / 6781 exports | [cryptogambling.best/tools/prediction-market-tax-ledger](https://cryptogambling.best/tools/prediction-market-tax-ledger/) | [prediction-market-tax-ledger](https://github.com/Kuldar-K/prediction-market-tax-ledger) |
| **Poker Hand History Analyzer** | PokerStars, GGPoker, ACR/WPN, CoinPoker and PokerNow hand histories → local hand database and post-session leak analysis (not a live HUD) | [cryptogambling.best/tools/poker-hand-history-analyzer](https://cryptogambling.best/tools/poker-hand-history-analyzer/) | [poker-hand-history-analyzer](https://github.com/Kuldar-K/poker-hand-history-analyzer) |
| **ICM Preflop Solver & MTT Hand Review** | Exact Malmuth-Harville ICM, Bubble Factor matrix, Nash push/fold for 2–9 players with node locking, 169×169 preflop equity table, batch MTT hand grading | [cryptogambling.best/tools/icm-preflop-solver](https://cryptogambling.best/tools/icm-preflop-solver/) | [icm-preflop-solver](https://github.com/Kuldar-K/icm-preflop-solver) |
| **Provably Fair Archive Auditor** | Recompute every HMAC-SHA256 outcome and payout in Stake Originals, BC.Game crash chains and generic CSV/JSON archives; chi-square, KS, runs, autocorrelation and RTP Z-score; audit certificate export | [cryptogambling.best/tools/provably-fair-archive-auditor](https://cryptogambling.best/tools/provably-fair-archive-auditor/) | [provably-fair-archive-auditor](https://github.com/Kuldar-K/provably-fair-archive-auditor) |
| **provably-fair-verifier** (Python CLI) | Zero-dependency Python 3 CLI that verifies provably fair dice / crash / limbo sessions from the server seed, client seed and nonce, and runs a chi-squared uniformity test on dice rolls | [cryptogambling.best/tools/provably-fair-verifier](https://cryptogambling.best/tools/provably-fair-verifier/) | [provably-fair-verifier](https://github.com/Kuldar-K/provably-fair-verifier) |

## Shared architecture

The five browser tools follow the same deployment contract, enforced by their test suites:

- **One flat static bundle, no build step.** No bundler, no transpiler, no npm install. `python -m http.server` (or any static host) serves `dist/` as-is.
- **`connect-src 'none'`.** Every page ships a Content-Security-Policy that forbids outbound connections, alongside `worker-src 'self'`, `object-src 'none'`, `frame-src 'none'` and `form-action 'none'`.
- **Network guard before application code.** An inline script wraps `fetch`, `XMLHttpRequest`, `navigator.sendBeacon`, `WebSocket` and `EventSource`, counts calls and bytes, and renders the counter in the header. The expected value is 0 calls, 0 bytes.
- **Web Workers.** Parsing, crypto, solver iterations, statistics and export serialisation run off the main thread. Workers load only local files via `importScripts`.
- **IndexedDB for persistence.** Optional auto-save of the last session, with restore on reload and a two-step wipe; raw server seeds are kept out of every export.
- **Pure SVG charts.** No canvas library, no chart library, no external fonts or icons.
- **Zero dependencies.** No runtime packages, no CDNs, no analytics, no third-party scripts in any `dist/` folder.
- **Scoped CSS and prefixed ids.** Every selector is anchored under a root class and every id carries a tool prefix (`pfa-`, `icm-`, …) so a bundle can be embedded in an existing page without collisions.
- **MIT license** in every repository.

## Tests

Each repository ships a zero-dependency Node test suite and, where relevant, a benchmark:

| Project | Command | Suite |
| --- | --- | --- |
| Casino Tax Ledger | `npm test` | 208 assertions |
| Prediction Market Tax Ledger | `node test/run-all.mjs` | 87 tests, 6 files |
| Poker Hand History Analyzer | `npm test` | 90 tests, 6 files |
| ICM Preflop Solver | `node test/run-all.mjs` | 74 assertions, 6 files |
| Provably Fair Archive Auditor | `node test/run-all.mjs` | 114 tests, 7 files |

Selected measured numbers are in the individual READMEs: 100,000 mixed provably-fair bets audited in ~1.3 s in Node (≈76k bets/s, pure-JS HMAC-SHA256 at ≈480k ops/s); 9-max exact Malmuth-Harville equity in 0.057 ms per call; 9-max final-table ICM Nash solve in ≈65 ms; 169×169 equity sweep in 0.16 ms.

## Scope and limits

- The tax tools are informational reconciliation tools, not tax or legal advice. IRS treatment of event contracts is unsettled.
- The poker tools are post-session study tools. They do not read a poker client and must not be used as real-time assistance at a table.
- Statistical tests are evidence, not proof: a fair RNG fails a 5% test roughly 1 time in 20. The auditor reports p-values and exact cryptographic mismatches rather than verdicts of misconduct.

## License

MIT © Kuldar-K. See `LICENSE` in each repository.
