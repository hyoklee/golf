# Concept: position and facing direction

**The trap.** The "root-relative position" stream holds global capture-frame
positions: its Hips row is the hips' own global position. Golfers stood at
different spots (P20 about 1.4 m from the origin), so position magnitudes
measure where someone stood, not how they swing.
- The first pass of the analysis made this mistake.
- So did the beam-1.0-fp8 agent, in rows 17, 18, 23 and 24 of its ranking
  ([concept-alcf-models.md](concept-alcf-models.md)).

**The fix, step 1.** Subtract the hips.

**Step 2, facing direction** (`facing_frame()` in
[golf_truth.py](../bench/golf/golf_truth.py)). Each swing is put in the golfer's
own frame: toward the target, up, toward the ball.
- The heading is the horizontal hip line over the first 0.25 s, at address.
- It is taken per swing, because the suit's yaw drifts: 20–30° between swings
  for P07, P16 and P23.
- The foot line was rejected as noisier (sd up to 56°).

**What it added.** Nine features. The other 85 did not change.
- Movement toward the target does not separate the groups (hips range
  g = +0.22, head range +0.56).
- Head range up does (g = +1.61), with the caveat in
  [concept-complete-recordings.md](concept-complete-recordings.md).

Source: [sensor report](../doc/20261122_golf_clio_cae_dataverse.md) §2.

Related: [concept-sensor-separation.md](concept-sensor-separation.md).
