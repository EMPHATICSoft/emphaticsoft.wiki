This is the landing page for EMPHATIC Production [more details forthcoming]

## Prod7: v07.01.00

**Bugfixes:**
- Fixed ARICH info not being written to CAFs
- Various errata corrections

## Prod7: v07.00.00

**Major CAF Structure Changes**
- Vertex reconstruction implementation 
- CAF structure reorganized: tracks now organized within vertices (beam + secondary)
- Replaced flat track storage with vertex-based architecture

### Data 
- time sync CAFS: /exp/emph/data/users/abhattar/prod07.00.00CAFs/

## Prod6: v06.00.00
- e26 software upgrade
- time sync unpacking
### Data -- v06.00.00
- sync-fix artdaq ceph location: `/exp/emph/data/production/prod6/sync/<run_no>/`
- CAFs: `/exp/emph/data/users/abhattar/CAFs` and `/exp/emph/data/users/abhattar/laterCAFs`
### MC -- v06.01.00
- artdaq (g4 + digitization): `/exp/emph/data/production/prod6/mc/gen`
- CAFs: `/exp/emph/data/production/prod6/mc/caf`
   - https://github.com/EMPHATICSoft/emphprod/blob/main/emphproduction/scripts/prod_reco_caf_prod6.01_job.fcl

## Prod5: v05.01
- TRB3RawDigit class version changed. Needed another version for unpacking!
- Phase 1c as defined by emphprod v00.01
- ceph location: `/exp/emph/data/production/prod5.01/artdaq/<run_no>/`
- Filename example: `/exp/emph/data/production/prod5.01/artdaq/2408/emphdata_v05.01_r2408_s0016.artdaq.root`

SSD-only files:
- artdaqs: `/exp/emph/data/production/prod5.01/artdaq-ssdOnly/{phase1b,phase1c}/<run_no>/`
- CAFs: `/exp/emph/data/production/prod5.01/caf-ssdOnly/{phase1b,phase1c}/<run_no>/`

## Prod5: v05.00
Likely multiple versions. 
- v05.00 will be the first iteration to unpack phase1b and phase1c including TRB3RawDigit class.
- ceph location: `/exp/emph/data/production/prod5/artdaq/<run_no>/`

Filename example: `/exp/emph/data/production/prod5/artdaq/1011/emphdata_v05.00_r1011_s8.artdaq.root`
## Prod4

Fourth EMPHATIC data production

* pnfs location: coming soon...

* ceph location: `/exp/emph/data/production/prod4/artdaq/<run_no>/`

Filename example: `/exp/emph/data/production/prod4/artdaq/2323/emphdata_v04.00_r2323_s22.artdaq.root`

SSD-only artdaq files TBC

***

## Prod3.2a

Third EMPHATIC data production, for phase1c, runs 2000 + 

* pnfs location: coming soon...

* ceph location: `/exp/emph/data/production/prod3.2a/artdaq/<run_no>/`

Filename example: `/exp/emph/data/production/prod3.2a/artdaq/2323/emphdata_v03.02a_r2323_s22.artdaq.root`

SSD-only artdaq files (current unpacking drops many SSD events when merging with the other DAQ systems, these files should have all the SSD events):
* ceph location: `/exp/emph/data/production/prod3.2a/artdaq-ssdOnly/<run-no>/`

Filename example: `/exp/emph/data/production/prod3.2a/artdaq-ssdOnly/2723/emphssd_r2723_s1.artdaq.root`

***

## Prod2

Second EMPHATIC data production represents June 2022: Run 1003 – 1386

* pnfs location: coming soon...

* ceph location: `/exp/emph/data/production/prod2/artdaq/<run_batch>/<run_no>/`

where <run_batch> = 400, 500, 600, 1000, 1100, 1200, 1300
Filename example: `/exp/emph/data/production/prod2/artdaq/1000/1003/emphdata_v02.00_r1003_s1.artdaq.root`

