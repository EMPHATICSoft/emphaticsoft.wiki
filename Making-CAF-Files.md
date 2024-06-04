The following process assumes that emphaticsoft has been initialized up to and including the command ```source /exp/emph/app/users/tbarbera/emphaticsoft/ups/setup_for_development -p```. Information for this process can be found the EMPHATICSoft GitHub page: https://github.com/EMPHATICSoft/emphaticsoft.

--------
Step 1
--------

Go to the ```/exp/emph/app/users/<username_for_user>/build/fcl``` directory

--------
Step 2
--------

Open ```CAFMaker.fcl``` and make ```GetMCTruth: false``` (if it is true). Save and close the file.

--------
Step 3
--------

In the same direcory, open ```prod_reco_ssdonly_caf_job.fcl```  and comment out ```physics.producers.cafmaker.GetMCTruth: false```

--------
Step 4
--------

To generate the caf file in any directory, use the command:

```art -c prod_reco_ssdonly_caf_job.fcl /exp/emph/data/users/lackey32/unpack1c/artdaq/<Run_number>/emphdata_v03_02a_r<Run_number>_s<SubRun_number>.artdaq.root```

For example, a particular run may be:

```art -c prod_reco_ssdonly_caf_job.fcl /exp/emph/data/users/lackey32/unpack1c/artdaq/2098/emphdata_v03_02a_r2098_s9.artdaq.root```

This produces a file named ```emphdata_v03_02a_r<Run_number>_s<SubRun_number>.artdata.ssdonly-caf.root``` which is the .caf file containing the analysis for the selected run.