# EMPHATIC Data Unpacking Guide 

This guide explains how to **unpack raw data** for the EMPHATIC experiment using the `artdaq_submit_local_prod5.sh` script.

---

## What is Unpacking?

Unpacking refers to converting raw binary data collected from the DAQ system into ROOT files with structured detector information. This enables downstream processing like hit reconstruction and analysis.

---

## Directory Setup

First, create a directory to store the unpacked data
```bash
mkdir prod5.01 #in /exp/emph/data/production
cd prod5.01 
mkdir artdaq
```
Next, create a directory and clone the EMPHATIC software:
```bash
mkdir prod5.01 #in your working directory like /exp/emph/app/users/abhattar
cd prod5.01
git clone https://github.com/EMPHATICSoft/emphaticsoft.git 
git clone https://github.com/EMPHATICSoft/emphprod
```

Follow standard process to build the EMPHATIC software

---

## Copy the Submission Script
Create a new directory **prod** in your working directory and copy the pre-configured local submission script from ```bash emphprod/scripts/artdaq_submit_local_prod5.sh ```

Some things are hard-coded, like directory path so you need to make changes there as needed. 

---

## Launch the Unpacking Job
Run in background with nohup:

```bash
nohup ./artdaq_submit_local_prod5.sh > outputLogs.txt 2>&1 &
```
Monitor output:
```bash
tail -f outputLogs.txt
```
Check if the job is running:
```bash 
ps aux | grep <your-username>
```

Edit and update the Production wiki with appropritate info: 
https://github.com/EMPHATICSoft/emphaticsoft/wiki/Production#prod5-v0501

---

## Unpacking and processing SSD-only data

The raw SSD data is written our per FER (Front End Readout board); every subrun will have multiple files that need to be merged together before they can be unpacked into the artdaq format. (Ignore any references in the code to splitting unless you're handling phase1a data, where all subruns went into a single file for each FER.)

### Merging raw SSD FER files

1. Update the scripts in [SSD_FERMerger](https://github.com/EMPHATICSoft/emphaticsoft/tree/main/SSD_FERMerger).
   * Update `MERGER_INPUT_DIR` in [SSD_FERMerger/setup.sh](https://github.com/EMPHATICSoft/emphaticsoft/blob/main/SSD_FERMerger/setup.sh) to point to the raw data location (eg. `/exp/emph/data/raw/Mar2023/SSD/`).
   * Check that the merging script, [SSD_FERMerger/Merger.cc](https://github.com/EMPHATICSoft/emphaticsoft/blob/main/SSD_FERMerger/Merger.cc), has all the FERs used in the phase pushed back to the `stationNames` vector. (phase1b goes up to fer3Name, 1c up to fer4Name)
1. Get a list of run numbers to merge.
   ```
   ls /exp/emph/data/raw/June2022/SSD/OtsData/RawDataSaver0FER0*|awk -F/ '{print $9}' |awk -F_ '{print substr($2,4)}'|sort -V |uniq > runNumbers.txt
   ```
1. Merge the FER files.
   ```
   mkdir Merged
   cd Merged
   for run in $(cat runNumbers.txt); do Merger $run; done
   ```

### Unpacking merged SSD files

1. Make a new run list (not all merges will have been successful).
   ```
   ls Merged/Run* | awk -F/ '{print $2}' | awk -F_ '{print substr($1,4)}' | sort -V|uniq > runNumbers.txt
   ```
2. Make run directories for output.
   ```
   mkdir artdaq-ssdOnly
   for run in $(cat runNumbers.txt); mkdir artdaq-ssdOnly/$run; done
   ```
3. Unpack raw files.
   ```
   for run in $(cat runNumbers.txt);
   do
      cd <full-path-to>/artdaq-ssdOnly/${run}
      for file in $(ls <full-path-to>/Merged/Run${run}*)
      do
         art -c ssd2rawdigit_job.fcl $file
      done
      rm ssd2root*.root
   done
   ```

### Make SSD-only CAFs
1. Make run directories for output as above.
   ```
   mkdir caf-ssdOnly
   for run in $(cat runNumbers.txt); mkdir caf-ssdOnly/$run; done
   ```
1. Run CAFMaker
   ```
   for run in $(ls artdaq-ssdOnly)
   do
      cd <full-path-to>/caf-ssdOnly/${run}
      for file in $(ls <full-path-to>/ardaq-ssdOnly/${run}/*)
      do
         art -c prod_reco_ssdonly_caf_job.fcl $file
      done
   done
   ```