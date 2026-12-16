# EMPHATIC Production

This page lists production versions and data file locations on the EMPHATIC Ceph
storage at `/exp/emph/data/production/`.

For unpacking raw DAQ data into art ROOT files and CAFs, see
[Production: Unpacking the Data](Production-Unpacking-the-Data). For large-scale
batch processing, see [FermiGrid Batch Submission](FermiGrid-Batch-Submission).

---

## Prod7: v07.04.00

Full re-unpack of Phase 1b and Phase 1c with the new time sync (PR #338) and the fixed SSD merger. emphprod is tagged v01.02.00 with it.

**Changes:**

- **Time sync:** rewritten (PR #338). CAEN, TRB3 and SSD data are matched by time. New sync-quality products per subrun, board and event (`SyncQuality`, `BoardSync`, `EventSync`). Reading these files needs v07.04.00 or later.
- **SSD merger:** boards are lined up by absolute trigger number. The old merger shifted whole boards by one or more events in 1 518 of 11 926 Phase 1c subruns (12.7 %). It also lost the upper timestamp bits at file starts; that's fixed too.
- **Event building:** attaches the closest board frame (fixes the `iB-1` bug of v07.02/v07.03).
- **CAEN resets:** a board reset mid-spill is found and re-anchored (flags `CAENReset` / `CAENResetUnpinned`).
- **SSD product:** written only for events with SSD digits.

### Data — v07.04.00

- **artdaq (Ceph):** `/exp/emph/data/production/prod7.04/artdaq/<run_no>/` (art file, `daq2root_<run>_<sub>.root`, logs). Example: `emphdata_v07.04.00_r2408_s0001.artdaq.root`.
- **Merged SSD input:** `/exp/emph/data/production/prod7.04/ssdMerged/<run_no>/`. Use these, not older merges.
- **Subrun lists** by phase and good-run class: `/exp/emph/data/production/prod7.04/lists/` (`1b_good.txt`, `1c_questionable.txt`, …).
- **PROVENANCE.txt** in the top folder: build commit, tag, dates.

**Coverage:** 18 411 subruns (Phase 1b 7 029, Phase 1c 11 382), every good-run class. No Phase 1a. Subruns without a raw art file aren't unpacked (253 in the Phase 1c bad class, plus 2297 s23).

### Notes for analysts

- **Sync cut:** `synccomplete` is false for spills with lost or unpinned data. Cutting on it drops every spill with a CAEN reset.
- **Two triggers, one SSD frame:** when a second trigger comes within ~1.4 µs (~8 % of Phase 1c events), the first event gets the whole SSD frame with both particles' hits, and the second gets none. No flag yet; use `dtNextTrigger` / `dtPrevTrigger` (`EventSync`) < ~1400 ns.
- **No SSD data:** runs 2379-2382 and 2720-2722 have no merged SSD files. They're in `artdaq-noSSD/<run_no>/` (V1720 + TRB3 only).
- **No TRB3:** Phase 1b special runs 1359-1366 (SSD calibration) have no TRB3 readout (flag `TRB3Missing`).
- **Near-empty subruns:** 600 subruns have 0-9 events (beam off). All are flagged (`SeedFailed` / `SSDNotSynced` / `TRB3ToNeighbour`); skip them by flag or with the good-run list.
- **V1720 trigger counters:** can step by ±1 on one board mid-spill at high rate (72 Phase 1c spills). The data are still paired correctly by time; no cut needed.

## Prod7: v07.03.00

Phase 1c good subruns, unpacked with the v07.02/v07.03 time sync.

### Data — v07.03.00

- **artdaq (Ceph):** `/exp/emph/data/production/prod7.03/artdaq/<run_no>/` (175 runs, 2064-2723). Example: `emphdata_v07.03.00_r2408_s0001.artdaq.root`.
- **Graphite runs missing from prod6** are in here: 2142 s24-52, 2144 s1-34, 2146 s1-18, 2693 s1-4, 2696 s1-3.

### Known issues (fixed in v07.04.00)

- **SSD board shifts:** the old SSD merger shifted whole boards by events in ~13 % of subruns. The good-run list doesn't flag these.
- **Event building:** attaches index `iB-1`, so ~0.2 % of board frames are duplicated or lost at high rate (~0.05 % at low rate).
- **SSD product:** written into every event, also without SSD digits.
- **SSD timing:** SSD frames more than ±100 ns off the trigger aren't attached (several % of SSD frames at high-rate 120 GeV).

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

### Notes — v06.00.00

- **Time sync:** first production with the time-sync step (CAEN, TRB3 and SSD matched in time).
- **Quality score:** per subrun, the fraction of events with all three streams × the syncable fraction. Subruns above 0.9 were kept (69.7 % of the Phase 1c good subruns processed) and copied to `prod6/sync/`.
- **Not processed:** subruns with fewer than 1 000 events (the calibration used the first 1 000), and graphite runs 2142, 2144, 2146, 2693, 2696 (they're in prod7.03).
- **Known issues:** no SSD bit-flip fix (added in v07). The old SSD merger shifted whole boards by events in ~13 % of subruns (fixed in v07.04.00).

---

## Prod5: v05.01

- `TRB3RawDigit` class version changed; required a new unpacking version
- Phase 1c as defined by emphprod v00.01
- Ceph location: `/exp/emph/data/production/prod5.01/artdaq/<run_no>/`
- Filename example: `emphdata_v05.01_r2408_s0016.artdaq.root`
- **SSD board shifts:** the SSD merger of this period shifts whole SSD boards by one or more events in some subruns (each board was counted from its own first trigger in the file). Phase 1b: 380 of 7 550 subruns, 0.04 % of SSD hits misplaced (14 runs above 1 %). Fixed in v07.04.00.
- **firstSubRunHasExtraTrigger:** active up to v05.01, so the first V1720 (boards 0-5) and TRB3 104 fragment of subrun 1 is skipped. It does nothing from v06.00.00 on.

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
