Our simulation uses Geant4 (G4), and much of the code that interfaces the G4 libraries with the art framework is based on what was done for the NOvA experiment.

There are several packages related to the simulation:

* `SimulationBase`: contains a bunch of basic classes common to all simulations ("truth", "trajectory", "particle", etc.)
* `Simulation`: contains classes that are bit more experiment-specific
* `G4Base`: contains classes that are common to experiments using G4 (no art dependence)
* `G4EMPH`: contains the code that interfaces art with G4, and modules to create beam particles and track them through the spectrometer.
* `Digitization`: contains the art producers to convert G4 hits to raw digits so that simulation files can be treated like data.  
* `MCValidation`: a simple analysis module that is intended to validate the output of an art simulation job

To run a simulation job, execute the following:

```> art -c g4gen_job.fcl -n 10000```


