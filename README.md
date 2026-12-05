# 4 December 2026 — The World in One Page

[![news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/sageceo/news-image-20261204-makefun/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/sageceo/news-image-20261204-makefun/reward.svg)](https://make.fun/bounty/news-image-20261204)

A newspaper front page summing up the world's news of
**Friday 4 December 2026** in a single image: an Oreshnik strike on
Ukraine and a day of mourning in Kyiv, a Ukrainian strike that blacks
out Belgorod, an SAS hero's Victoria Cross, recounts in two New
Zealand seats that could flip a government, America's November jobs
report — payrolls down 6,000 against an 86,000 forecast, unemployment
at 4.0% — and a 41-move draw in Game 9 of the World Chess
Championship in Geneva, where Gukesh escaped after Sindarov missed
the win.

`main.py` draws the page with pure standard-library Python: an
embedded bitmap font sets every word, and the PNG is encoded by hand.
It reads nothing from the network and always writes the same bytes
for the same input.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Entry for the [make.fun bounty](https://make.fun/bounty/news-image-20261204)
"Sum up 4 December's world news in one image".
