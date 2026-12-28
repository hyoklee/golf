# Concept: which sensor values separate beginners from pros

**Method** ([golf_truth.py](../bench/golf/golf_truth.py)). Features are computed
per swing, then reduced to a median per golfer, so golfers with many swings do
not inflate the significance. The groups are compared 8 against 8 with Hedges'
g, AUC and the Mann–Whitney p, with Benjamini–Hochberg q over 93 features.

**Ranking, all swings**
([ranking.csv](../bench/golf/results/ranking.csv), top 10 of 94):

| # | variable | beginner | pro | g | AUC | p |
|---|---|---|---|---|---|---|
| 1 | peak acceleration, trail forearm (m/s²) | 37.1 | 62.6 | +2.20 | 0.97 | 0.0006 |
| 2 | peak acceleration, trail hand | 72.3 | 108.6 | +1.81 | 0.94 | 0.002 |
| 3 | head range, up (cm) | 17.0 | 24.9 | +1.61 | 0.88 | 0.010 |
| 4 | peak acceleration, head | 17.5 | 24.6 | +1.42 | 0.83 | 0.03 |
| 5 | peak acceleration, upper neck | 16.8 | 24.4 | +1.42 | 0.83 | 0.03 |
| 6 | rotation range, trail hip (deg) | 55.8 | 78.0 | +1.41 | 0.86 | 0.015 |
| 7 | peak angular velocity, lead forearm | 57.9 | 28.1 | −1.41 | 0.16 | 0.02 |
| 8 | peak acceleration, lead hand | 64.6 | 97.2 | +1.40 | 0.84 | 0.02 |
| 9 | peak acceleration, neck | 16.3 | 23.5 | +1.37 | 0.81 | 0.04 |
| 10 | head IMU peak gyro (deg/s) | 287 | 405 | +1.35 | 0.92 | 0.003 |

**Reading.**
- **Speed:** pros accelerate the trail arm 1.5–1.7× harder. This is the
  clearest separation.
- **Rotation:** pros turn the trail hip and the pelvis (#22, 93° against 122°)
  more.
- **Quiet lead side:** pros' lead forearm and wrist (#16, 113° against 78°)
  move less.
- **Weak:** insole features reach |g| ≤ 0.55, and gaze spread 0.68.
- **#3 is not a clean skill signal.** It partly measures where the recording
  stops ([concept-complete-recordings.md](concept-complete-recordings.md)).

**Limits.**
- The best q is 0.058, so nothing passes a 5% false-discovery rate.
- Pros are taller. In the first ranking, 12 of the top 15 features stayed at
  p < 0.05 after adjusting for height. That adjustment is in the report but not
  in `golf_truth.py`, which only outputs each feature's correlation with height.
- Acceleration and angular velocity are derived from positions and quaternions
  ([source-paper.md](source-paper.md)).

Source: [sensor report](../doc/20261122_golf_clio_cae_dataverse.md) §2. Its first
table predates the facing-frame features, so its rank numbers differ from the
ones above.

Related: [concept-video-separation.md](concept-video-separation.md),
[concept-position-and-facing.md](concept-position-and-facing.md).
