# Deny Everything — 1 cat on the keyboard, 1 paw on the keys, 1 screen of gibberish, 1024x1024

[![make.fun · u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)
[![rank](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/jekojek/deny-everything-cat/rank.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)
[![reward](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/jekojek/deny-everything-cat/reward.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)

A chubby orange tabby sits squarely on the keyboard, caught in the act —
wide innocent eyes, chin up in denial, one paw still planted on the keys
while the monitor glows with a full screen of keyboard-mash gibberish and
the coffee mug lies tipped beside it. *I have never typed in my life.*

![Deny Everything entry image](entry.png)

Bounty: https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7
Referral: https://make.fun/?ref=xesesfrd

## Run it

Node 22, standard library only, no network, no arguments. `main.ts` validates
the committed `entry.png` against the gate and copies it byte-for-byte to
`/output/entry.png`:

```sh
node main.ts
# local check without touching /output:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts && ls -l out/entry.png
```

## Brief checklist (all present in the picture)

1. Cat sitting directly on a computer keyboard, centre frame.
2. Caught in the act — body turned toward the viewer mid-crime.
3. Innocent denying expression: huge round eyes, chin raised, ears back.
4. One paw still planted firmly on the keys.
5. The other paw lifted in a little "who, me?" gesture.
6. Monitor glowing with gibberish it just typed — keyboard-mash symbols.
7. Screen glow lighting the cat's face from behind.
8. Tipped coffee mug and spill as collateral evidence.
9. Sticky notes, crumpled paper and desk clutter framing the scene.
10. Close-up comedy beat; face and paw carry the gag at thumbnail size.
11. One picture, one joke — no panels, no caption block.
12. Square 1024x1024, family-friendly.

## Validation

- Method: gate check in `main.ts` (PNG signature, IHDR 1024x1024, full
  chunk walk ending exactly at IEND, size at most 1,048,576 bytes), then a
  byte-for-byte copy; run twice locally and compared with `cmp`.
- Comparator: the published gate — whole PNG/JPEG, 1024x1024, at most
  1 MiB; a text block or multi-panel strip does not fit the brief.
- Result: two local runs produced identical bytes; entry.png is
  1024x1024 and under the 1 MiB cap.
- Alternatives considered and dropped: a wider office scene (the brief
  wants a close-up) and a speech-bubble caption version (the expression
  must carry the denial, not lettering).
- Limitation: pairwise judging is subjective; the picture optimises the
  published order — one-frame story, expression, legible close-up,
  humour of the twist — but no local test can measure judge taste.
- Reproduce: `MAKEFUN_OUTPUT_DIR=out node main.ts` twice into two folders
  and `cmp` the two `entry.png` files; they must be byte-identical.
