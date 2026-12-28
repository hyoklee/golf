# Concept: complete recordings only

**Problem.** Some recordings stop 0.6–0.8 s after the strike with the body still
moving. That cuts whole-swing ranges short, and more beginners than pros are
affected.

**Rule** (`golf_truth.py --complete-only`, the same for every group). Keep a
swing if:
- it runs at least 1.0 s after the strike (peak trail-hand acceleration); and
- mean joint speed over the last 0.25 s is at most 10% of the swing's peak.

**What is left.**
- Swings: 201 of 401 beginner, 215 of 323 intermediate, 651 of 833 pro.
- P01, P07, P08, P10 and P18 fall below 5 swings and drop out. That leaves 5
  beginners against 7 pros.

**Effect** ([ranking_complete.csv](../bench/golf/results/ranking_complete.csv)):

| feature | # all | # complete | g all | g complete |
|---|---|---|---|---|
| peak acceleration, trail forearm | 1 | 1 | +2.20 | +2.45 |
| peak acceleration, trail hand | 2 | 2 | +1.81 | +1.56 |
| rotation range, trail hip | 6 | 4 | +1.41 | +1.34 |
| rotation range, lead wrist | 16 | 5 | −1.08 | −1.23 |
| head range, up | 3 | 6 | +1.61 | +1.22 |
| head IMU peak gyro | 10 | 11 | +1.35 | +1.12 |
| rotation range, pelvis | 22 | 12 | +0.99 | +1.10 |
| peak acceleration, head | 4 | 14 | +1.42 | +1.07 |

- **Robust:** trail-forearm acceleration (AUC 1.00 over 12 golfers), trail-hip
  and pelvis rotation, a quieter lead wrist.
- **Weakened:** head rise and head acceleration.
- **Caution:** two changes are mixed. Cut-short swings are gone, and so are five
  golfers. The best q rises to 0.235.

Source: [sensor report](../doc/20261122_golf_clio_cae_dataverse.md) §2.

Related: [concept-sensor-separation.md](concept-sensor-separation.md).
