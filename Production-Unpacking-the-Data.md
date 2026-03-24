# Unpacking the Data

Unpacking converts raw binary DAQ output into ROOT files with structured detector
information, ready for hit reconstruction and analysis.

## Full-system unpacking (artdaq)

### Directory setup

Create the output directory in the production data area:

```bash
# In /exp/emph/data/production:
mkdir prod5.01
cd prod5.01
mkdir artdaq
```

Create a working directory, clone the software, and build:

```bash
# In your working directory (e.g. /exp/emph/app/users/<username>):
mkdir prod5.01
cd prod5.01
git clone https://github.com/EMPHATICSoft/emphaticsoft.git
git clone https://github.com/EMPHATICSoft/emphprod
```

Follow the standard build process ([Computing Access](Computing-Access) → build).

### Run the submission script

Copy the pre-configured local submission script from `emphprod/scripts/` into a
`prod/` subdirectory of your working directory:

```bash
cp emphprod/scripts/artdaq_submit_local_prod5.sh prod/
```

> **Note:** Several directory paths are hard-coded in the script — update them for
> your environment before running.

Launch in the background:

```bash
nohup ./artdaq_submit_local_prod5.sh > outputLogs.txt 2>&1 &
```

Monitor progress:

```bash
tail -f outputLogs.txt
ps aux | grep <your-username>
```

## SSD-only unpacking

Raw SSD data is written per FER (Front End Readout board). Every subrun produces
multiple files that must be merged before unpacking into art format.

> **Phase 1a note:** Ignore any references to splitting — all subruns for phase 1a
> went into a single file per FER.

### 1. Merge raw SSD FER files

Update the scripts in
[SSD_FERMerger](https://github.com/EMPHATICSoft/emphaticsoft/tree/main/SSD_FERMerger):

- Set `MERGER_INPUT_DIR` in `SSD_FERMerger/setup.sh` to the raw data location
  (e.g. `/exp/emph/data/raw/Mar2023/SSD/`).
- Check that `SSD_FERMerger/Merger.cc` has all FERs for the phase pushed onto the
  `stationNames` vector (phase 1b → up to `fer3Name`; phase 1c → up to `fer4Name`).

Get a list of run numbers:

```bash
ls /exp/emph/data/raw/<run-period>/SSD/OtsData/RawDataSaver0FER0* \
  | awk -F/ '{print $9}' \
  | awk -F_ '{print substr($2,4)}' \
  | sort -V | uniq > runNumbers.txt
```

Merge:

```bash
mkdir Merged
cd Merged
for run in $(cat runNumbers.txt); do Merger $run; done
```

### 2. Unpack merged SSD files

Regenerate the run list (not all merges will have succeeded):

```bash
ls Merged/Run* \
  | awk -F/ '{print $2}' \
  | awk -F_ '{print substr($1,4)}' \
  | sort -V | uniq > runNumbers.txt
```

Create output directories and unpack:

```bash
mkdir artdaq-ssdOnly
for run in $(cat runNumbers.txt); do mkdir artdaq-ssdOnly/$run; done

for run in $(cat runNumbers.txt); do
  cd <full-path-to>/artdaq-ssdOnly/${run}
  for file in $(ls <full-path-to>/Merged/Run${run}*); do
    art -c ssd2rawdigit_job.fcl $file
  done
  rm ssd2root*.root
done
```

### 3. Make SSD-only CAFs

```bash
mkdir caf-ssdOnly
for run in $(cat runNumbers.txt); do mkdir caf-ssdOnly/$run; done

for run in $(ls artdaq-ssdOnly); do
  cd <full-path-to>/caf-ssdOnly/${run}
  for file in $(ls <full-path-to>/artdaq-ssdOnly/${run}/*); do
    art -c prod_reco_ssdonly_caf_job.fcl $file
  done
done
```
