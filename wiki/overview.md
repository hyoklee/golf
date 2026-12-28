# Overview

**The dataset** ([source-dataverse.md](source-dataverse.md)).
- MultiSenseGolf: 24 golfers in three groups of 8 (Beginner, Intermediate,
  Professional) and 1,557 swings.
- Each swing has motion capture, pressure insoles, a head-worn eye tracker with
  an IMU and camera, and front-camera video with depth.

**What separates beginners from pros.**
- **Sensors** ([concept-sensor-separation.md](concept-sensor-separation.md)):
  - peak acceleration of the trail forearm (g = 2.20) and trail hand (1.81)
    come first;
  - pros turn the trail hip and pelvis more, and keep the lead forearm and
    wrist quieter;
  - plantar pressure and gaze separate weakly.
- **Video** ([concept-video-separation.md](concept-video-separation.md)):
  - pros' heads shift and roll faster, and their downswing is shorter;
  - the head-camera motion agrees with the head gyro (ρ = 0.89 over 14
    golfers).
- **Robustness:** trail-forearm acceleration stays first when cut-short
  recordings are dropped
  ([concept-complete-recordings.md](concept-complete-recordings.md)).
- **Limits:** 8 against 8 golfers. The best FDR q is 0.058 for sensors and 0.17
  for video, so nothing passes 5%.

**Traps in the data.**
- "Root-relative" positions are global positions
  ([concept-position-and-facing.md](concept-position-and-facing.md)).
- Learned video embeddings read the scene, not the swing
  ([concept-scene-confound.md](concept-scene-confound.md)).

**clio-core** ([concept-performance.md](concept-performance.md)).
- CAE takes the sensor files out of the remote zips: 0.94 GB received instead
  of 49 GB, in 190 s cold
  ([concept-cae-dataverse-ingest.md](concept-cae-dataverse-ingest.md)).
- Reading 785 MB for the analysis takes 2.9 s against 7.3 s with h5py.
- Videos become HDF5 through the FFMPEG filter
  ([concept-video-hdf5.md](concept-video-hdf5.md)). Parallel transcoding cuts
  343 conversions from 70.9 s to 5.8 s.
- One GPU tile runs the networks 3–4× faster than the CPU, but that step is a
  small part of the standard run.

**ALCF models** ([concept-alcf-models.md](concept-alcf-models.md)).
- Three models, six runs through clio-agent, no written answer.
- beam-1.0-fp8 got furthest, with a 4,128-row ranking.

**Open.** Whether to pack the whole dataset into one HDF5 file
([concept-single-file-packing.md](concept-single-file-packing.md)).
