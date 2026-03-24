# Analysing EMPHATIC Data

## CAF files

CAFs (Common Analysis Files) are conventional ntuples stored as ROOT TTrees,
inspired by the [CAFAna](https://github.com/cafana) framework used by several
neutrino experiments. EMPHATIC has its own standalone implementation: the
`CAFMaker` art module fills a `caf::StandardRecord` tree from all reconstructed
data products. Analysis of `*.caf.root` files is user-driven via ROOT macros or at
the ROOT command prompt.

## Producing a CAF file

You need an input ROOT file containing art objects (preferably reconstructed
objects). Run:

```bash
art -c prod_reco_caf_job.fcl <input-file> -o <output-file>
```

See [Making CAF Files](Making-CAF-Files) for the full production workflow.

## Adding a new data product to the CAF

This walkthrough shows how to add a new branch to `StandardRecord` and wire it
through `CAFMaker`, using `SSDCluster` (filled from `rb::SSDCluster`) as the
example. The existing `ARing` / `ARICHFiller` files are used as templates.

### 1. Create the StandardRecord classes

In `emphaticsoft/StandardRecord/`, copy the four `ARing` files and rename for
your new type:

```text
SRARing.h            → SRSSDClust.h
SRARing.cxx          → SRSSDClust.cxx
SRARingBranch.h      → SRSSDClustBranch.h
SRARingBranch.cxx    → SRSSDClustBranch.cxx
```

**`SRSSDClust.h`** — replace every `ARing` with `SSDClust`; update the public
member variables for the fields you want to store.

**`SRSSDClust.cxx`** — replace every `ARing` with `SSDClust`; update the
constructor initialiser list to match your new members (using
`std::numeric_limits<float>::signaling_NaN()` for uninitialised floats).

**`SRSSDClustBranch.h`** — replace every `SRARing` with `SRSSDClust`; replace
`arich` → `clust` and `narich` → `nclust`.

**`SRSSDClustBranch.cxx`** — replace every `ARing` → `SSDClust`, `narich` →
`nclust`, `arich` → `clust`.

**`StandardRecord.h`** — add the include and declare the branch:

```cpp
#include "StandardRecord/SRSSDClustBranch.h"
// inside the StandardRecord class:
SRSSDClustBranch cluster;
```

**`StandardRecord.cxx`** — add `cluster()` to the constructor initialiser list.

**`classes_def.xml`** — copy the `SRARing` and `SRARingBranch` entries, rename
them, and delete any `<version ClassVersion="..." checksum="..."/>` lines (the
build regenerates these automatically).

### 2. Build

```bash
ninja
```

The first build will fail with a checksum error — this is expected. Run `ninja`
again and it will succeed. `classes_def.xml` will now have the new checksum
entries filled in.

### 3. Update CAFMaker

**`CAFMaker.fcl`** — add the input label:

```fcl
SSDClustLabel: "ssdclusts"
```

**`CAFMakerParams.h`** — add the corresponding parameter:

```cpp
Atom<string> SSDClustLabel { Name("SSDClustLabel") };
```

**`CMakeLists.txt`** — add `RecoBase` (and `RawData` if raw digits are needed)
to both the library and plugin sections.

### 4. Create the Filler

In `emphaticsoft/CAFMaker/`, copy `ARICHFiller.h` and `ARICHFiller.cxx` and
rename:

```text
ARICHFiller.h   → SSDClustsFiller.h
ARICHFiller.cxx → SSDClustsFiller.cxx  (or ClusterFiller.cxx)
```

Update the include guards, class name, data product type (`rb::SSDCluster`
instead of `rb::ARing`), and member variable names throughout both files.
The `Fill()` method should loop over the input collection and populate your
`SRSSDClust` fields — **add one `caf::` assignment per leaf you need**.

### 5. Wire up CAFMaker_module.cc

- Add `#include "RecoBase/SSDCluster.h"` in the emphaticsoft includes block.
- Add `#include "CAFMaker/SSDClustsFiller.h"` in the CAF filler includes block.
- Copy the `ARICHFiller` instantiation and replace with `SSDClustsFiller` /
  `SSDClustLabel()`.

### 6. Update the job FCL

In `prod_reco_caf_job.fcl`:

```fcl
#include "MakeSSDClusters.fcl"

# in physics.producers:
ssdclusts: @local::standard_ssdclust

# in physics.analyzers path, add ssdclusts:
makecaf: [ arichreco, ssdclusts, cafmaker ]

# overrides:
physics.producers.ssdclust.FillTTree: false
physics.producers.ssdclusts.CheckDQ:  false
```

---

> **Phase 1c data:** set `GeoFileName: "gdml/phase1c.gdml"` in
> `emphaticsoft/Geometry/service/Geometry.fcl`.
