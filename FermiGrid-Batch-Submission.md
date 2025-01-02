# Introduction
## Scope
The [emphprod](https://github.com/EMPHATICSoft/emphprod) repository has [scripts](https://github.com/EMPHATICSoft/emphprod/tree/main/emphgridutils/bin) that submit `art -c` jobs to the Fermigrid.  The Fermigrid is an array of O(10000) CPU cores managed by Fermilab for experiments to use.  It doesn't yet provide any GPUs as of January 2025.  So, emphprod is suitable for **running our standard reconstruction and simulation software** when working with large data sets like **a whole year's worth of data**.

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
## Environment Set Up
`export JOBSUB_GROUP=emphatic`
## Job Submission Scripts
## Viewing the Results

# Submit Your Own Jobs
## Reconstruction
## Simulation

# Useful links
- [jobsub_lite](https://fifewiki.fnal.gov/wiki/Jobsub_Lite)
- [emphprod](https://github.com/EMPHATICSoft/emphprod): emphatic-specific tools for batch jobs/production
