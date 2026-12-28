# Source: the paper

**Origin.** MultiSenseGolf, *Scientific Data* (2026),
[doi:10.1038/s41597-026-08648-4](https://doi.org/10.1038/s41597-026-08648-4).
The task prompt links the
[reference PDF](https://www.nature.com/articles/s41597-026-08648-4_reference.pdf).

**Not in this repo.** There is no copy of the PDF or its text here. This page
lists only what the dated reports attribute to the paper; it is not a summary
of the paper itself.

- **Derived streams (§Data Records).** The motion-capture acceleration and
  angular velocity are computed from positions and quaternions. They are not
  raw IMU readings.
- **"Root-relative position"** is the dataset's name for a stream that turns
  out to hold global positions. See
  [concept-position-and-facing.md](concept-position-and-facing.md).

**To do.** Add the PDF to `../doc/`, then check the paper's claims against the
data, as [sub](https://github.com/hyoklee/sub) does.

Related: [source-dataverse.md](source-dataverse.md).
