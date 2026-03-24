# Packages

57 packages, each a self-contained CMake subdirectory. See [Architecture](Architecture)
for how they fit together.

## Package groups

| Category | Packages |
|---|---|
| **Raw data & DAQ** | `RawDataUnpacker`, `RawDataMerger`, `emphatic-artdaq`, `ReadoutWaveform`, `SSD_FERMerger` |
| **Hit reconstruction** | `SSDReco`, `GasCkovHitReco`, `BACkovHitReco`, `GasCherenkov`, `ARICHReco`, `ARICHRecoUtils`, `LGCalo`, `TOF`, `ADCReco` |
| **Track & vertex** | `TrackReco`, `KalmanReco`, `VertexReco`, `MomReco` |
| **Alignment** | `Align`, `Alignment`, `SSDAlignment`, `SSDAlignMPI` |
| **Simulation** | `G4Base`, `G4EMPH`, `Digitization`, `SimulationBase`, `Simulation`, `MCValidation`, `MCUtils` |
| **Geometry & services** | `Geometry`, `ChannelMap`, `ChannelState`, `DetGeoMap`, `RunHistory`, `MagneticField`, `Utilities` |
| **Calibration & QA** | `SSDCalibration`, `ADCUtils`, `SignalTime`, `SpillInfo`, `DataQuality` |
| **Analysis & output** | `RecoBase`, `RecoUtils`, `StandardRecord`, `CAFMaker`, `CAFAna` |
| **ML** | `TorchML`, `MLUtils` |
| **Monitoring & display** | `EventDisplay`, `OnlineMonitoring` |
| **Constants & config** | `ConstBase/Align/`, `ConstBase/Calibration/`, `ConstBase/ChannelMap/`, `ConstBase/Geometry/` |
| **External libs** | `Database`, `Helmholtz` |
| **Dev / demo** | `Demo`, `ArtUtils` |

## art Services

See [Architecture](Architecture) for how services fit into the data-flow. To use
a service in your module, obtain a handle via `art::ServiceHandle`:

```cpp
#include "RunHistory/RunHistoryService.h"

art::ServiceHandle<runhist::RunHistoryService> rhs;
auto rh = rhs->RunHist();
std::cout << "Geometry file: " << rh->GeoFile()
          << "  run: " << rh->Run() << std::endl;
```

In `CMakeLists.txt`, link both the package library and its service library:

```cmake
build_plugin(MyReco "module"
  LIBRARIES PRIVATE
    ChannelMap
    ChannelMap_service
    RunHistory
    RunHistory_service
    art_root_io::TFileService_service
)
```

All services are configured via `Utilities/Services.fcl`.

| Service | Header | Role |
|---|---|---|
| `GeometryService` | `Geometry/service/GeometryService.h` | 3-D detector geometry; `Geo()` |
| `ChannelMapService` | `ChannelMap/service/ChannelMapService.h` | Electronics ↔ physical channel mapping |
| `MagneticFieldService` | `MagneticField/service/MagneticFieldService.h` | B-field at any 3-D position |
| `AlignService` | `Align/service/AlignService.h` | SSD alignment constants |
| `ChannelStateService` | `ChannelState/service/ChannelStateService.h` | Bad-channel masking |
| `DetGeoMapService` | `DetGeoMap/service/DetGeoMapService.h` | Fast geometry look-ups |
| `RunHistoryService` | `RunHistory/service/RunHistoryService.h` | Per-run conditions (geometry file, beam params) |

All services are configured via `Utilities/Services.fcl`.

## Utility libraries

| Library | Header | Key functions |
|---|---|---|
| `RecoUtils` | `RecoUtils/RecoUtils.h` | `ClosestApproach`, `findLine`, `getMomentum`, `findRecoAngle` |
| `MCUtils` | `MCUtils/MCUtils.h` | `findTruthAngle` |
| `ADCUtils` | `ADCUtils/ADCUtils.h` | `CalcBaseline`, `CalcCharge`, `CalcTime` |
| `NeuralNet` | `TorchML/NeuralNet.h` | `loadModel`, `predict` (LibTorch wrapper) |
| `AssociationUtil` | `ArtUtils/AssociationUtil.h` | art association helpers |
