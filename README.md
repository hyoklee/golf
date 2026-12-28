# golf

What separates novice from professional golfers, measured with body sensors
and video.

This is an LLM wiki for the **MultiSenseGolf dataset**:
- the paper: MultiSenseGolf, *Scientific Data* (2026),
  [doi:10.1038/s41597-026-08648-4](https://doi.org/10.1038/s41597-026-08648-4);
- the data: Harvard Dataverse
  [doi:10.7910/DVN/LCCLLW](https://doi.org/10.7910/DVN/LCCLLW) (CC0), 49 GB of
  participant zips.

It follows the [LLM wiki pattern](llm-wiki.md) used by
[sub](https://github.com/hyoklee/sub), [well](https://github.com/hyoklee/well)
and [jerk](https://github.com/hyoklee/jerk). Start at
[wiki/index.md](wiki/index.md).

## Results

- **Sensors** ([report](doc/20261122_golf_clio_cae_dataverse.md)). Peak
  acceleration of the trail forearm separates the groups best: 62.6 against
  37.1 m/s², Hedges' g = 2.20, AUC 0.97. Pros also turn the pelvis and trail hip
  more, and keep the lead forearm and wrist quieter.
- **Video** ([report](doc/20261127_golf_video_cae_hdf5.md)). Pros' heads move
  and rotate faster (g = 1.35 and 1.28), and their downswing is shorter: 0.48 s
  against 0.71 s. A pretrained video network does no better than a still frame.
- **Small sample.** With 8 golfers per group, no feature passes a 5%
  false-discovery rate. The rankings are descriptive.
- **clio-core.** CAE reads the sensor files straight out of the remote zips:
  0.94 GB received instead of 49 GB. Reading them back for the analysis takes
  2.9 s against 7.3 s with h5py. Videos are stored as HDF5, 59× (front camera)
  and 24× (head camera) smaller than the MP4s, mostly because less is stored
  ([why](doc/20261127_golf_video_hdf5_size.md)).
- **ALCF models through clio-agent.** None of the three models tried finished
  the analysis.
- **Open:** packing the whole dataset into one HDF5 file
  ([task](doc/20261216_ergo_golf.md),
  [status](wiki/concept-single-file-packing.md)).

## Layout

| Path | What |
|---|---|
| `wiki/` | the LLM-maintained wiki ([schema](wiki/CLAUDE.md)) |
| `doc/` | task prompts and dated reports |
| `bench/golf/*.yaml` | clio-core CAE OMNI files (sensors, video) and the runtime config |
| `bench/golf/golf_truth.py`, `golf_video_ml.py` | the sensor and video analyses |
| `bench/golf/cte_golf.py` | reads the ingested data back from clio-core |
| `bench/golf/results/` | rankings, per-swing features, timings |
| `bench/golf/runs/` | the clio-agent runs and ingest logs |
| `pbs/` | Aurora compute-node jobs |

## Reproduce

Sensors:

```bash
export GOLF_SCRATCH=<scratch dir>
source bench/golf/clio_env.sh.example            # edit the paths first
clio_run start &                                 # private runtime, port 9513
clio-cae bench/golf/golf_omni.yaml               # ingest from Dataverse
python bench/golf/golf_truth.py --source cte --out <out dir>
```

Video needs the FFMPEG HDF5 filter plugin and a clio-core build with
`-DCLIO_CAE_ENABLE_VIDEO=ON`. See §6 of the
[video report](doc/20261127_golf_video_cae_hdf5.md).

`bench/golf/run_agent_golf.sh` also needs the harness in
[aurora](https://github.com/hyoklee/aurora) (`~/aurora/bench/qick`).
