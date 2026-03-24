# Making CAF Files

The following process assumes that emphaticsoft has been initialized. See
[Computing Access](Computing-Access) for setup instructions.

For the full production CAF workflow (including unpacking), see
[Production: Unpacking the Data](Production-Unpacking-the-Data).

## Steps

### 1. Go to your build FCL directory

```bash
cd /exp/emph/app/users/<username>/build/fcl
```

### 2. Disable MC truth (for data)

Open `CAFMaker.fcl` and set:

```fcl
GetMCTruth: false
```

### 3. Update the job FCL

In the same directory, open `prod_reco_ssdonly_caf_job.fcl` and comment out:

```fcl
# physics.producers.cafmaker.GetMCTruth: false
```

### 4. Run the CAF job

```bash
art -c prod_reco_ssdonly_caf_job.fcl \
  /exp/emph/data/production/<prod>/<run_no>/emphdata_<ver>_r<run>_s<subrun>.artdaq.root
```

This produces `emphdata_<ver>_r<run>_s<subrun>.artdata.ssdonly-caf.root`.

For current production file locations, see the [Production](Production) page.
