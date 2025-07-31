Let's start by focusing on run 2408, which involved a 120 GeV/c wide beam on a graphite target with the magnet in. We can make a text file containing the paths for each subrun of data:

```
$ ls /exp/emph/data/production/prod5.01/artdaq/2408/emphdata_v05.01_r2408_s00* > all2408.txt
```

We can run an art job over `all2408.txt` using `prod_reco_caf_job.fcl` in the CAFMaker directory. In one command, `prod_reco_caf_job.fcl` runs the following modules:

* DataQuality
* SpillInfo
* MakeSSDClusters
* MakeTrackSegments
* MakeSingleTracks
* SingleTrackAlignment
* CAFMaker

A Millepede-II binary file is created with the SingleTrackAlignment module. Before running `prod_reco_caf_job.fcl`, let's check the FHiCL file for these two flags:

```
  SevenOn:            false // if run number < 2179, this should be false
  Upstream:           true  // let’s just try aligning the sensors 
                               upstream of the magnet
```

Additionally, one must adjust `SevenOn` in MakeTrackSegments and MakeSingleTracks. In MakeSingleTracks, `PBeamTmp` should be changed to the incident beam momenta for the run.

We run `prod_reco_caf_job.fcl` with

```
$ art -c prod_reco_caf_job.fcl -S all2408.txt 
```

This creates
* `emphdata_v05.01_r2408_s0001.artdaq.caf.root`, a CAF 
* `emphdata_v05.01_r2408_s0032.artdaq_reco_cafmaker_hist.root`, a ROOT file containing histograms, and
* `m004.bin`, a binary file.

This binary file is also called a `mille` file since it is specifically written to be used in Millepede II. 

`pede` is designed as a stand-alone program that performs fits and determines the values for the global parameters. The required inputs are the binary files (`mille`) and (formatted) text files that provide steering information and (optionally) information about the initial values and status of the global parameters.

In Alignment/mp2 there are two steering files, `steer_upstream.txt` and `steer_downstream`. Copy both over to your Millepede-II build. In `steer_upstream.txt`, we write in the binary file `m004.bin` under `Cfiles`:

```
…
Cfiles
m004.bin
…
```

To run `pede`, do

```
$ ./pede steer_upstream.txt
```

Once pede completes successfully, the results are written in a file called `millepede.res`, where
* Column 1 = Parameter label
* Column 2 = Fitted parameter value (initial value + correction)
* Column 3 = Pre-sigma (default is zero)
* Column 4 = Correction
* Column 5 = Error on the correction if using inversion or diagonalization methods
* Column 6 = Global correlation