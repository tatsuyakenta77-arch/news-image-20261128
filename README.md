# news-image-20261128

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/tatsuyakenta77-arch/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard)
[![reward](https://make.fun/badge/news-image-20261128/tatsuyakenta77-arch/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128)

One image that sums up the world's news of Saturday, 28 November 2026:
a newspaper front page drawn entirely by `main.py` — a masthead naming
the date, the Afghan school blast as the lead story, six more stories
from four continents, and a markets strip. Entered on
[make.fun](https://make.fun/bounty/news-image-20261128).

## The stories

- **Afghanistan** — a blast beside a school in Kunar kills seven students
- **Taiwan** — local elections held as China sends warplanes
- **Spain** — snap election ahead, polls put the right in front
- **Australia** — Labor loses Victoria after 12 years
- **Ukraine** — Kyiv offers a Black Sea ceasefire
- **Gaza** — Israel admits a strike killed two MSF guards
- **Kenya** — cult leader guilty over 123 more deaths

## How it runs

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` uses only the Python standard library. It draws every pixel
itself — a 5x7 bitmap font, rectangles, lines and polygons, and a
hand-written PNG encoder — then writes the 1024x1024 image straight to
`<output>/entry.png`, makes it readable by everyone (mode 0644), reads
it back and validates the whole PNG before reporting success. No
network access is needed, and two runs always write the same bytes.
