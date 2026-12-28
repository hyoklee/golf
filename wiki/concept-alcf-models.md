# Concept: ALCF models on MultiSenseGolf through clio-agent

**Task.** Rank the sensor variables that separate beginners from pros, reading
only from clio-core, and write `analyze_golf.py` and `answer.md`
([prompt.txt](../bench/golf/prompt.txt),
[run_agent_golf.sh](../bench/golf/run_agent_golf.sh)).

**Runs** ([runs/](../bench/golf/runs/), 2026-11-22 and 23; times from each
`meta.json`):

| model | try | wall | result |
|---|---|---|---|
| beam-1.0-fp8 | 1 | 37 min | **invalid**: the golf runtime had died before the start |
| beam-1.0-fp8 | 2 | 6 s | failed: replied without a tool call |
| beam-1.0-fp8 | 3 | 13.6 min | **partial**: script and 4,128-row ranking, no `answer.md`; hit the 32k output cap |
| mistral-large-4 | 1 | 2 min | failed: ALCF gateway HTTP 502 |
| mistral-large-4 | 2 | 17 min | failed: a reply CLIO's JSON adapter could not parse |
| nemotron-35-super-vl | 1 | 2.3 min | no deliverable: `shell_bash` arguments failed validation |

`rc` is 0 in every `meta.json`, so it does not show success.

**How beam's ranking compares** with
[concept-sensor-separation.md](concept-sensor-separation.md).
- **Agrees:** trail-forearm acceleration and lead-hand orientation are at the
  top.
- **Wrong:** #14–16 are rounding noise in unit-quaternion norms, and #17, #18,
  #23 and #24 are standing position
  ([concept-position-and-facing.md](concept-position-and-facing.md)).

**The dying runtime.** The golf runtime on port 9513 died silently twice. The
likely cause was found later: clio-core's ctest fixtures `kill -9` every
`clio_run` on the host. Do not run `ctest` while agents are running. Source:
`doc/20261124_icecube7_clio_cae_figure10.md` §4 in
[aurora](https://github.com/hyoklee/aurora).

**Still in aurora.** The driver scripts `env_agent.sh` and
`clio_agent_drive.py` are shared with the QICK benchmark in
`~/aurora/bench/qick`.

**Not tried here.** Newer models and clio-agent fixes. See
[sub](https://github.com/hyoklee/sub) for later results with a scored harness.

Source: [sensor report](../doc/20261122_golf_clio_cae_dataverse.md) §4.
