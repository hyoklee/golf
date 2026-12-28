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

**First measurement, 2026-12-28: one front-camera clip.** `golfvideo_gpu/hwdec/src_mpeg4.mp4`
(119 frames, 640×480, 12.1 Mbit/s) is the only full-colour source clip on disk.
Re-encoded with ffmpeg (conda env `ffdev`); outputs in `ergo_golf/clip/`.

| stored as | MB | against the MP4 | |
|---|---|---|---|
| source MP4 | 6.00 | 1× | |
| MP4 bytes, zstd -19 or xz -9e | 6.00 | 1.00× | byte-exact |
| FFV1 | 19.46 | 3.2× larger | frames identical (MD5) |
| x264 lossless, veryslow | 20.60 | 3.4× larger | frames identical (MD5) |
| x265 lossless, slower | 21.97 | 3.7× larger | frames identical (MD5) |
| x265 crf 18, slow, full size and colour | 4.48 | 1.3× smaller | 42.1 dB |
| x265 crf 23, slow, full size and colour | 1.52 | 3.9× smaller | 37.3 dB |

So a lossless file should hold the MP4 bitstreams as they are. One clip only:
the ratios are not dataset averages.

**Where the 49 GB probably is (estimate, not an inventory).** Scaling the mean
MP4 size of the ingested swings (front 6.4 MB, head 1.9 MB) to all 1,557 swings
gives about 10 GB of front video and at most 3 GB of head video. With 0.94 GB of
sensors, that leaves about 35 GB, presumably depth PNGs. The lossless gain then
depends almost wholly on the depth frames: each 10% saved there is about 3.5 GB,
or 7% of the total.

**Blocked.** On 2026-12-28 every Dataverse API and download URL redirected to
`support.dataverse.harvard.edu/status`, which answers 403 from here. When it is
back, `ergo_golf/inv.py` lists every zip member by range request (written, not
yet run successfully).

**Not measured yet.**
- The size of the depth PNG frames, and how well they recompress losslessly.
- Lossless re-encoding of the head-camera video, and of more than one front clip.
- Gains from better filters on the sensor arrays.

Related: [source-dataverse.md](source-dataverse.md).
