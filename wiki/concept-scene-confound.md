# Concept: scene confound in the video embeddings

**Finding.** A pretrained video network appears to separate the groups, but one
still frame of the golfer standing at address does about as well. The model is
reading the scene or the person, not the swing.

| input | golfer AUC | permutation p |
|---|---|---|
| R(2+1)D-18 video embedding (Kinetics-400) | 0.719 | 0.064 |
| ResNet-18 first frame (ImageNet) | 0.703 | 0.082 |

Source: [video_ml.json](../bench/golf/results/video_ml.json), login-node ingest.
The classifier is a leave-one-golfer-out logistic regression with 1,000 label
permutations.

**Why.**
- Framing and lighting differ per golfer: P20 is shifted, P19 and P22 are
  darker.
- Both models score the same people as "pro-like": P03, a beginner, gets 0.94
  and 1.00.

**Fragile too.** Across ingests and clip sizes the video AUC runs from 0.688 to
0.797 and the still-frame AUC from 0.656 to 0.703
([video_perf.csv](../bench/golf/results/video_perf.csv)). The one result with
p < 0.05 (0.797) did not repeat.

**Consequence.** Do not fine-tune an action network on these 16 golfers. It
would need a much larger or deliberately matched cohort. Always run the
still-frame control.

Source: [video report](../doc/20261127_golf_video_cae_hdf5.md) §3–5.

Related: [concept-video-separation.md](concept-video-separation.md).
