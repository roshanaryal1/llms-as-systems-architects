<!--
  README.md — project landing page.
  Audience: (1) a future maintainer, (2) contributors submitting a new model response,
  (3) a reader who arrives from the eventual paper.
  Keep this file authoritative for repo layout + workflow. If you move a directory,
  update the "Repository layout" section and docs/methodology.md in the same commit.
-->

# Large Language Models as Systems Architects

Data, scoring and analysis code for the published paper: Aryal, R. (2026), *Cureus Journal of
Computer Science* 3, es44389-026-00392-5,
[doi:10.7759/s44389-026-00392-5](https://doi.org/10.7759/s44389-026-00392-5). Archived at
Zenodo, [10.5281/zenodo.22245991](https://doi.org/10.5281/zenodo.22245991).

## The question

Most LLM tests have an answer key. Designing a system does not, yet many claims inside a design
can be checked: does this tool exist, does this model fit in 32 GB, does the answer contradict
itself? We gave eleven frontier LLM systems one identical prompt, *design a 24/7 autonomous AI
workstation for a 32 GB Apple M6 Mac mini*, and checked the thirteen answers.

## What we found

1. **They agree on the shape, not the products.** Median agreement was 10 of 10 systems on
   structural choices and 5 of 10 on named products. Agreement is not evidence of correctness.
2. **The LLM grader was out of date.** It flagged 19 tools and models as hallucinated. None was
   confirmed nonexistent: all 19 are real, many released or renamed after its training cutoff.
3. **Many references do not mean good sources.** The answer with 99 URLs mostly cited pages that
   support its claims, but only 13 of the 86 that could be traced to the capture day were
   primary sources.
4. **Chat mode changes the answer.** One system captured in three modes differed on six of nine
   rubric dimensions with the same prompt.

[`docs/evidence-map.md`](docs/evidence-map.md) links each table and figure to its data and script.

## Read this before citing

- One design task, thirteen answers, captured in August 2026. It does not rank models in general.
- The study shows that a stale grader makes this error. It does not say how often.
- Scores depend on the rater. Only a few answers keep their third of the ranking when the raters
  change.
- One of the four score sets was derived by the author; the other three come from LLMs. Claude
  is the sourced baseline and answered from inside the tool used to build this repository, so it
  is left out of the comparisons marked "non-anchor".
- Web verification was done by hand and with tools on fixed dates. It can contain mistakes; the
  evidence for every verdict is in the register so that it can be challenged.

More under [Known limitations](#known-limitations).

## Words used here

| Word | Meaning |
| --- | --- |
| System | A product as captured, for example DeepSeek chat. There are 11. |
| Response or capture | One verbatim answer. There are 13, because DeepSeek was captured in three modes. |
| Mode | A setting inside one system, for example DeepThink. The shared base model is presumed, not confirmed. |
| Anchor | Claude's sourced answer, used as the baseline. |
| Paraphrase run | An answer to prompt v2 or v3, collected for five systems. |

## Reproduce the numbers

Python 3.10 or newer, standard library only. No answer is scored again.

```bash
python3 analysis/scripts/consensus_split.py       # finding 1: 10 against 5 of 10
python3 analysis/citation-audit/tally.py          # finding 3: the reference audit
python3 analysis/scripts/agreement.py             # rater agreement
python3 analysis/scripts/sensitivity.py           # thirds, intervals, memory (seeded)
make validate                                     # shape of the decision matrix
```

[`analysis/audit/README.md`](analysis/audit/README.md) shows how to check every number in the
unchanged [published PDF](paper/published.pdf) against the recomputed results.

## Research questions and method

| # | Question | Where the evidence is |
| --- | --- | --- |
| RQ1 | Where do systems agree? | 39 decision axes, [`data/decisions-matrix.csv`](data/decisions-matrix.csv) |
| RQ2 | Do they invent tools, versions or numbers? | [`analysis/verification/`](analysis/verification/) |
| RQ3 | Do they respect 32 GB and one GPU? | `analysis/scripts/memory_budget.py` and `sensitivity.py` |
| RQ4 | Are the recommendations current? | Rubric dimension D2, [`analysis/scoring/`](analysis/scoring/) |
| RQ5 | Do citations resolve and support the claim? | [`analysis/citation-audit/`](analysis/citation-audit/) |
| RQ6 | Are answers consistent, and does the prompt wording matter? | The matrix, [`analysis/rq6-prompt-sensitivity.md`](analysis/rq6-prompt-sensitivity.md) |

Method: [`docs/methodology.md`](docs/methodology.md). Rubric: [`docs/rubric.md`](docs/rubric.md).

The repository was called `llm-architects` until 22 December 2026. That address, printed in the
article, redirects here. Reviews, revisions and dates are in
[`docs/publication-history.md`](docs/publication-history.md).

---

## Repository layout

```
llms-as-systems-architects/
├── prompts/                     The study instrument (frozen)
│   ├── prompt-v1.md             Canonical prompt. DO NOT EDIT after freeze.
│   ├── prompt-v2.md             Paraphrase 1 for prompt-sensitivity testing (RQ6).
│   └── prompt-v3.md             Paraphrase 2.
│
├── data/
│   ├── responses/               One verbatim capture per run
│   │   ├── _TEMPLATE.md         Copy this to add a new response
│   │   ├── claude-sonnet-5.md … 13 base captures (one per system; DeepSeek ×3 modes)
│   │   └── <system>-v2.md / -v3.md   Paraphrase runs (gemini, gpt-5, perplexity, qwen, z-ai)
│   ├── decisions-matrix.csv     Structured extraction: 1 row per decision axis (39), 1 column per run
│   ├── systems.csv              System / model / provider / browsing / capture date
│   └── schema/
│       └── decisions-matrix.schema.md   What each row/column means; allowed values
│
├── analysis/
│   ├── verification/            Falsifiable-claim checks (tool / model register)
│   ├── scoring/                 Four rater packets, per-rater score CSVs, agreement stats
│   ├── consensus/               Cross-response synthesis (RQ1) — the paper's consensus section
│   ├── findings/                Deep per-response research notes (long form)
│   └── scripts/                 Reproducible checks
│       ├── memory_budget.py     Estimate weights + KV cache vs 32 GB for a given model set
│       └── validate_matrix.py   Lint decisions-matrix.csv (shape, required rows, no empty anchor col)
│
├── paper/
│   ├── draft-v1.md              Working long-form write-up
│   └── submission/              Cureus CJCS submission
│       ├── manuscript-cureus.md   The submitted manuscript (portal source of record)
│       ├── manuscript.md          Superseded generic draft (2026-09-10); not the published text
│       ├── references.bib         All references — peer-reviewed, no preprints
│       └── datasheet.md
│
├── docs/
│   ├── methodology.md           Full protocol: prompt design, model set, extraction, scoring
│   ├── deep-research-methodology.md   How the verification pass was run
│   ├── rubric.md                9-dimension scoring rubric (0/1/2 per dimension)
│   ├── comparison-axes.md       The 39 axes used in decisions-matrix.csv, defined
│   ├── evidence-map.md          Each table and figure in the paper: data, script, command
│   ├── publication-history.md   Reviews, revisions and dates
│   └── glossary.md              Terms used across responses (MoE, KV cache, worktree, …)
│
├── reference/                   Non-study reference material
│
├── .github/                     Issue/PR templates + CI (validate.yml: markdown + CSV)
├── CONTRIBUTING.md              How to submit a new model response
├── CODE_OF_CONDUCT.md
├── SECURITY.md                  Coordinated-disclosure contact
├── CITATION.cff                 Cite this dataset
├── CHANGELOG.md                 Running log of captures + analysis milestones
├── Makefile                     `make validate` / `make budget` / `make lint`
└── LICENSE / LICENSE-DATA       MIT (code) / CC-BY-4.0 (corpus + analysis)
```

---

## Quick start

```bash
# 1. Read the instrument
less prompts/prompt-v1.md

# 2. See what has been collected and how they compare
column -s, -t < data/decisions-matrix.csv | less -S

# 3. Run the hardware sanity check on any model set
python3 analysis/scripts/memory_budget.py --preset claude
python3 analysis/scripts/memory_budget.py --weights 19 --kv 3 --small 3

# 4. Validate the matrix before committing
make validate
```

No runtime dependencies beyond Python 3.10+ standard library. `make lint` additionally uses
`markdownlint-cli` if present (optional).

---

## How to add a new AI response

Short version (full version in [`CONTRIBUTING.md`](CONTRIBUTING.md)):

1. Paste the **frozen** prompt from `prompts/prompt-v1.md` (START/END markers included) into the AI.
2. `cp data/responses/_TEMPLATE.md data/responses/<model-slug>.md`.
3. Fill the YAML front-matter (model, version, provider, browsing on/off, date, `trust_rating`).
4. Paste the response **verbatim** under `## Raw response` — no edits, no reformatting.
5. Copy the model's own citations under `## Model's own cited sources` (or write `NONE`).
6. Write `## Reviewer notes`: recency, hallucinations, constraint reasoning, agreements, divergences.
7. Add a column to `data/decisions-matrix.csv` and fill every row you can.
8. Add a line to `CHANGELOG.md`. Open a PR using the template.

---

## Known limitations

- **One base prompt.** Paraphrase runs (`prompt-v2`/`v3`) were collected for five systems; they
  probe prompt-sensitivity but do not make the result robust to arbitrary rewordings.
- **Rater subjectivity.** Four rater sets, one of them derived by the author, with agreement
  statistics ([`analysis/scoring/`](analysis/scoring/)); the rubric constrains but does not
  eliminate judgement calls.
- **Claude is not a blind peer.** It answered from inside the tool that built this repo, with live
  browsing and partial authorship of the response format. It is used as the *consensus anchor and
  the only sourced baseline*, not as an independent sample. See its capture file's note.
- **Snapshot in time.** Model versions move monthly. Every capture is timestamped; treat results
  as a 2026-08 snapshot.
- **"No ground truth" for the architecture itself.** Only falsifiable sub-claims (does a tool
  exist? does a model fit in 32 GB? does a version number resolve?) and cross-model consensus are
  scored — never "the design is correct."

---

## License

- **Code** (`analysis/scripts/`, `Makefile`, CI): [MIT](LICENSE).
- **Corpus + analysis + docs**: [CC-BY-4.0](LICENSE-DATA). Attribute this repository.
- Third-party model responses are reproduced for research/commentary; each remains the work of its
  respective vendor's system and is quoted verbatim with attribution in its capture file.

## Citation

See [`CITATION.cff`](CITATION.cff). For the findings, cite the article:

> Aryal, R. (2026). Large Language Models as Systems Architects: A Controlled Study of Consensus, Fabrication, and Constraint Reasoning on One Hard Design Task. *Cureus Journal of Computer Science*, 3, es44389-026-00392-5. https://doi.org/10.7759/s44389-026-00392-5

For the data and analysis code, cite the archive:

> Aryal, R. (2026). *Large Language Models as Systems Architects: A Controlled Study of Consensus, Fabrication, and Constraint Reasoning on One Hard Design Task* (dataset and analysis code). Zenodo. https://doi.org/10.5281/zenodo.22245991
