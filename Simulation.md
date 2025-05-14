Our simulation uses Geant4 (G4), and much of the code that interfaces the G4 libraries with the art framework is based on what was done for the NOvA experiment.

There are several packages related to the simulation:

* `SimulationBase`: contains a bunch of basic classes common to all simulations ("truth", "trajectory", "particle", etc.)
* `Simulation`: contains classes that are bit more experiment-specific
* `G4Base`: contains classes that are common to experiments using G4 (no art dependence)
* `G4EMPH`: contains the code that interfaces art with G4, and modules to create beam particles and track them through the spectrometer.
* `Digitization`: contains the art producers to convert G4 hits to raw digits so that simulation files can be treated like data.  
* `MCValidation`: a simple analysis module that is intended to validate the output of an art simulation job

## Running the simulation

"Running" the simulation is a multistep process where we:
1. Generate an incoming beam particle with momenta and positions randomly generated from some probability distribution function (PDF). Currently the code for this lives in `G4EMPH/BeamGen_module.cc` and is configured via `BeamGen.fcl`. (Note: units of BeamGen.fcl are cm and GeV.)
2. Propagate the beam particle through our spectrometer, including a nuclear target if there is one, tracking and recording positions and energy loss of all particles as they traverse our "active" detectors (eg, silicon strips).  We rely on Geant4 for this, and the code that does this lives in `G4EMPH/G4Gen_module.cc` and is configured via `G4Gen.fcl`.
3. Convert the energy loss in an active detector to a "digital hit" that looks just like what one sees in real data.  This process is called "digitization", and typically custom code written by the experiment.  Typically each detector requires its own digitization code; currently there exists only digitization for the SSDs in the `Digitization` package.

Steps one and two have been combined into a single job:

```> art -c g4gen_job.fcl -n 1000```

Note that our current approach is to create simulation files for a single particle type since it is not clear if we need the more complicated approach of mixing particles in our simulation files.

We intend that our simulation files will have "real conditions", that is, mimic the actual conditions (spectrometer configuration, target, hot/dead channels, etc.) of the experiment for a given run and subrun.  Again, this will make systematic uncertainty assessment easier down the line.  Therefore the simulation files are generated with a run and subrun number, currently configured in the `g4gen_job.fcl` file.

The next step is to run the digitizer.  If the previous step creates a file named `emphmc_2001_1.root` (remember, you can control the output file name), then:

```> art -c digitization_job.fcl emphmc_2001_1.root```

You may now proceed to run any of our reconstruction, online monitoring, or analysis code on the output file of this last process, just as you would data.  That is, of course, only true if your detector has been fully simulated in the previous steps.

Process for running ART simulation:

--------

Step 1

---------
Go to ```build/fcl/g4gen_job.fcl``` and make changes on ```firstRun: <run number>``` and ```firstSubRun: <subrun number>```

This controls how the run is numbered to differentiate datasets.

--------

Step 2

---------

```art -c g4gen_job.fcl -n 1000```

This will produce the file 'emphmc_r<run number>_s<subrun number>.root' containing the hits based on a GEANT4 simulation with the inputted probability distribution function (PDF). The file contains a pre-selected PDF which can be substituted.

Several text files will also be created logging the steps contained within the command. To obtain the final simulation results, these text files are not necessary.

--------

Step 3

---------

```art -c digitization_job.fcl emphmc<run number>_s<subrun number>.root```

This will produce the file ```emphmc_r<run number>_s<subrun number>dig.root file```. 

--------

Step 4

---------

```art -c makearichcluster_job.fcl emphmc<run number>_s<subrun number>dig.root```

This will produce the file ```emphmc_r<run number>_s<subrun number>dig.arichcluster.root file```. 

--------

Step 5

---------

Go to ```prod_reco_caf_job.fcl``` (contained within the "fcl" directory within the "build" directory and make ```physics.producers.cafmaker.GetMCTruth: true```

This can remain set to "true" for art simulations. "false" is reserved for conversion from binary to .caf files.

Within the same directory, go to ```prod_reco_ssdonly_caf_job.fcl``` and make physics.producers.cafmaker.GetMCTruth: false

This can remain set to "false". The line will be commented out for binary to .caf conversions.

--------

Step 5

---------

Return to the directory containing the simulation files.

```art -c prod_reco_caf_job.fcl emphmc_r<run number>_s<subrun number>dig.root```

This will produce ```emphmc_r<run number>_s<subrun number>dig.caf.root```

All results of the simulation are contained within the caf file. With this step, the simulation is complete.