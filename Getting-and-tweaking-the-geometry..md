# Installing and tweaking the geometry. 
## Intro: brief review of the 3 interconnected frameworks. 
   Indeed, we do not have one framework, but 3 layered ones:
   * Root: bottom layer.  Our nominal geometry is composed in perl, ( see files in .../emphaticsoft/Geometry/gdml) and converted to a gdml file. This gdml file is then loaded in memory as a TGeoManager root object.  See .../emphaticsoft/Geometry/Geometry.h
   * art : Our event display, offline reconstruction, and probably other packages do use art services, and a basic one is the Geometry. See  .../emphaticsoft/Geometry/Geometry_service.h.  
   * emphaticsoft is our umbrella, in a layman sense, a framework. 
## Managing the geometry
   We obviously do need a reference version, and a volatile one, to establish our alignment or explore possible systematic uncertainties. So how we change the geometry? Two (or more?) options comes to mind: 
###  Perl Scripting.
That is, always change the perl script hard-coded data, regenerate the gdml file, and run art using this new file. This is straightforward, but might be error prone, as the new information, say a small change in the Z location of a SSD plane, is buried in a lot of extraneous details, unrelated to the ongoing study. 
### A root file. 
Always, and forever, Got to have  those around, I am told with a good cup of coffee, and write new root code in the Geometry.cxx file. This option will be explored on this page.  
### At the level of art parameters, via the utility "fhicl"
  This is the "art" way, and this is the one documented here. Programming by example is appropriate here.  So let us suppose we find out the SSD detectors, assumed to be perfectly flat, are not perfectly aligned along our reference, Cartesian reference frame.  That is we have to introduce roll, pitch and yaw angles for some (or all) SSD detectors. Such small numbers, expressed in radians, or degree, are properties of the class emph::geom::Detector.  This is a trivial extension to implement, so let us focus on what we have to do at the level of C++, in Geometry_service  and in the fcl file. 
   
