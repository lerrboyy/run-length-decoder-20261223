# Fastest Run-Length Decoder in Python 3.13

[![make.fun competition](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8)
[![make.fun rank](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/lerrboyy/run-length-decoder-20261223/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard)
[![make.fun reward](https://make.fun/badge/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/lerrboyy/run-length-decoder-20261223/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-run-length-decoder-in-python-3-046114c8/leaderboard)

Decodes one run-length encoded line (letter+count pairs, e.g. `a3b2c1` ->
`aaabbc`) with as little CPU time as possible. `main.py` reads the single
`.in` file from `MAKEFUN_INPUT_DIR` (default `/input`) and writes the
decoded letters plus one LF to `MAKEFUN_OUTPUT_DIR` (default `/output`)
under the same id with a `.out` suffix. Python 3.13 standard library only;
the only import is `os`.

## How it is fast

Everything heavy stays in C-level bytes operations:

- One `bytes.translate` deletes the digits and the trailing LF, leaving
  the letters in order.
- Another `translate` turns the letters into spaces, so `split()` yields
  the count strings.
- A small dict caches the int value of every one- and two-digit count, so
  the common case never calls `int()`; rarer longer counts fall back to
  `int()`.
- Runs shorter than 65 letters are precomputed per letter, so the common
  case is two table lookups and no multiplication; longer runs repeat a
  one-byte `bytes` object.
- All runs are joined in a single C-level `join`, with the trailing LF
  appended as the last piece so the answer is never copied twice.

Variants benchmarked on the public examples and on synthetic lines shaped
like the hidden tests (mostly ones, one digit, two digits, long tail,
repeated letters, few letters, zeros, stretches): starmap/mul, list
comprehension with `int()`, cached counts, precomputed runs, and a byte
loop. The cached-count + precomputed-run design was fastest on every
shape — about 2x the plain split-and-`int()` method on the full-size
example (100,000 pairs, 1,000,000 letters).

## License

MIT — see [LICENSE](LICENSE).
