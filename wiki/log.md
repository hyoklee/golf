# Log (newest first)

## 2026-12-28 — packing question started, blocked on Dataverse
- Dataverse was down, so nothing was downloaded or packed. Measured lossless and
  lossy re-encoding on one local front-camera clip, and estimated where the
  49 GB is ([concept-single-file-packing.md](concept-single-file-packing.md)).

## 2026-12-28 — ABTS no longer uses this repo
- The ABTS benchmark moved from aurora to [fff](https://github.com/hyoklee/fff)
  and now has its own reader, so nothing outside this repo imports `cte_golf`.

## 2026-12-28 — repo turned into an LLM wiki
- Moved all golf files here from [aurora](https://github.com/hyoklee/aurora)
  (at a081261), with the same relative paths: `bench/golf/`, five files in
  `doc/`, and three in `pbs/`, including `hw_video_decode.pbs`. The earlier git
  history stays in aurora.
- `doc/20261216_ergo_golf.md` was moved with an edit not yet committed in
  aurora.
- Changed the hard-coded `aurora/bench/golf` paths in two PBS jobs and two
  `*.example` files. aurora's ABTS benchmark now imports `cte_golf` from here.
- Wrote this wiki after
  [sub](https://github.com/hyoklee/sub). Checked the rankings against
  `results/*.csv`; see
  [concept-report-corrections.md](concept-report-corrections.md).

## 2026-12-16 — packing question
- Prompt for one HDF5 file holding the whole dataset. Not answered yet
  ([concept-single-file-packing.md](concept-single-file-packing.md)).

## 2026-11-28 — filter plugin fix
- Linked the FFMPEG filter plugin with `-Bsymbolic` (aurora 2ffb7b1).

## 2026-11-27 — video, facing frame, complete recordings
- Swing videos ingested as HDF5 through CAE, and video features ranked
  (aurora d5ee217).
- CPU against Intel GPU on compute nodes (2742a72). Parallel transcode, 19× at
  32 threads; no GPU video decode on Aurora (2f0cdc3).
- Sensor features normalized to the golfer's facing direction (3e5588a), and
  `--complete-only` added (9bac378).

## 2026-11-23 — more ALCF models
- mistral-large-4 and nemotron-35-super-vl; neither finished (aurora e0c21fc).

## 2026-11-22 — sensors
- Added the CAE `dataverse://` source, and ranked the sensor variables, novice
  against pro (aurora c125a63).
- First clio-agent runs, on beam-1.0-fp8.
