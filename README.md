# AMLR AI benchmark

A dated test of general AI models on the EU Anti-Money Laundering Regulation, run by
[Keltes](https://keltes.com) on 21 November 2026.

Twenty questions a compliance officer asks in a gap analysis, each for a named kind of firm: eight on the
AMLR, eight on AMLA's final draft regulatory technical standards of 30 September 2026, four on what changed
from the third to the fourth anti-money-laundering directive. Each model answered once, from memory, without
web search.

**The best model got 4 of 20 fully right.** On the eight questions on AMLA's draft standards, no model got
one fully right.

- The study: https://kristofgbs.github.io/amlr-ai-benchmark/
- The questions and every verdict: https://kristofgbs.github.io/amlr-ai-benchmark/questions.html
- The data: [`data/benchmark.json`](data/benchmark.json) and
  [`data/benchmark.csv`](data/benchmark.csv)

## What is here

| Path | What it is |
| --- | --- |
| `data/benchmark.json` | The study, the models' totals and blocks, every question with its source and each model's verdict, the first (Luxembourg) test, and the limits |
| `data/benchmark.csv` | One row a question and a model |
| `docs/` | The static site GitHub Pages serves |
| `CITATION.cff` | How to cite it |

## What it is not

Not legal advice. Not a test of models with retrieval or with the text in front of them: each answered from
memory, once, and a second run may give other answers. The models' training ends before AMLA's final reports
of 30 September 2026, which the test says on every question of that block.

Keltes builds a rules engine that answers from the regulation's own words; its result on the same questions
stands on [the test's own page](https://keltes.com/ai-test/), and the study is written so that it can be read
without it.

## Licence

The data is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution:
"Keltes, AMLR AI benchmark, 21 November 2026".
