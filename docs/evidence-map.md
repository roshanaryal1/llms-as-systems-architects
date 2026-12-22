# Evidence map

Each table and figure in the [published paper](../paper/published.pdf), with the files behind it.
Commands run from the repository root with Python 3.10 or newer and no packages. The scripts
read committed files; none of them scores an answer again.

## Tables

| Table | Shows | Data | Script or record |
| --- | --- | --- | --- |
| 1 | 13 captures from 11 systems | `data/systems.csv`, `data/responses/` | Read directly |
| 2 | Options chosen per product axis | `data/decisions-matrix.csv` | `analysis/consensus/consensus-matrix.md`, `analysis/scripts/consensus_split.py` |
| 3 | The 19 flagged names and their verdicts | `analysis/verification/tool-model-register.md` | Web verification recorded in the register; `analysis/verification/archived-evidence.csv` |
| 4 | Defects that survive verification | `analysis/verification/tool-model-register.md` | Coded by hand from the register and the captures |
| 5 | Citations of the five responses that cite | Meta: `analysis/citation-audit/meta-llama-4-urls.csv`, `analysis/citation-audit/evidence.csv`. Others: `data/responses/claude-sonnet-5.md`, `data/responses/perplexity.md`, `data/responses/mistral-large-3.md`, `data/responses/gpt-5.md` | `analysis/citation-audit/tally.py` for the Meta row; the others were tabulated by hand from the captures |
| 6 | DeepSeek in three modes | `data/responses/deepseek-*.md`, `analysis/scoring/scores-adjudicated-2026-09-01.csv` | `analysis/deepseek-modes.md` |
| 7 | The four raters and their mean totals | `analysis/scoring/scores-*.csv` | `analysis/scripts/agreement.py`, `sensitivity.py` section D |
| 8 | Totals, thirds and range across raters | `analysis/scoring/scores-*.csv` | `analysis/scripts/sensitivity.py` section C |
| 9 | How the thirds move | `analysis/sensitivity/rater_exclusion.csv`, `dimension_sensitivity.csv` | `analysis/scripts/sensitivity.py` sections A and B |

## Figures

`make figures` writes the CSV files and draws all four.

| Figure | Shows | Data |
| --- | --- | --- |
| 1 | Rubric total per response | `analysis/sensitivity/thirds.csv` |
| 2 | Break-even memory reserve per design | `analysis/sensitivity/memory.csv` |
| 3 | Agreement per decision axis | Counts in `analysis/scripts/consensus_split.py`, taken from the consensus matrix |
| 4 | Agreement per rubric dimension | `analysis/sensitivity/bootstrap.csv` |

## Main numbers

Rerun on 22 December 2026; the output matched the article.

| Claim in the abstract | Command | Output |
| --- | --- | --- |
| Median agreement 10 against 5 of 10 | `python3 analysis/scripts/consensus_split.py` | structural 10.0, product 5 |
| 13 of 86 traceable references were primary | `python3 analysis/citation-audit/tally.py` | `primary: 13`, 86 resolving |
| Four raters, 13 responses, 9 dimensions | `python3 analysis/scripts/agreement.py` | 117 ratings each |
| 19 flagged names, all real | Read `analysis/verification/tool-model-register.md` | A record of checks, not a computed value |

## What a script cannot confirm

- The 39-axis coding, the author-derived score set and the web verdicts are human or LLM-assisted
  judgements. The files show each one, so it can be disputed.
- Web pages change. The verdicts hold for the dates recorded with them.

## Superseded notes

These files are inputs to the hash-checked audit, so their wording is kept as it was. Where they
differ from the article, the article is right.

| File | Says | Replaced by |
| --- | --- | --- |
| `analysis/consensus/README.md`, `data/responses/README.md` | About 60% of the `meta-llama-4` references are junk | The capture-day audit of 23 November 2026: of 86 traceable references, 2 did not support their claim and 13 were primary sources |
| `analysis/README.md` | 14 "fabrication" flags | 19 names, all real (Table 3) |
