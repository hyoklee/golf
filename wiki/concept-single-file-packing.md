# Concept: the whole dataset in one HDF5 file

**Status: open.** The [prompt](../doc/20261216_ergo_golf.md) asks:
- Is it worth packing the whole dataset into a single HDF5 file, with tuned
  compression, region references for frame synchronization and a cloud-optimized
  layout, using CLIO?
- How small can it get?
- How much does lossless compression gain?

**State on 2026-12-28.** `/flare/IOWarp/hyoklee/ergo_golf/` holds only a Python
venv and `dl_all.sh`, which downloads the 34 zips. No zips are there, and no
result has been written.

**Known facts that bear on it.**
- The zips total 49 GB. The sensor files and CSVs are only 1.52 GB of that,
  0.94 GB compressed. The rest is video and depth frames.
- The sensor HDF5 files are gzip-compressed already.
- The RGB videos are already lossy MPEG-4. The front camera runs at
  12.1 Mbit/s, so a modern codec can shrink it a lot, but only with loss.
- The 59× and 24× in [concept-video-hdf5.md](concept-video-hdf5.md) are **not**
  a lossless estimate. They include scaling down, dropping colour and crf 23.
- The FFMPEG filter stores one channel, so colour would need another layout.
- Frame-timestamp CSVs exist for both cameras, and the sensor streams have
  `time_s`. That is the raw material for synchronization.

**Not measured yet.**
- The size of the depth PNG frames, and how well they recompress losslessly.
- Lossless re-encoding of the RGB video. Decoding MPEG-4 and storing the frames
  losslessly could well be larger than the MP4.
- Gains from better filters on the sensor arrays.

Related: [source-dataverse.md](source-dataverse.md).
