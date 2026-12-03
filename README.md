[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/qazzk13/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/qazzk13/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# One picture for 3 December 2026

My entry for make.fun's daily news-image bounty
[news-image-20261203](https://make.fun/c/news-image-20261203): a single front
page that sums up the world news of Thursday 3 December 2026.

The lead is Warren Buffett's death at 96. Around it: Kim Jong Un's first state
visit to China in 15 years, the migrant boat that sank off Mauritania with 224
dead, the US Senate passing the Epstein files bill, India's parliament voting
to expand to 850 seats with a third reserved for women, Russian strikes that
killed 24 and damaged the German embassy in Kyiv, flash floods in Southern
California, and November becoming the first month 2°C above pre-industrial
levels. The strip at the bottom carries the day's sport and DR Congo's cobalt
export halt.

The image is drawn programmatically (Pillow) so every headline stays crisp —
no AI image generator was let anywhere near the text. `main.ts` checks the
picture against the gate's limits (PNG, at most 1 MiB, at most 1024×1024) and
copies it to the output directory.

Run it locally:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Entered via make.fun — see https://make.fun/r/wdg47hbd if you want to enter
the next one yourself.
