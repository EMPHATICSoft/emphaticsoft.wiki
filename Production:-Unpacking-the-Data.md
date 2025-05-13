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
