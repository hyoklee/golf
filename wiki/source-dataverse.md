# Source: the Dataverse dataset

**Origin.** Harvard Dataverse,
[doi:10.7910/DVN/LCCLLW](https://doi.org/10.7910/DVN/LCCLLW), CC0.

**Packaging.**
- 33 participant zips (49 GB) and `Documentation.zip`, so 34 zips in all.
- P01–P16 have one zip each. P17–P23 have two (`P17_1.zip`, `P17_2.zip`) and
  P24 has three.
- `Documentation.zip` holds CSVs with participant metadata and per-swing
  annotations.
- All 33 zips unpacked with their contents need about 100 GB of disk.

**Groups** (`GROUP` in [golf_truth.py](../bench/golf/golf_truth.py); swing
counts from `results/swing_features_cte.csv`).

| group | golfers | swings |
|---|---|---|
| Beginner | P01–P08 | 401 |
| Intermediate | P09–P16 | 323 |
| Professional | P17–P24 | 833 |

All 24 swing right-handed, so "trail" is the right side and "lead" the left.
Pros are taller: median 176 against 163.5 cm.

**Sensor file.** One gzip-compressed `*_stream_data.hdf5` per swing; the
sensor files and CSVs together are 1.52 GB. The analysis reads 11 streams of it:

| stream | what |
|---|---|
| `pns-joint-*` | Perception Neuron inertial suit, 21 joints at 96 Hz: angular velocity, acceleration, quaternion, root-relative position |
| `wireless-insole-{left,right}` | pressure and centre of pressure; raw uncalibrated 12-bit ADC at about 10 Hz |
| `pupil-*` | Pupil Invisible eye tracker: head IMU gyro and acceleration, gaze |

**Video.** Both cameras record MPEG-4 Part 2.

| file | camera | format |
|---|---|---|
| `Front_View/RGB_Video.mp4` | third person | 640×480, 30 fps, 12.1 Mbit/s |
| `FPV_RGB.mp4` | head-worn | 1088×1080, 20 fps, 3.5 Mbit/s |

- There are also depth PNG frames. Nothing here has used them.
- Head-camera video is missing for some swings. In the 12-swing selection, P01
  has 4, P05 has 3, and P20 and P21 have none.

Related: [source-omni.md](source-omni.md),
[concept-cae-dataverse-ingest.md](concept-cae-dataverse-ingest.md).
