# Source: the OMNI files (Dataverse → clio-core)

Both files read `dataverse://dataverse.harvard.edu/doi:10.7910/DVN/LCCLLW` and
pick members of the remote zips by pattern.

| | [golf_omni.yaml](../bench/golf/golf_omni.yaml) | [golf_video_omni.yaml](../bench/golf/golf_video_omni.yaml) |
|---|---|---|
| destination | `iowarp::golf` | `iowarp::golfvideo` |
| selects | documentation CSVs, every `*_stream_data.hdf5` | swings 1–12 of the 8 beginners and 8 pros, both cameras |
| staged | 1,560 objects, 1.52 GB | 686 objects, 1.52 GB |
| becomes | 40,486 tags | 343 HDF5 videos and their timestamp CSVs |

**Tags.**
- `golf/<zip>/<SwingNN>/<file>.hdf5/<stream>/<data|time_s>`: decoded arrays.
- `golf/Documentation.zip/<name>.csv`: raw bytes.
- `golfvideo/<zip>/<SwingNN>/<file>.mp4.hdf5`: the whole file, frames still
  compressed.
- `golf` and `golfvideo` each hold a `manifest` blob listing every object.

**Reading back** with [cte_golf.py](../bench/golf/cte_golf.py): `manifest()`,
`read_array(tag)`, `read_bytes(tag)`, `read_csv(tag)`, `tags(regex)`. The ABTS
benchmark in [aurora](https://github.com/hyoklee/aurora) imports this module
from here.

**Runtime.** [clio_golf.yaml](../bench/golf/clio_golf.yaml): port 9513, RAM tier
only, apart from the CLIO agent's own runtime on 9413.

Related: [concept-cae-dataverse-ingest.md](concept-cae-dataverse-ingest.md),
[concept-video-hdf5.md](concept-video-hdf5.md).
