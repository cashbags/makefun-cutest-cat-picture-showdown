# Peekaboo in the box: a round ginger kitten bleps, daisy crown on, hugging a smiling plush fish

[![u-mfnakmal-cutest-cat-picture-showdown-f9f5e429](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?ref=qrg7fvky)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/cashbags/makefun-cutest-cat-picture-showdown/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/cashbags/makefun-cutest-cat-picture-showdown/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

**A round ginger kitten peeks out of a plain cardboard box, mid-blep,
a tiny daisy crown on its head, hugging a smiling plush fish tight.**

One AI-generated picture, judged two at a time by a model that weighs
cuteness at a glance, a clear idea in the frame, craft in light and
colour, and freshness. The kitten fills the frame; the box is only the
cradle it popped out of, and the plush fish is the friend it refuses
to put down.

## The entry

- `entry.png` — the picture, 1024&times;1024, 430,337 bytes (gate limit
  1,048,576). AI-generated for this competition: one ginger kitten,
  tongue tip out, daisy crown, smiling plush fish, cardboard box,
  warm golden light on a soft cream background, no text, no clutter.
- `main.ts` — copies the shipped `entry.png` to `/output` after checking
  the PNG signature, the 1024&times;1024 size and the 1&nbsp;MiB limit.
  Standard library only, no network, deterministic: two runs write the
  same bytes.
- `DESIGN.md` — why this frame, against each point of the judge's brief.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png — byte-identical on every run
```

## Competition

- [Cutest Cat Picture Showdown](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
  — $2, one paid place, entry free. Deadline 1 December 2026 12:10 UTC
  (19:10 WIB). Blind rounds; the judge compares pictures two at a time.

Built for [make.fun](https://make.fun/?ref=qrg7fvky) —
competition [`u-mfnakmal-cutest-cat-picture-showdown-f9f5e429`](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?ref=qrg7fvky).
