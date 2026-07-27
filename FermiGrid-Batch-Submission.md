# Introduction

## Scope

The [emphprod](https://github.com/EMPHATICSoft/emphprod) repository has [scripts](https://github.com/EMPHATICSoft/emphprod/tree/main/emphgridutils/bin) that submit `art -c` jobs to the Fermigrid.  The Fermigrid is an array of O(10000) CPU cores managed by Fermilab for experiments to use.  It doesn't yet provide any GPUs as of January 2025.  So, emphprod is suitable for **running our standard reconstruction and simulation software** when working with large data sets like **a whole year's worth of data**.

* This is a great tool for generating new Monte Carlo samples from scratch.  You can reconstruct them in the same job or defer reconstruction and CAF production until another job.
* This is a great tool for running reconstruction over large amounts of raw data or large Monte Carlo samples.  You'll need to make a list of input files to do that.
* This is a great tool for producing new CAF files.  But you'll need the right .fcl file and a list of input files to do it.
* If you want to train a machine learning model, consider Fermilab's [Elastic Analysis Facility](https://lss.fnal.gov/archive/2023/slides/fermilab-slides-23-303-ad-cms-csaid.pdf) or a GPU farm provided by one of our member institutions.
* If you want to run very large analysis programs over CAF files, you'll want to use jobsub directly instead of emphprod.  The scripts in emphprod/emphgridutils/bin may provide some hints about how to do that.  Once you get that working, please consider adding your analysis job submission scripts to emphprod so we can do more science together!

## Why We Need emphprod

The Fermigrid can only access software from `/cvmfs` and .root files from `/pnfs`.  All other files have to be copied.  This is handled by a high-throughput computing package called [HTCondor](https://htcondor.org/) which is very flexible and thus very complicated.  So a tool called [jobsub](https://jobsub.fnal.gov/) wraps around HTCondor for us at Fermilab.  jobsub knows how to submit shell scripts with custom code, but it doesn't know what [ART](https://art.fnal.gov/) is, and it doesn't know how to protect Fermilab's storage system from requests it can't fulfill.  emphprod solves these problems.  It submits EMPHATIC ART jobs reliably with attention to details about where code comes from and how to use Fermilab's disk systems safely.

# Join Our Group

To be able to submit jobs via the FermiGrid batch system you need to be a member of the `emphatic` virtual organization (VO).

To request membership:

1. Submit an [Affiliation/Experiment/Collaboration Membership Request](
https://fermi.servicenowservices.com/now/nav/ui/classic/params/target/com.glideapp.servicecatalog_cat_item_view.do%3Fv%3D1%26sysparm_id%3D9a35be8d1b42a550746aa82fe54bcb6f%26sysparm_link_parent%3Da5a8218af15014008638c2db58a72314%26sysparm_catalog%3De0d08b13c3330100c8b837659bba8fb4%26sysparm_catalog_view%3Dcatalog_default%26sysparm_view%3Dcatalog_default) to the Fermi Service Desk
2. Select **Add**
3. Under *Additional Affiliation* select `EMPHATIC`

# Get the software

1. Log in to any EMPHATIC GPVM like emphaticgpvm03.fnal.gov
2. Choose a working directory in /exp/emph/app/users/$USER  I'll call it WORKDIR in my instructions.  I usually create a new directory for each task I work on.
3. `cd WORKDIR && git clone https://github.com/EMPHATICSoft/emphprod.git`
4. Install emphaticsoft in WORKDIR too if you haven't already.  **Any changes to emphaticsoft you want to live on the grid have to be made here.**

# Submit a Test Job

Confirm that emphprod and your custom emphaticsoft area work correctly together.  This test generates a large Monte Carlo sample then produces a CAF file from it in two steps.

## Environment Set Up

`export JOBSUB_GROUP=emphatic`

If you are building payloads (tarballs of code and build) directly from local source/build directories (the default), also set:

`export EMPH_CODE_DIR=/path/to/emphaticsoft`

`export EMPH_BUILD_DIR=/path/to/emphaticsoft-build`

Alternatively, you can pass `--payload-tarball /path/to/emph_payload.tar.gz` to reuse an existing payload tarball.

## Get a token
Issue command to get token before submitting:

`htgettoken -a htvaultprod.fnal.gov -i emphatic`

## Job Submission Scripts

emphprod now provides one primary submission entry point with two modes:

* `submit_emph_art.py gen`: Good for generating new MC samples.  Submits jobs that take no input files to process.
* `submit_emph_art.py reco`: Good for running reconstruction or generating CAF files.  Submits jobs that take one input file per grid job from a list.

The canonical quick reference for options and examples is:
[Submission Script Quick Guide](Submission-Script-Quick-Guide)

Run `WORKDIR/emphprod/emphgridutils/bin/submit_emph_art.py --help` to see all submission options.

To test job submission, first run a smoke test with `submit_emph_art.py gen`:

1. Log in to an EMPHATIC GPVM to get a _new_ terminal with no environment set up.  Make sure you're in an Alma Linux 9 environment and have **not** started an SL7 container yet with `sl7-emph`.
2. `export JOBSUB_GROUP=emphatic`
3. cd WORKDIR
4. `emphprod/emphgridutils/bin/submit_emph_art.py gen emphprod/emphgridutils/bin/generateMCJob.sh --njobs 100 --run-number 2408 --first-subrun 1 --nEvts 1000 --smoke-test #This submits one real job with 3 events`
5. **Don't close this terminal yet.**  You will need the text it printed to get log files from your grid jobs.
6. Monitor your jobs' progress with `jobsub_q --user $USER` or better yet `watch -n 10 jobsub_q --user $USER`.  Use CTRL+C to exit `watch` when all jobs have finished.

Once smoke-test works, rerun without `--smoke-test` for full production statistics, and pass an explicit production output directory with `--output`.

For generator submissions, the default metadata behavior is now:

* `--run-number 2408`
* `--first-subrun 1`
* no `--subruns-per-run`, so run stays fixed
* `--nEvts 10` by default, or your chosen event count

That means all jobs keep the same run number by default, increment the subrun with `PROCESS`, and write `source.maxEvents` from `--nEvts`.  If you want both run and subrun to iterate, pass `--subruns-per-run N`; then the subrun increments within a run and the run increments after every `N` subruns.  Smoke tests still run only 3 events because the wrapper calls `art -n 3`.

## Viewing the Results

First, check the output of `jobsub_q --user $USER`.  If it talks about "held" jobs, then your grid jobs didn't work and need to be debugged.

Next, look for the output files.  In smoke-test mode, output simulation files default to `/pnfs/emphatic/scratch/users/${USER}/testSimulation` unless you pass `--output`.  For production runs, pass `--output` explicitly and choose either scratch (preferred for short-lived work) or persistent (for long-lived outputs).

If your grid jobs didn't work, then the first step to debugging them is to retrieve log files.  If you still have the terminal that submitted your grid jobs, look for the text it printed from `jobsub_submit`.  It has a job ID number that you can use with `jobsub_fetchlog`.

If you do not still have that terminal output, you can always recover the job ID from FIFE Monitoring (FIFEMON):

`https://fifemon.fnal.gov/monitor/d/000000167/user-batch-history?var-cluster=fifebatch&var-user=gsdavies&orgId=1&refresh=5m`

Replace `gsdavies` with your own username in that URL.  Then find the relevant submission in the history view and use its job ID with `jobsub_fetchlog`:

1. `jobsub_fetchlog JOBID #Fill in JOBID`
2. `tar -xf  *@jobsub04.fnal.gov.tgz #Untar the tarball file jobsub_fetchlog downloads`
3. You should now have a directory full of files with names like `basicSimulation.sh2025_01_02_144356dc7a0c62-ea7f-4f01-91a9-86bd1ae97af4cluster.17168059.95.out`

The .out files are what your job printed to stdout, like `mf::LogInfo()`, `std::cout`, or `printf()` in c++.  There are also .err files for stderr which usually tells you about shell commands that failed.  The first thing I look for is **`Art has completed and will exit with status 0.`**.  If that code is not 0, then your c++ code ran, but something went wrong.  If you don't get that message, then something is wrong with either input information or the submission script itself.

Common failure signatures:

* `phase1c_Unknown.gdml`: Geometry is being chosen from RunHistory, but run metadata did not resolve a target.  Use a run with valid RunHistory DB metadata or override `GeometryService` to use explicit `GDMLFile`.
* `Library specification "Geometry" does not correspond to any library in CET_PLUGIN_PATH`: service labels must match registered service names, e.g. `GeometryService`, `MagneticFieldService`, `RunHistoryService`.

You can also find useful details about your grid jobs, sometimes including log files, by exploring [fifemon](https://fifemon.fnal.gov/monitor/d/000000116/user-batch-details?orgId=1&var-cluster=fifebatch&var-user=aolivier&from=0&to=1733961703553)

## Reconstruction

Production experts may need to reconstruct large digitized MC or raw data samples before producing CAF files.  This is what `submit_emph_art.py reco` is designed to do.  It runs one job for each file in a list of input file names.  That list can come from regular expressions (`/path/to/*.root`) on the command line or from stdin.

1. `cd WORKDIR`
2. Create a file with a list of files to process: `find /pnfs/emphatic/persistent/users/$USER/testSimulation -name "testSimulation.root" > demoFileList.txt`
3. `./emphprod/emphgridutils/bin/submit_emph_art.py reco emphaticsoft/CAFMaker/prod_reco_caf_job.fcl --stdin < demoFileList.txt`
4. Wait for jobs to complete: `watch -n 10 jobsub_q --user $USER`
5. Check that jobs succeeded by looking for CAF files in `/pnfs/emphatic/persistent/users/$USER/testReconstruction/job_*/*.caf.root`

That `< demoFileList.txt` is a way to send a file's contents to stdin in bash.  You can also do this in one line by piping the output of `find` directly to `submit_emph_art.py reco`:

`find /pnfs/emphatic/persistent/users/$USER/testSimulation -name "testSimulation.root" | ./emphprod/emphgridutils/bin/submit_emph_art.py reco emphaticsoft/CAFMaker/prod_reco_caf_job.fcl --stdin`

A few other things to notice:

* For non-smoke submissions, `--output` is required.  For smoke-test submissions, output defaults to `/pnfs/emphatic/scratch/users/$USER/...`.  Output paths must be under `/pnfs/emphatic/scratch/users/...` or `/pnfs/emphatic/persistent/users/...`.
* Generator metadata is CLI-controlled: `--run-number`, `--first-subrun`, `--subruns-per-run`, and `--nEvts`.  The default is a fixed run with iterated subrun.
* `submit_emph_art.py gen` and `submit_emph_art.py reco` each build a payload tarball by default.  Running both back-to-back may repeat that packaging work unless you reuse `--payload-tarball`.
* `submitGenerator.sh` and `submitReconstruction.sh` still exist as temporary wrappers, but new usage should call `submit_emph_art.py` directly.

# Useful links

* [jobsub_lite](https://fifewiki.fnal.gov/wiki/Jobsub_Lite)
* [emphprod](https://github.com/EMPHATICSoft/emphprod): emphatic-specific tools for batch jobs/production
