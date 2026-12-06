# Crash Game Probability Dataset

Exact probability tables for crash-style games and common slot mechanics, computed from the published formulas (not simulated estimates).

## Crash point distribution (99% RTP, edge_bp = 100)

- Instant crash (1.00x): 3.000%
- P(crash >= 2.00x): 48.500%
- P(crash >= 10x): 9.700%
- P(crash >= 100x): 0.970%
- P(crash >= 1000x): 0.097%
- Cap: 10000x

Formula: crash = max(1.00, (10000 - edge_bp) / 100 / (1 - X)), X uniform in [0,1) from a 52-bit HMAC integer.

## Slot reference RTP (demo configurations)

- 5x3, 20 lines: 97.98%
- 5x3, 243 ways: 98.00%
- 5x3, 10 lines with expanding symbol free spins: 98.01%

Interactive tables and a free playable demo: https://crashfun.com

License: CC BY 4.0 — attribution: CrashFun (crashfun.com)
