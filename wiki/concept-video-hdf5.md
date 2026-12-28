# Concept: swing videos as HDF5

**What it is.** The `video` block of an OMNI file makes CAE turn each MP4 into an
HDF5 file: `/frames`, uint8 `[T, H, W]`, grey, compressed by the
[FFMPEG HDF5 filter](https://github.com/Cai-Lab-at-University-of-Michigan/ffmpeg_HDF5_filter)
(id 32030), and `/time_s`. Any HDF5 reader with the plugin sees plain frames.

**Sizes** (width 320, x264, crf 23):

| | front, 192 videos | head, 151 videos |
|---|---|---|
| MP4 → HDF5 | 1,232 → 20.7 MB (**59×**) | 285 → 11.7 MB (**24×**) |
| from scaling | 4× | 11.6× |
| from dropping colour | 1.5× | 1.5× |
| from x264 | ≈ 10× | ≈ 1.4× |
| PSNR | 35.8 dB | 44.1 dB |

HDF5 does not compress video better. The files are smaller because less is
stored. An MP4 with the same settings would be about as small.

**Parallel transcode** (`video.jobs`, job 9136630, 343 videos on one compute
node):

| jobs | transcode | speed-up |
|---|---|---|
| 1 | 70.9 s | 1× |
| 8 | 9.5 s | 7.5× |
| 16 (auto) | 5.8 s | 12.2× |
| 32 | 3.7 s | 19.2× |

The encoding had to move out of `H5Dwrite`, because HDF5's global lock
serialized it. Chunks are now encoded first and written with `H5Dwrite_chunk`.

**Not bit-reproducible.** Re-ingesting the same MP4s moves pixels by about 1.2
grey levels (41 dB between copies). The cause inside the runtime is not known.
The report suggests fixing the encoder's thread count or storing lossless
(crf 0).

**Gotchas.**
- The `h5ffmpeg` pip wheel cannot be loaded from C. Build the plugin with
  [build_h5ffmpeg_plugin.sh](../bench/golf/build_h5ffmpeg_plugin.sh).
- A clio-core client forked after it connects hangs. Read the bytes in the
  parent process.
- Aurora's GPUs offer no hardware video decode with what is installed
  ([hw_video_decode.pbs](../pbs/hw_video_decode.pbs)).

**Upstream.** Merged as iowarp/clio-core#1439, from `feat/cae-video-hdf5`.

Sources: [video report](../doc/20261127_golf_video_cae_hdf5.md) §1 and §5,
[size report](../doc/20261127_golf_video_hdf5_size.md).

Related: [concept-video-separation.md](concept-video-separation.md),
[concept-single-file-packing.md](concept-single-file-packing.md).
