# Millepede-II

[Millepede-II](https://www.desy.de/~kleinwrt/MP2/doc/html/index.html) (MP2) is the
software used for multi-detector alignment in EMPHATIC. It performs a simultaneous
global fit of track trajectory parameters (local) and detector alignment constants
(global).

**External references:**
- [Main page](https://www.desy.de/~kleinwrt/MP2/doc/html/index.html)
- [Draft manual](https://www.desy.de/~kleinwrt/MP2/doc/html/draftman_page.html)
- [Tutorial](https://www.desy.de/~kleinwrt/MP2/doc/html/test_brlf_page.html)

MP2 consists of two programs:

- **Mille** — called within user code to write binary data files
- **Pede** — standalone program that reads those files plus a steering text file
  and produces alignment constants

## Setup

`millepede_ii` is a UPS external product sourced automatically as part of the
standard EMPHATICSoft environment (see [Computing Access](Computing-Access)).
No separate installation is required for most users.

## Using Mille in EMPHATICSoft

Include Mille in your art module:

```cpp
#include "millepede_ii/Mille.h"
#include "millepede_ii/Mille.cc"
```

See `Alignment/SingleTrackAlignment_module.cc` for a working example.

### Providing data to Mille

For each measurement provide:

| Parameter | Description |
|---|---|
| `NLC` | Number of local parameters |
| `derLc[NLC]` | Derivatives w.r.t. local parameters |
| `NGL` | Number of global parameters |
| `derGl[NGL]` | Derivatives w.r.t. global parameters |
| `label[NGL]` | Unique labels for global parameters |
| `rMeas` | Residual: measured − predicted |
| `sigma` | Measurement error |

Constructor:

```cpp
Mille(const char *outFileName, bool asBinary = true, bool writeZero = false);
```

Call `mille()` for each measurement within a local-fit object (e.g. all hits on a
single track), then `end()` to write the record. Use `kill()` to discard a bad
local-fit object. The Mille object should be deleted or go out of scope after the
last record to close the file.

## Writing a steering file

The steering file is a text file read by Pede specifying binary input files,
constraints, and solver settings — see the
[draft manual](https://www.desy.de/~kleinwrt/MP2/doc/html/draftman_page.html) for
full syntax.

An example steering file and sample binary file (120 GeV/c flat beam, full reco
chain) are at `/exp/emph/app/users/rchirco/example/`. Standard upstream/downstream
steering files for EMPHATIC are in `Alignment/mp2/`.

## Running Pede

```bash
./pede [options] <steering-file>
```

| Option | Effect |
|---|---|
| (none) | Full fit: compute alignment corrections |
| `-i` | Interactive mode |
| `-t` | Test mode (self-contained; use to verify installation) |
| `-s` | Subito: stop after first data loop |
| `-C` | Check: compute residuals without fitting alignment parameters |

## Reading Pede output

Results are written to `millepede.res`:

| Column | Content |
|---|---|
| 1 | Parameter label |
| 2 | Fitted value (initial + correction) |
| 3 | Pre-sigma (default 0) |
| 4 | Correction |
| 5 | Error on correction |
| 6 | Global correlation |

Other output files: `millepede.log`, `mpgparm.txt`, `mpdebug.txt`, `mpeigen.txt`,
`pede.dump`.

Save outputs after each run (they are overwritten on the next run):

```bash
mkdir run0 && cp mp2???.txt run0 && cp pede.dump run0 && cp millepede.??? run0
```

---

## Walkthrough: alignment with real data

This example uses run 2408 (120 GeV/c wide beam, graphite target, magnet on).

### 1. Build a CAF and mille file

List all subruns:

```bash
ls /exp/emph/data/production/prod5.01/artdaq/2408/emphdata_v05.01_r2408_s00* > all2408.txt
```

Before running, check these flags in the `SingleTrackAlignment` FHiCL:

```fcl
SevenOn:  false  # false for run number < 2179
Upstream: true   # align sensors upstream of the magnet
```

Also update `SevenOn` in `MakeTrackSegments` and `MakeSingleTracks`, and set
`PBeamTmp` to the incident beam momentum for the run.

Run the full reco + CAF chain:

```bash
art -c prod_reco_caf_job.fcl -S all2408.txt
```

This produces:
- `emphdata_v05.01_r2408_s0001.artdaq.caf.root` — CAF file
- `emphdata_v05.01_r2408_s0032.artdaq_reco_cafmaker_hist.root` — histograms
- `m004.bin` — Mille binary file

### 2. Run Pede

Copy the steering files from `Alignment/mp2/` to the working directory. Set the
binary file in `steer_upstream.txt`:

```
Cfiles
m004.bin
```

Run:

```bash
./pede steer_upstream.txt
```

Results appear in `millepede.res`.

---

## Walkthrough: alignment from CAF files (GBL method)

This method uses the
[General Broken Lines](https://github.com/EMPHATICSoft/GBL_and_MillepedeII) (GBL)
library to produce Mille input from an existing CAF file.

### Prerequisites

Copy the following scripts from the
[GBL repository](https://github.com/EMPHATICSoft/GBL_and_MillepedeII) into a
working directory alongside the CAF file you want to process:

- `extract_caf_data`
- `organize_caf_data`
- `GBL_3D`
- `mille.py`, `gblnum.py`, `gblfit_helix.py`

See [Making CAF Files](Making-CAF-Files) if you need to produce a CAF first.

### Steps

1. Set the input CAF file in `extract_caf_data` and run:

   ```bash
   python3 extract_caf_data
   ```

   Produces `output.txt`.

2. Set the output filename in `organize_caf_data` and run:

   ```bash
   python3 organize_caf_data
   ```

   Produces a text file of 3D tracks.

3. Update `GBL_3D` with the input track file and desired binary output name, then
   run:

   ```bash
   python3 GBL_3D
   ```

4. Copy the binary file into the working directory.
   **The filename must end in `.dat`.**

5. Provide a steering file (see `Alignment/mp2/` for examples).

6. Run Pede:

   ```bash
   ./pede steering_file_name > pede.dump
   ```

### Parameter label convention (GBL)

Labels are three-digit numbers `SSN`: `SS` = strip number (00–27), `N` = parameter
type:

| Last digit | Parameter |
|---|---|
| 1 | Displacement in measurement direction |
| 3 | Displacement in Z |
| 4 | Rotation about measurement direction axis |
| 5 | Rotation about axis perpendicular to measurement direction (XY plane) |
| 6 | Rotation about Z-axis |

---

## Manual installation (advanced)

If you need to build Millepede-II yourself (e.g. to modify the buffer size or test
a newer version):

```bash
git clone --depth 1 --branch V04-17-05 \
  https://gitlab.desy.de/claus.kleinwrt/millepede-ii.git target
cd target
make pede
# Verify: ./pede -t
```

To read Mille binary files, copy `readMilleBinary.py` into the `target` directory
from the [source](https://www.desy.de/~kleinwrt/MP2/doc/html/readMilleBinary_8py_source.html).

If you encounter buffer overflow with large events, increase the buffer size in
`Mille.h` line 70:

```cpp
enum {[myBufferSize] = 50000};  // was 5000
```

Then rebuild: `make clean && make all`
