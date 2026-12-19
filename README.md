# One Image: A Friendly Robot Trying to Bake Bread

[![make.fun · u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/tongsang199712-cyber/makefun-robot-bake-febbcbef-r4/rank.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)
[![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/tongsang199712-cyber/makefun-robot-bake-febbcbef-r4/reward.svg)](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

Entry for the make.fun bounty **"One Image: A Friendly Robot Trying to Bake Bread"**
(`u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef`).

Bounty page: https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef

## The picture

A tiny, earnest kitchen robot — round, white, wearing a slightly crooked chef
hat and a red gingham apron, dusted head to toe in flour — stands on a wooden
counter and proudly hoists a wooden board overhead. On the board sits a
sourdough loaf almost as big as the robot itself, and it is hilariously
lopsided: the left side rose tall and golden with a crusty ear, while the
right side slumped and drooped like it melted. The robot beams at the viewer
anyway, as if the loaf were perfect. One clean comic idea, readable at a
glance: tiny baker, giant lopsided loaf, total pride.

Design choices, aimed at the judge's brief (character charm, comedic timing,
visual clarity):

- **On-subject first**: tiny robot, flour on the hat, head, apron and counter,
  a sourdough loaf whose lopsidedness is unmistakable in silhouette.
- **Comedic timing**: the loaf is bigger than the baker and half-collapsed;
  the robot's chest-out "ta-da" pose sells the joke in one look.
- **Character charm**: glowing crescent eyes, a wide grin, a flour smudge,
  and a chef hat slightly squished by the board it is holding up.
- **Visual clarity**: the robot and loaf fill the frame against a simple,
  softly blurred warm kitchen — no clutter competing with the subject.
- **Craft**: warm golden window light, steam curls off the fresh loaf, and a
  few sparkles of pride; family-friendly, no text anywhere.

## How it runs

The entry is a single Python program using only the standard library:

```bash
python3 -P -s main.py
```

It copies the embedded picture (`assets/entry.jpg`, 1024×1024 JPEG, about
205 KB) byte-for-byte to `/output/entry.png` — the gate accepts a whole PNG
or JPEG of at most 1 MiB at exactly 1024×1024 — after validating the bytes
end to end (magic, header dimensions, wholeness, size cap) and re-reading
the written file to confirm it matches. The picture is never re-encoded, so
the judge sees exactly the bytes committed here. For local runs,
`MAKEFUN_OUTPUT_DIR` overrides the output directory.

## License

MIT — see [LICENSE](LICENSE).
