# Analyzing EMPHATIC data

Several neutrino oscillation experiments use CAFAna in some form, or rather they produce CAFs (Common Analysis Files) that are conventional ntuples containing ROOT TTrees. Backend code for producing CAFs is written in C++ and analysis of these `*.caf.root` files is user-driven via simple ROOT macros or even at the ROOT command prompt.

[CAFAna](https://github.com/cafana ) is the umbrella name for the analysis framework from which emphatic CAF analysis is derived. EMPHATIC uses the functionality for producing the flat ntuples by way of the CAFMaker module. This module fills the CAF trees as dictated by the primary top-level object, StandardRecord. 
In turn, StandardRecord. The main component of technology utilized from the CAFAna framework is the [SRPRoxy](https://github/com/cafana/SRProxy) sub-package. SRProxy ensures that the full record is never instantiated, and only the fields referenced in the analysis are read from the CAF file.

## Producing CAFs

In order to produce a CAF file one needs to have an input ROOT file that contains at least some fundamental `art` objects; preferably reconstructed objects as we develop more code.

`% art -c cafmaker_job.fcl <input-file> -o <output-file>`

If you haven't already follow the README instructions located at https://github.com/EMPHATICSoft/emphaticsoft#setting-up to set up the code for the first time on emphaticgpvm01.fnal.gov
  
Make sure to clone newest version of git repository, and build  

Go to `emphaticsoft/StandardRecord/` 

- make copies of SRARing.cxx , SRARing.h , SRARingBranch.cxx and SRARingBranch.h (Example: SRSSDClust.cxx , SRSSDClust.h , SRSSDClustBranch.cxx and SRSSDClustBranch.h). 

Going into .h file (SRSSDClust.h)
- replace every instance of `ARing` with `SSDClust` (lines 2,4,5,12,15,16, and 27)
- change the variables in the public class (lines 18-20) and replace with variables you are looking for

Going into .cxx file (SRSSDClust.cxx)
- replace every instance of `ARing` with `SSDClust` (lines 2,7,11,21, and 26)
- For simplicity of the example, we'll only fill average strip for the SSDCluster 
- add `avgstrip(std::numeric_limits<float>::signaling_NaN())` and delete everything else in `namespace caf` (lines 12-16)
- delete lines 28 and 29 and replace with `avgstrip = -5`;  

Going into Branch.h file (SRSSDClustBranch.h)
- replace every instance of `SRARing` with `SRSSDClust` (lines 2,4,5,6,13,16,17,19, and 28) 
- replace `arich` with `clust` (line 19)
- replace `narich` with `nclust` (line 20)

Going into Branch.cxx file (SRSSDClustBranch.cxx)
- replace every instance of ARing with SSDClust  (lines 2,3,7,12,18, and 23)
- replace `narich` with `nclust` (lines 13, and 25)
- replace `arich` with `clust` (line 25)

Going into StandardRecord.h
- add: `#include "StandardRecord/SRSSDClustBranch.h"` (after line 15)
- add  `SRSSDClustBranch cluster;` to public class (after line 32)

Going into StandardRecord.cxx
-add `cluster()` (after line 8)

Going into classes_def.xml
- copy SRAring and SRAringBranch sections and change the names 
- get rid of `<version ClassVersion="..." checksum=".."/>`  line because build takes care of that

Go to build directory 
- run `ninja` 
- should get error, the first time, but this is expected, run `ninja` again
- if you go back to classes_def.xml , you can see that a check sum line was added for SSDClust and SSDCLustBranch

These are all the necessary changes to `emphaticsoft/StandardRecord` 

Go to `emphaticsoft/CAFMaker`

Going into CAFMaker.fcl
- add `SSDClustLabel: "ssdclusts" ` (after line 9)

Going into CAFMakerParams.h
- add    `Atom<string> SSDClustLabel    {Name("SSDClustLabel")}; ` (after line 28)

Going into CMakeLists.txt

-Add `RecoBase` to `art_make_library` and `simple_plugin` sections (after lines 20 and 46)  

-If raw data is needed, add `RawData` to these sections as well

Going into CAFMaker_module.cc    
- Add RecoBase header file in // emphaticsoft includes section (line 44). Example: add line  `#include "RecoBase/SSDCluster.h" `
- Copy // Get ARing info from ARichReco section (lines 186-189)
- Paste below (line 190) 
-Replace `ARICHFiller` with `ClusterFiller`
-Replace `arichf` with `clustf`
-Replace `ARingLabel()` with `SSDClustLabel()`
-Add `#include "CAFMaker/SSDClustsFiller.h" ` in // CAF filler includes section (line 51)

Going into prod_reco_caf_job.fcl 
- add `#include "MakeSSDClusters.fcl" ` (after line 6) 
- add `ssdclusts: @local::standard_ssdclust ` to producers (after line 41)
- add ssdclusts to analyzers in line 47 should now be `makecaf:   [ arichreco, ssdclusts, cafmaker ]`
- add `physics.producers.ssdclust.FillTTree: false` (after line 56) to hardcode an override
- add `physics.producers.ssdclusts.CheckDQ: false` so it doesn't check the Data Quality

-Copy ARICHFiller.h and ARICHFiller.cxx 

-Go into Filler.h file (ex: SSDClustsFiller.h)
-Replace `ARICHFILLER` with `SSDClustsFILLER` (lines 5,6,25)
-Replace `ARICHFiller` with `SSDClustsFiller` (lines 2,13)

-Go into Filler.cxx file (ex: ClusterFiller.cxx)
-Replace ARICHFiller with  ClusterFiller (lines 2,14)
-Add #include "CAFMaker/ClusterFiller.h" (after line is 6)
-If raw data is needed, add: #include "RawData/SSDRawDigit.h" (after line 8 )
-Replace `ARing` with `SSDCluster` (line 16,26)
-Replace `arv` with `clusterv` (line 16,18,20,22,27)
-Replace `arings` with `ssdclusters` (line 26,27,29)
-Replace `ringId` with `clusterId` (lines 29, 34)
-Replace `ring` with `cluster` (lines 30,31)
-Replace `arich` with `clust` (line 30,31)
-Replace `SRARing` with `SRSSDClust` (lines 30,31)
-Replace `srARing` with `srSSDClust` (line 31)
-In line 33,  change  `srARing` to `srSSDClust`, `arings` to `ssdclusters`, `ringId` to `clusterId`, and replace `nhit` and `Nhits()` with your variable.
-**Repeat this line for all of the leaves you need to create!!**
 
** *If using phase 1c data*  **

Go to `emphaticsoft/Geometry/service`
- change line 5 to `GeoFileName: "gdml/phase1c.gdml" ` in file Geometry.fcl


need to generate MC data to compare to real 