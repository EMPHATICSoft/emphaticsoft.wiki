# EMPHATIC Production

This page lists production versions and data file locations on the EMPHATIC Ceph
storage at `/exp/emph/data/production/`.

For unpacking raw DAQ data into art ROOT files and CAFs, see
[Production: Unpacking the Data](Production-Unpacking-the-Data). For large-scale
batch processing, see [FermiGrid Batch Submission](FermiGrid-Batch-Submission).

---

## Prod7: v07.01.00

**Bugfixes:**

- Fixed ARICH info not being written to CAFs
- Various errata corrections

## Prod7: v07.00.00

**Major CAF structure changes:**

- Vertex reconstruction implemented
- CAF structure reorganised: tracks now organised within vertices (beam + secondary)
- Replaced flat track storage with vertex-based architecture

### Data

- Time-sync CAFs: `/exp/emph/data/users/abhattar/prod07.00.00CAFs/`

---

## Prod6: v06.00.00

- e26 software upgrade
- Time-sync unpacking

### Data — v06.00.00

- Sync-fix artdaq (Ceph): `/exp/emph/data/production/prod6/sync/<run_no>/`
- CAFs: `/exp/emph/data/users/abhattar/CAFs` and `/exp/emph/data/users/abhattar/laterCAFs`

### MC — v06.01.00

- artdaq (G4 + digitisation): `/exp/emph/data/production/prod6/mc/gen`
- CAFs: `/exp/emph/data/production/prod6/mc/caf`

---

## Prod5: v05.01

- `TRB3RawDigit` class version changed; required a new unpacking version
- Phase 1c as defined by emphprod v00.01
- Ceph location: `/exp/emph/data/production/prod5.01/artdaq/<run_no>/`
- Filename example: `emphdata_v05.01_r2408_s0016.artdaq.root`

SSD-only files:

- artdaqs: `/exp/emph/data/production/prod5.01/artdaq-ssdOnly/{phase1b,phase1c}/<run_no>/`
- CAFs: `/exp/emph/data/production/prod5.01/caf-ssdOnly/{phase1b,phase1c}/<run_no>/`

## Prod5: v05.00

- First iteration to unpack phase 1b and phase 1c including `TRB3RawDigit`
- Ceph location: `/exp/emph/data/production/prod5/artdaq/<run_no>/`
- Filename example: `emphdata_v05.00_r1011_s8.artdaq.root`

---

## Prod4

- Ceph location: `/exp/emph/data/production/prod4/artdaq/<run_no>/`
- Filename example: `emphdata_v04.00_r2323_s22.artdaq.root`

SSD-only artdaq files TBC.

---

## Prod3.2a

Phase 1c, runs 2000+.

- Ceph location: `/exp/emph/data/production/prod3.2a/artdaq/<run_no>/`
- Filename example: `emphdata_v03.02a_r2323_s22.artdaq.root`

SSD-only artdaq files (all SSD events, bypassing the full-system merge):

- Ceph location: `/exp/emph/data/production/prod3.2a/artdaq-ssdOnly/<run_no>/`
- Filename example: `emphssd_r2723_s1.artdaq.root`

---

## Prod2

June 2022: runs 1003–1386.

- Ceph location: `/exp/emph/data/production/prod2/artdaq/<run_batch>/<run_no>/`
  where `<run_batch>` ∈ {400, 500, 600, 1000, 1100, 1200, 1300}
- Filename example: `emphdata_v02.00_r1003_s1.artdaq.root`
