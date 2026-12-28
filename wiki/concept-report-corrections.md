# Concept: corrections to the dated reports

The reports in `../doc/` stay as written. Found on 2026-12-28, while building
this wiki:

| report | says | now |
|---|---|---|
| video §1, §5 | the video ingest is "not pushed" / "local only" | merged upstream: commits 7f85f1ed4 and c5e2bbaf5 are in clio-core `dev` and `main` (#1439) |
| video §3 | the sensor study had `head_peak_gyro` 417 against 340 deg/s, g = 1.12 | those come from the complete-recordings ranking. Over all swings it is 405 against 287, g = 1.35 |
| video, short answer and §4 | best sensor q = 0.052 | 0.058 since the facing-frame features were added |
| video §5 | three ingests | the timings hold a fourth, job 9136526: video AUC 0.703, still 0.656 |
| sensors §2, first table | rank numbers | from before the facing-frame features; `ranking.csv` has the current ones |
| `golf_omni.yaml` comment | 34 participant zips | 33, plus `Documentation.zip` |
| all | paths such as `bench/golf/…` | still valid, relative to this repo instead of aurora |

**Gone.** The raw PBS job output under
`/lus/flare/projects/IOWarp/hyoklee/golfvideo_gpu/run` no longer exists. The
numbers survive in `video_perf.csv` and the report; the `video.jobs` timings
only in the report.

Related: [concept-sensor-separation.md](concept-sensor-separation.md),
[concept-video-separation.md](concept-video-separation.md).
