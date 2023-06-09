# Analyzing EMPHATIC data

Several neutrino oscillation experiments use CAFAna in some form, or rather they produce CAFs (Common Analysis Files) that are conventional ntuples containing ROOT TTrees. Backend code for producing CAFs is written in C++ and analysis of these `*.caf.root` files is user-driven via simple ROOT macros or even at the ROOT command prompt.

[CAFAna](https://github.com/cafana ) is the umbrella name for the analysis framework from which emphatic CAF analysis is derived. EMPHATIC uses the functionality for producing the flat ntuples by way of the CAFMaker module. This module fills the CAF trees as dictated by the primary top-level object, StandardRecord. 
In turn, StandardRecord. The main component of technology utilized from the CAFAna framework is the [SRPRoxy](https://github/com/cafana/SRProxy) sub-package. SRProxy ensures that the full record is never instantiated, and only the fields referenced in the analysis are read from the CAF file.

## Producing CAFs

In order to produce a CAF file one needs to have an input ROOT file that contains at least some fundamental `art` objects; preferably reconstructed objects as we develop more code.

`% art -c cafmaker_job.fcl <input-file> -o <output-file>`




- If you haven't already follow the README instructions located at https://github.com/EMPHATICSoft/emphaticsoft#setting-up to 
  
   set up the code for the first time on emphaticgpvm01.fnal.gov
  
- Make sure to clone newest version of git repository, and build  

-  go to: 'emphaticsoft/StandardRecord/'
- make copies of SRARing.cxx  and SRAing.h (Example: SRSSDClust.cxx and SRSSDClust.h)

going into .cxx file (SRSSDClust.cxx)
- replace every instance of ARing with SSDClust (lines 2,7,11,21, and 26)
- For simplicity of the demo, we'll only fill average strip for the SSDCluster 
- (dont think this point is needed, since no edits are made here)  since SSDClusters don't have the same info as ARings do in them, we have to go back to line 89 of: MakeSSDClusters_module.cc (located at: /emphaticsoft/SSDReco) where the SSDCluster vector is being produced, which is what we want to build, and put into our TTree
- If you want to see all of the information SSDCluster holds, go to the header file: /emphaticsoft/RecoBase/SSDCluster.h
- add avgstrip(std::numeric_limits<float>::signaling_NaN()) and delete the rest in namespace caf (lines 13-16)
- delete lines 28 and 29 and replace with avgstrip = -5; 

going on to the header file (SRSSDClust.h)
- replace every instance of ARing with SSDClust (lines 2,4,5,12,15,16, and 27)
- add avgstrip as a float value (basically replacing radius) and delete the rest (lines 18-20)
- can also delete #include "StandardRecord/SRVector3D.h" since that is not being used here

- make copies of SRARingBranch.cxx and SRARingBranch.h (SRSSDClustBranch.cxx and SRSSDClustBranch.h)

- going into: SRSSDClustBranch.cxx
- replace every instance of ARing with SSDClust  (lines 2,3,7,12,18, and 23)
- replace narich with nclust (lines 13, and 25)
- replace arich with clust (line 25)

- going into: SRSSDClustBranch.h
- replace every instance of SRARing with SRSSDClust  (lines 2,4,5,6,13,16,17,19, and 28) 
- replace narich with nclust (line 20)
- replace arich with clust (line 19)

- going into: StandardRecord.h
- There are currently two branches, which are the header branch (holds run and sub run info, located at: StandardRecord/SRHeader.h ) and the ARing branch (holds # of hits, radius of Aring, located at: StandardRecord/SRARing.h) 
- This is all info that we would have already filled when running the reco module, then CAF fills the branch with the info that the algorithm returned, so very much dependent on reco modules   
- To make a new CAF:
- add: #include "StandardRecord/SRSSDClustBranch.h" after line 15
- add  SRSSDClustBranch cluster; to public class after line 32
- since we've introduced a new class, we have to introduce the defined new class to the classes_def.xml file

- going into: classes_def.xml
- copy SRAring and SRAringBranch sections and change the names 
- get rid of class version =10 checksum line bc build takes care of that

- go to build directory and run ninja 
- should get error, the first time you build, but this is expected, build again
- go back to classes_def.xml (located at /emphaticsoft/StandardRecord) and you can see that a check sum line was added for SSDClust and SSDCLustBranch

these are all the necessary changes to emphaticsoft/StandardRecord



- Moving on to CAFMaker (located at: emphaticsoft/CAFMaker) 

- going into: CAFMaker_module.cc    
- Add RecoBase header file in // emphaticsoft includes section (line 44). Example: add line  #include "RecoBase/SSDCluster.h" 
-  Going to the producer section (lines 160-208), commenting out the // Get ARing info from ARichReco section (lines 188-199), and replacing with a section that gets the info you need. 
	- Example:     
	- // Get SSDClust info from SSDReco/MakeSSDClusters_module.cc
	-     art::Handle< std::vector <rb::SSDCluster> > clusterv;
	-     GetByLabelStrict(evt, fParams.SSDClustLabel(), clusterv);
	-     std::vector<rb::SSDCluster> ssdclusters;
	-     if(!clusterv.failedToGet()) ssdclusters = *clusterv;
	- 
	-     for (unsigned int clusterId = 0; clusterId < ssdclusters.size(); ++ cluster$
	-       rec.cluster.clust.push_back(SRSSDClust());
	-       SRSSDClust& srSSDClust = rec.cluster.clust.back();
	- 
	-       srSSDClust.avgstrip = ssdclusters[clusterId].AvgStrip();
	-     } // end for clusterId

- going into: CAFMaker.fcl
- add SSDClustLabel: "ssdclustreco" line after line 9

- going into: CAFMakerParams.h
- add    Atom<string> SSDClustLabel    {Name("SSDClustLabel")};  after line 28 

- going into: CMakeLists.txt
- add RecoBase after line 20
- add RecoBase after line 46

- going into: prod_reco_caf_job.fcl 
- add #include "Geometry.fcl" after line 2
- add #include "MakeSSDClusters.fcl" after line 6  (i added SSDCalibration.fcl for SSD hits, is this right or should I make a fcl file isn SSDReco called MakeSSDHits.fcl or something completly diffrent?)
- add Geometry:   @local::standard_geometry after line 17
- add   ssdclusts: @local::standard_ssdclust  to producers after line 41
- add ssdclusts to analyzers in line 47 ( makecaf:   [ arichreco, ssdclusts, cafmaker ] )
- comment out lines 48-54
- since MakeSSDClusters.fcl has FillTTree set to true add ( physics.producers.ssdclust.FillTTree false ) after line 56 
- which is a way to hardcode an override
- ideally what you do is you make a new configuration in MakeSSDClusters.fcl so set the standard to false so it doesn't fill the tree and then make the new configuration called debug_ssdclust: and then say FillTTree: true and then if you wanted to run that in your fcl you would change  ssdclusts: @local::standard_ssdclust  in producers to  ssdclusts: @local::debug_ssdclust
- add (physics.producers.ssdclusts.CheckDQ: false) so it doesn't check the Data Quality

- no changes made to cafmaker_job.fcl , classes.h , classes_def.xml 

 *****need to make sure JP or GD say this is correct***

edit geometry fcl file  (located at: emphaticsoft/Geometry/service)
- change line 5 to:  GeoFileName: "gdml/phase1c.gdml"

  