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
  