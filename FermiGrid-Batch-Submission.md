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

# Join Our jobsub Group
To be able to submit jobs via the FermiGrid batch system you need to be a member of the `emphatic` FERRY group.

To request access to this group:
1. Submit a [SNOW ticket](https://fermi.servicenowservices.com/com.glideapp.servicecatalog_cat_item_view.do?sysparm_id=69cd40d76fddd2005232ce026e3ee41e&amp;sysparm_service=0b0edab06f9c12001265d15eae3ee42c&amp;sysparm_affiliation=) to the Batch Job Management group
2. The ticket should request membership of the `emphatic` FERRY group for batch job submission.  This is a change from the old group name at the experts' request!

# Get the software
1. Log in to any EMPHATIC GPVM like emphaticgpvm03.fnal.gov
2. Choose a working directory in /exp/emph/app/users/$USER  I'll call it WORKDIR in my instructions.  I usually create a new directory for each task I work on.
3. `cd WORKDIR && git clone https://github.com/EMPHATICSoft/emphprod.git`
4. Install emphaticsoft in WORKDIR too if you haven't already.  **Any changes to emphaticsoft you want to live on the grid have to be made here.**

# Submit a Test Job
Confirm that emphprod and your custom emphaticsoft area work correctly together.  This test generates a large Monte Carlo sample then produces a CAF file from it in two steps.

## Environment Set Up
`export JOBSUB_GROUP=emphatic`

## Job Submission Scripts
emphprod provides two job submission scripts:
* submitGenerator.sh: Good for generating new MC samples.  Submits jobs that take no input files to process.
* submitReconstruction.sh: Good for running reconstruction or generating CAF files.  Submits jobs that take exactly one input file to process.

Try running `bash WORKDIR/emphprod/emphgridutils/bin/generateMCJob.sh` with no arguments to see an explanation of how to run it.  `submitRecontruction.sh` will also give you an explanation if you run it with no arguments.

To test job submission, first run `submitGenerator.sh`:
1. Log in to an EMPHATIC GPVM to get a _new_ terminal with no environment set up.  Make sure you're in an Alma Linux 9 environment and have **not** started an SL7 container yet with `sl7-emph`.
2. `export JOBSUB_GROUP=emphatic`
3. cd WORKDIR
4. `bash emphprod/emphgridutils/bin/submitGenerator.sh emphprod/emphgridutils/bin/g4gen_template.fcl emphprod/emphgridutils/bin/generateMCJob.sh 100 #This make take a few minutes to save your working directory`
5. **Don't close this terminal yet.**  You will need the text it printed to get log files from your grid jobs.
5. Monitor your jobs' progress with `jobsub_q --user $USER` or better yet `watch -n 10 jobsub_q --user $USER`.  Use CTRL+C to exit `watch` when all jobs have finished.

## Viewing the Results
First, check the output of `jobsub_q --user $USER`.  If it talks about "held" jobs, then your grid jobs didn't work and need to be debugged.

Next, look for the output files.  Output simulation files go to `/pnfs/emphatic/persistent/users/${USER}/testSimulation` by default.  You should see directories with names like `job_42` with `.root` and other files in them if the grid jobs worked.

If your grid jobs didn't work, then the first step to debugging them is to retrieve log files.  If you still have the terminal that submitted your grid jobs, look for the text it printed at the end of `submitGenerator.sh`.  It has a job ID number that you can use with `jobsub_fetchlog`:

1. `jobsub_fetchlog JOBID #Fill in JOBID`
2. `tar -xf *.tar.gz #Untar the tarball file jobsub_fetchlog downloads`
3. TODO: Explain log file for a specific job

You can also find useful details about your grid jobs, sometimes including log files, by exploring [fifemon](https://fifemon.fnal.gov/monitor/d/000000116/user-batch-details?orgId=1&var-cluster=fifebatch&var-user=aolivier&from=0&to=1733961703553)

## Reconstruction

# Useful links
- [jobsub_lite](https://fifewiki.fnal.gov/wiki/Jobsub_Lite)
- [emphprod](https://github.com/EMPHATICSoft/emphprod): emphatic-specific tools for batch jobs/production
