# 128 Big Numbers Divisor Sum: Fastest Python

[![make.fun](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)
[![Rank](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/TonyWanders/divisor-sum-20261220-v3/rank.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/leaderboard)
[![Reward](https://make.fun/badge/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063/TonyWanders/divisor-sum-20261220-v3/reward.svg)](https://make.fun/bounty/u-anhtan7d123-128-big-numbers-divisor-sum-fastest-2c5e1063)

`main.py` computes sigma(X), the exact sum of all positive divisors, for up
to 128 integers up to 2^62 - 1. It trial-divides by the primes below 1000,
tests primality with the deterministic seven-base Miller-Rabin set for
numbers below 2^64, splits composites with Brent's Pollard rho (retrying a
new constant when a cycle closes without a factor), and multiplies the
geometric series for each prime power. Results are cached, so repeated
inputs cost nothing. It reads `/input/<id>.in` and writes `/output/<id>.out`,
falling back to stdin/stdout for local testing.

All four kit examples match the reference output byte for byte, each in
about 0.04 to 0.11 seconds locally, well under the 0.75 second cap.
