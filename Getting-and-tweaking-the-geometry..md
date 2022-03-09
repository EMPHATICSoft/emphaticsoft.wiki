# Installing and tweaking the geometry. 
## Intro: brief review of the 3 interconnected frameworks. 
   Indeed, we do not have one framework, but 3 layered ones:
   * Root: bottom layer.  Our nominal geometry is composed in perl, ( see files in .../emphaticsoft/Geometry/gdml) and converted to a gdml file. This gdml file is then loaded in memory as a TGeoManager root object.  See .../emphaticsoft/Geometry/Geometry.h
   * art : Our event display, offline reconstruction, and probably other packages do use art services, and a basic one is the Geometry. See  .../emphaticsoft/Geometry/Geometry_service.h.  
   * emphaticsoft is our umbrella, in a layman sense, a framework. 
## Managing the geometry
   We obviously do need a reference version, and a volatile one, to establish our alignment or explore possible systematic uncertainties. So how do we change the geometry? Two (or more?) options comes to mind: 
###  Perl Scripting.
That is, always change the perl script hard-coded data, regenerate the gdml file, and run art using this new file. This is straightforward, but might be error prone, as the new information, say a small change in the Z location of a SSD plane, is buried in a lot of extraneous details, unrelated to the ongoing study. 
### A root file. 
Always, and forever, Got to have  those around, I am told with a good cup of coffee, and write new root code in the Geometry.cxx file. This option will be explored on this page.  
### At the level of art parameters, via the utility "fhicl"
  This is the "art" way, and this is the one documented here. Programming by example is appropriate here.  So let us suppose we find out the SSD detectors, assumed to be perfectly flat, are not perfectly aligned along our reference, Cartesian reference frame.  That is we have to introduce roll``, pitch and yaw angles for some (or all) SSD detectors. Such small numbers, expressed in radians, or degree, are properties of the class emph::geom::Detector.  This is a trivial extension to implement, for each Detector in the geometry file, we add three double, initialized to zero in the constructor:

`Detector::Detector() :
      fName(""), fPos(-1e6,-1e6,-1e6), fDz(-99999), fWidth(0.), fHeight(0.), fRoll(0.), fYaw(0.), fPitch(0.)`

 There are corresponding setters and getters in the   emph::geom::Detector

Let us focus on what we have to do at the level of C++, in Geometry_service.cxx  and in the fcl file. First, in the C++, Geometry package, in emph::geo::GeometryService class, we extend the functionality of the reconfigure method:

`void GeometryService::reconfigure(const fhicl::ParameterSet& pset)
    {
      if (fGeoFileName == std::string("none") ) { 
         fGeoFileName = pset.get< std::string >("GeoFileName");
	 return;
      }
      // 2nd time around.. Tweake it a bit.. but first, let us find out what we have.. 
      
      const double ssd1Pitch = pset.get<double>("SSD1_0_Pitch", 0.);
      if (std::abs(ssd1Pitch) > 1.0e-9) {
        for (std::vector<SSDStation>::iterator itSt = fGeometry->GetSSDStationBegin(); 
	                              itSt != fGeometry->GetSSDStationEnd(); itSt++) {
	  if (itSt->Name() == std::string("ssdStation1_phys")) {
	    std::cerr << " GeometryService::reconfigure, setting the pitch angle for detector 0 in station 1 to " 
	              << ssd1Pitch << std::endl;
	    if (itSt->GetNumSSDetector() > 0) { // This may fails, in early version of the code!! 
	      std::vector<Detector>::iterator itD = itSt->GetSSDetectorBegin();
	      itD->SetPitch(ssd1Pitch);
	    }
	  }			      
				     
        } // SSDStation in geometry. 
      }
      const double ssd3Yaw = pset.get<double>("SSD3_1_Yaw", 0.);
      //
      // etc....      `

   The geometry file name has been initialized to "none" in the constructor, such that this method can be called multiple time without having to overwrite the entire fGeometry data structure. On the second round, we improve (tentatively) improve the alignment by imposing a small pitch angle for Station 1, first detector.   

   A new fcl file needs to be created.  This GeometryTweaked1.fcl reads:

`BEGIN_PROLOG

   tweaked_geometry:
   {
      GeoFileName: "gdml/phase1-test.gdml"
      SSD1_0_Pitch : 0.001
   }

   END_PROLOG` 

 The default geometry is still the uncorrected one, phase1-test.gdml, but we added on correction. In the reconstruction, or, in the event display package, one can easily update the reference to this new geometry in the evd.fcl file:

`#include "GeometryTweaked1.fcl"

  process_name: EVD

  services:
  {
     ... 
    Geometry:  @local::tweaked_geometry#
    ....` 

 Note that the yaw angle for station 3, detector 1 has not been set in the tweaked geometry fcl file. The fhicl package has been intentionally constructed that, such on can give a default value for any given parameter, and, the user code skips over missing instance of such parameter.  So, to revert to the nominal geometry, no change in the C++ code is needed, and it will run as expected. 

 This has a drawback, though: if there is a typo in fcl file, the expected C++ variable will not be updated, and we will get it wrong. 

 In this (perhaps too lengthy) example, we created new data (2nd order correction, roll, pitch, etc..), but, of course we could update the existing data for the detectors, such as their positions. 

  ## Managing the aligned geometry. 

Suppose now we are more or less happy with the SSD alignment, and we want to make a real release, and go for production.  We have choices:

* We either create a new gdml file, with the update positions. Or.. 
* In the C++, in the Geometry.cxx,  we update the default values (with respect to the fcl) for all positions, 2nd order deltas, or angles, in the constructor of this class.  
* Create an agreed up fcl file, say GeomAlignmentPhase1April2023V6a.fcl, with all the correct value.   

  The first option has again the problem of "perl maintenance", too many irrelevant parameters. Yet, as this file is used in the simulation, and it is not easy to disentangle the Geant4 Geometry to GDML inerface, this is indeed the preferred solution. Note that a set of rotation angles will have probably need to be revised or introduced for the SSD. 

    The 2nd or 3rd option is only for systematic studies, or to establish the best alignment from data. 



   
  