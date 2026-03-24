# Architecture

EMPHATICSoft is built on the [art](https://art.fnal.gov) event-processing
framework using [cetmodules](https://github.com/FNALssi/cetmodules) for the
build system. The repository contains 57 packages, each a self-contained CMake
subdirectory, covering the full chain from raw DAQ data to physics-analysis
n-tuples (CAF files).

## Data flow

```mermaid
graph LR
    DAQ[DAQ binary] --> UP[RawDataUnpacker]
    UP --> RD["SSDRawDigit / WaveForm / TRB3RawDigit"]
    RD --> CL[MakeSSDClusters]
    CL --> SC[SSDCluster]
    SC --> TK["MakeTrackSegments / MakeSingleTracks"]
    TK --> TR["Track / TrackSegment"]
    TR --> KF[SingleTrackKalmanReco]
    KF --> KT[refined Track]
    KT --> VX[MakePrimaryVertex]
    VX --> V[Vertex]
    KT --> PID["ARICHReco / GasCkovHitReco / BACkovHitReco"]
    PID --> ID["ArichID / GasCkovHit / BACkovHit"]
    KT --> CAF[CAFMaker]
    ID --> CAF
    V --> CAF
    CAF --> SR["StandardRecord TTree (CAF file)"]
```

## Key design choices

**Data products** live in `RecoBase` (`rb::` namespace) and are stored in art
event records as typed collections (`std::vector<rb::Track>`, etc.).
Raw data uses `emph::rawdata::` types; simulation uses `sim::` types.

**Services** provide event-independent conditions (geometry, magnetic field,
channel map, alignment constants) via art's service registry — see the
[Packages](Packages) page for the service reference table and usage examples.

**CAF** (`caf::StandardRecord`) is a flat ROOT TTree filled by `CAFMaker`
from all reco products. `CAFAna` analyses run over CAF files without needing
the full art environment — see [Making CAF Files](Making-CAF-Files).

## See also

- [Packages](Packages) — full package inventory, service reference table, utility libraries
- [Simulation](Simulation) — G4EMPH simulation chain
- [Unit Tests](Unit-Tests) — Boost.Test unit tests for pure-C++ algorithm layers
