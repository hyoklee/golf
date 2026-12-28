# Concept: which video features separate beginners from pros

**Method** ([golf_video_ml.py](../bench/golf/golf_video_ml.py)).
- **Front camera:** dense optical flow (Farnebäck) gives motion energy, swing
  phases, tempo and smoothness.
- **Head camera:** tracking the background (Lucas–Kanade plus a similarity fit)
  gives the head's own motion.
- Statistics as for the sensors: per-golfer medians, Hedges' g, BH q over 12
  features. The head-camera rows have 6 pros, because P20 and P21 have no head
  video.

**Ranking**
([video_ranking.csv](../bench/golf/results/video_ranking.csv), top 5 of 12):

| # | feature | beginner | pro | g | AUC | p |
|---|---|---|---|---|---|---|
| 1 | head camera, peak shift (frame widths/s) | 3.52 | 5.38 | 1.35 | 0.83 | 0.043 |
| 2 | head camera, peak roll (deg/s) | 94.9 | 140.0 | 1.28 | 0.83 | 0.043 |
| 3 | downswing time (s) | 0.71 | 0.48 | −1.25 | 0.15 | 0.020 |
| 4 | tempo ratio, back/down | 1.09 | 1.71 | 1.17 | 0.77 | 0.083 |
| 5 | peak moving area | 0.177 | 0.189 | 0.89 | 0.73 | 0.13 |

The best q is 0.17.

**Agreement with the sensors.** Across the 14 golfers with both, the
head-camera features rank-correlate with the head IMU's peak gyro: ρ = 0.89 for
peak shift and 0.73 for peak roll. Both were recomputed from the CSVs on
2026-12-28.

**Reading.**
- Pros' heads move faster, against the usual "keep your head still" advice. The
  report's explanation is that they release the head into the follow-through.
- The tempo ratio is only a ranking. At 30 fps the top of the backswing is
  approximate, and 1.7 is well below the roughly 3:1 usually quoted for pros.

**Stability across re-ingests** ([concept-video-hdf5.md](concept-video-hdf5.md)).
- Head-camera features hold: g stays between 1.26 and 1.41.
- Downswing (−0.86 to −1.25) and tempo (0.86 to 1.17) are sensitive.

Source: [video report](../doc/20261127_golf_video_cae_hdf5.md) §2–3 and §5.

Related: [concept-sensor-separation.md](concept-sensor-separation.md),
[concept-scene-confound.md](concept-scene-confound.md).
