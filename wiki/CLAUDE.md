# MultiSenseGolf Wiki — Schema

This wiki documents the MultiSenseGolf dataset (*Scientific Data* 2026,
doi:10.1038/s41597-026-08648-4; data: Harvard Dataverse
doi:10.7910/DVN/LCCLLW). It covers three things:
- what separates novice from professional golfers, in sensors and in video;
- how the data is ingested into clio-core with CAE;
- how ALCF models analyse it through clio-agent.

The pattern is [../llm-wiki.md](../llm-wiki.md), as in
[sub](https://github.com/hyoklee/sub). The LLM maintains every file under
`wiki/`. Raw sources are never modified: the Dataverse files, which are not
stored in git, and the prompts and dated reports in `../doc/`.

## Directory layout

```
wiki/
  CLAUDE.md              ← this file (schema)
  index.md               ← catalog of all wiki pages
  log.md                 ← append-only event log, newest first
  overview.md            ← high-level synthesis
  source-*.md            ← one page per raw source (paper, Dataverse, OMNI)
  concept-*.md           ← reusable concept pages
```

Long reports live in `../doc/`, with a `YYYYMMDD_` prefix. Code, OMNI files,
results and runs live in `../bench/golf/`, and PBS jobs in `../pbs/`.

## Page conventions

- GitHub-flavored markdown, linked with `[text](file.md)`.
- A source page lists: origin, size, structure, and the clio-core tags it
  becomes.
- A concept page lists: definition, numbers with their source, and related
  pages.
- Name the script and result file behind every number:
  - `../bench/golf/golf_truth.py` → `results/ranking.csv`,
    `results/ranking_complete.csv`, `results/timing_*.json`;
  - `../bench/golf/golf_video_ml.py` → `results/video_ranking.csv`,
    `results/video_ml.json`; the compute-node timings are in
    `results/video_perf.csv`.
- Say which ranking a number comes from: all swings, or complete recordings
  only. They differ.
- When a report is out of date or wrong, leave it as it is and record the
  correction in [concept-report-corrections.md](concept-report-corrections.md).

## Workflows

### Ingest a new source
1. Add or extend an OMNI file in `../bench/golf/`.
2. Start the runtime (`clio_golf.yaml`, port 9513) and run `clio-cae`.
3. Check the manifest with `cte_golf.manifest()`.
4. Write `source-<name>.md`, update the affected concept pages and `index.md`,
   and add to `log.md`.

### Run an analysis or benchmark
1. Write results to `../bench/golf/results/`.
2. Write a dated `../doc/YYYYMMDD_*.md`.
3. Update the concept pages, [overview.md](overview.md) and `log.md`.

### Answer a query
1. Read `index.md`, then the pages it points to.
2. If the answer is new and durable, file it on a concept page and log it.

### Lint
- Pages with no inbound link.
- Numbers that disagree with the files in `results/`.
- Upstream status noted here (clio-core PRs) that has changed.
