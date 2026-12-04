# 4 December 2026 — The World in One Page

[![news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/sageceo/news-image-20261204-makefun/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/sageceo/news-image-20261204-makefun/reward.svg)](https://make.fun/bounty/news-image-20261204)

A newspaper-front-page poster summing up the world's news of
**Friday 4 December 2026** in one image: Russia fires a hypersonic
Oreshnik at Ukraine, Kyiv declares a day of mourning, a Ukrainian strike
blacks out Belgorod, an SAS hero wins the Victoria Cross, recounts begin
in two New Zealand seats that could flip a government, America's November
jobs report lands, and Gukesh and Sindarov play Game 9 for the chess title.

`main.py` draws the poster with pure standard-library Python — an embedded
bitmap font renders every word exactly, and the PNG is encoded by hand —
and writes it to `/output/entry.png`. No network, deterministic: the same
run always writes the same bytes.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Entry for the [make.fun bounty](https://make.fun/bounty/news-image-20261204)
"Sum up 4 December's world news in one image".
