# What developers tell their AI coding agents

A study of 1,126 `CLAUDE.md` and `AGENTS.md` files, the instruction files developers write for AI coding agents, sampled from public GitHub repos.

### [▶ Read the findings](https://arnavbatra.com/research/claude-md-study)

![Two grids of 100 file icons. 74% of files tell AI agents "never" or "don't"; 61% say "always" or "must".](figures/summary.svg)

By Arnav Batra, mentored by Prof. Kaiser Pister (University of Wisconsin–Madison).

## Key findings

- **"Don't" beats "do".** There are 2.3 "never" or "don't" lines for every "always" or "must" line. The most common are don't add, don't use and don't commit.
- **They're short.** The typical file has about 600 words and 8 headings, and only 6% of its lines are code.
- **Four topics lead.** Code layout (59% of files), commands to build and run (58%), code style (48%) and rules (44%).
- **One in five starts from a template.** 20% still contain the opening line that Claude Code's `/init` command writes.

![Bar charts of the verbs that follow "never" or "don't" and "always" or "must"](figures/instructions.png)

All the numbers are in [`key_findings.csv`](results/key_findings.csv), with 95% confidence intervals for the percentages. More charts are in [`figures/`](figures/).

## How it works

```mermaid
flowchart LR
    A["GitHub code search<br>23 file-size groups"] --> B["1,250 sampled"]
    B --> C["1,246 unique repos"]
    C --> D["Clean: follow pointers,<br>strip secrets, remove<br>non-English and duplicates"]
    D --> E["1,126 files analyzed"]
```

| Notebook | What it does |
|---|---|
| [`01_scrape`](01_scrape.ipynb) | Samples repos and downloads their instruction files |
| [`02_clean`](02_clean.ipynb) | Turns each repo into one clean text |
| [`03_descriptive`](03_descriptive.ipynb) | Measures length, structure, topics, tools and tone |

Built with Python, pandas, Jupyter, matplotlib and seaborn.

## Hard problems

- **GitHub search stops at 1,000 results.** There are roughly 643,000 matching files of each type. I split the search into 23 file-size groups and sampled each in proportion to its size, so long and short files appear as often as they do on GitHub.
- **Some files only point to another file.** About 8% of repos have a `CLAUDE.md` that just says "see `AGENTS.md`". Those are followed to the real text, so each repo counts once.
- **People commit secrets by accident.** Known key formats are removed before analysis. Two were found.
- **Keyword rules can be wrong.** "Context menu" isn't project context. I checked what each topic rule matched and tightened the rules twice.

## Limits

This describes what people write, not what works. The files are in English, come from public repos and were collected on November 10, 2026. Most repos are small: the median has 0 stars. Every decision and known bias is in [DATA_NOTES.md](DATA_NOTES.md).

## Run it yourself

Needs Python 3.12 and a GitHub token.

```bash
pip install -r requirements.txt
echo "GITHUB_TOKEN=your_token" > .env
jupyter lab   # run 01, then 02, then 03
```

A new run collects today's files, so its numbers will differ. The collected files aren't included here, because they belong to their original repos.
