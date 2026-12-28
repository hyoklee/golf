# Concept: performance

## Sensors, with and without clio-core

| step | without | with |
|---|---|---|
| get the data | 49 GB download (~10 min) and unzip (~10 min), estimated from measured rates | 190 s cold, 0.94 GB received |
| read 17,127 datasets (785 MB) | h5py on tmpfs: 7.1–7.3 s | 2.9–3.2 s |
| compute features | 2.2 s | 2.2 s, identical values |

The read gain (2.4×) comes mostly from storing decoded arrays. h5py inflates the
gzip chunks on every read. Timings:
[timing_cte.json](../bench/golf/results/timing_cte.json),
[timing_h5.json](../bench/golf/results/timing_h5.json).

## Video ingest (343 videos and their CSVs)

| | time |
|---|---|
| login node | 140 s |
| compute node | 115 s |
| compute node, parallel transcode | about 48 s, estimated: 40 s staging + 6 s transcode + 1.5 s storage |

The Dataverse download is now the bottleneck.

## Video analysis: CPU against one GPU Max 1550 tile

[video_perf.csv](../bench/golf/results/video_perf.csv), seconds:

| stage | compute CPU | GPU | GPU speed-up |
|---|---|---|---|
| networks, 16 frames at 112² | 7.0–7.1 | 2.29 | 3.1× |
| networks, 32 frames at 224² | 62.4–62.5 | 15.8 | 3.9× |
| optical flow, 8 workers | 16.1–16.6 | 18.3–20.3 | 0.8–0.9× |
| whole run, standard | 43.7 | 45.2 | ≈ 1× |
| whole run, heavy | 104.6–105.3 | 55.1–55.9 | 1.9× |

- The GPU helps only the networks, a small part of the standard run. The two
  standard totals also use different worker counts (32 for CPU, 8 for GPU).
- Optical flow at 160 px is too small to win on a GPU.
- 11 of the 12 tiles were idle.

Sources: [sensor report](../doc/20261122_golf_clio_cae_dataverse.md) §3,
[video report](../doc/20261127_golf_video_cae_hdf5.md) §5.

Related: [concept-cae-dataverse-ingest.md](concept-cae-dataverse-ingest.md),
[concept-video-hdf5.md](concept-video-hdf5.md).
