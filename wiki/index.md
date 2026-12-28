# Wiki Index

## Overview

- [Overview](overview.md) — the dataset, what separates the groups, clio-core and ALCF models in one page
- [Schema](CLAUDE.md) — how this wiki is kept
- [Log](log.md) — what was done, newest first

## Reports and prompts (../doc)

- [2026-11-22 sensors](../doc/20261122_golf_clio_cae_dataverse.md) — sensor ranking, clio-core timings, agent runs ([prompt](../doc/20261122_claude_golf.md))
- [2026-11-27 video](../doc/20261127_golf_video_cae_hdf5.md) — video ingest as HDF5, video features, CPU vs GPU
- [2026-11-27 video size](../doc/20261127_golf_video_hdf5_size.md) — why the HDF5 videos are smaller than the MP4s
- [2026-12-16 packing prompt](../doc/20261216_ergo_golf.md) — one HDF5 file for the whole dataset; not answered yet

## Sources

- [Paper](source-paper.md) — *Scientific Data* 2026; what the reports take from it
- [Dataverse dataset](source-dataverse.md) — 33 participant zips + Documentation.zip, 49 GB; groups, streams, videos
- [OMNI files](source-omni.md) — `golf_omni.yaml` (sensors) and `golf_video_omni.yaml` (video), and their tags

## Concepts — golf

- [Sensor separation](concept-sensor-separation.md) — the ranking; trail-forearm acceleration first
- [Video separation](concept-video-separation.md) — head motion and downswing time; agreement with the head gyro
- [Complete recordings](concept-complete-recordings.md) — which effects survive dropping cut-short swings
- [Position and facing](concept-position-and-facing.md) — "root-relative" positions are global; the per-swing golfer frame
- [Scene confound](concept-scene-confound.md) — why the learned video embeddings do not measure skill

## Concepts — clio-core and agents

- [CAE Dataverse ingest](concept-cae-dataverse-ingest.md) — range reads from remote zips; the 403 lesson
- [Video as HDF5](concept-video-hdf5.md) — FFMPEG filter, sizes, parallel transcode, reproducibility
- [Performance](concept-performance.md) — with and without clio-core; login node, compute node, GPU
- [ALCF models](concept-alcf-models.md) — six clio-agent runs, none complete
- [Single-file packing](concept-single-file-packing.md) — open question and the facts that bear on it

## Maintenance

- [Report corrections](concept-report-corrections.md) — where the dated reports are out of date or imprecise

## Related wikis

- [sub](https://github.com/hyoklee/sub) — Marlinks-NS DAS; the layout this repo follows
- [well](https://github.com/hyoklee/well), [jerk](https://github.com/hyoklee/jerk) — earlier wikis in the series
