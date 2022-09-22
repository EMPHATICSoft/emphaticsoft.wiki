Want to use an art Service?  Eg, if you need to use the ChannelMap, Geometry, MagneticField or RunHistory, then here's an example of what you need to do in your code:

```
#include <RunHistory/RunHistoryService.h>

...

art::ServiceHandle<runhist::RunHistoryService> rhs;
auto rh = rhs->RunHist(); // get a pointer to the actual RunHistory object
// now do something useful
std::cout << "Using " << rh->GeoFile() << " for the Geometry GDML file for run " 
          << rh->Run() << std::endl;
```
and in your CMakeLists.txt file in your package, be sure to include the libraries for both the package and service, eg:

```
build_plugin(MyReco "module"
  LIBRARIES PRIVATE
    RawData
    RecoBase
    ChannelMap
    ChannelMap_service
    RunHistory
    RunHistory_service
    art_root_io::TFileService_service
    messagefacility::MF_MessageLogger
    ROOT::Hist
)
```