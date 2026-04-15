# Submission Script Quick Guide

## Purpose

`submit_emph_art.py` submits EMPHATIC ART jobs to the grid in two modes:

- `gen`: generation workflow
- `reco`: reconstruction workflow

The script creates one payload tarball (code + build, excluding `.git`), submits with `jobsub_submit --tar_file_name dropbox://... --use-cvmfs-dropbox`, generates a worker wrapper, and runs `jobsub_submit`.

### What "Smoke Test" Means

In this tool, a smoke test is a small real grid submission used to validate end-to-end setup before launching a full campaign.

- It submits exactly one job (`-N 1`).
- It forces ART to process only 3 events (`-n 3` via `EMPH_TEST_EVENTS=3`).
- It uses scratch output by default if `--output` is omitted.

Use `--smoke-test` first to verify payload setup, worker environment, geometry/config wiring, and output staging with minimal resource usage.

## Common Pattern

1. Validate local inputs and required commands.
2. Resolve output directory policy:
  - non-smoke submissions require explicit `--output`
  - smoke-test submissions default to `/pnfs/emphatic/scratch/users/$USER/...`
3. Validate output root is under `/pnfs/emphatic/scratch/users/...` or `/pnfs/emphatic/persistent/users/...`.
4. Create output directory if needed (unless `--dry-run`).
5. Create or reuse a single payload tarball containing both code and build directories.
6. Generate worker wrapper script.
7. Submit to grid (or print only in dry-run/test mode).

## Basic Commands

Generator mode:

```bash
emphgridutils/bin/submit_emph_art.py gen \
  emphgridutils/bin/generateMCJob.sh \
  --njobs 20 \
  --run-number 2408 \
  --first-subrun 1 \
  --nEvts 1000 \
  --template emphgridutils/bin/g4gen_template.fcl \
  --output /pnfs/emphatic/scratch/users/$USER/prod6/testSimulation
```

Reconstruction mode with explicit inputs:

```bash
emphgridutils/bin/submit_emph_art.py reco \
  emphproduction/scripts/g4gen_prod6.01.job.fcl \
  /pnfs/emphatic/scratch/users/$USER/prod6/input/subrun_0001.root \
  /pnfs/emphatic/scratch/users/$USER/prod6/input/subrun_0002.root \
  --output /pnfs/emphatic/scratch/users/$USER/prod6/testReconstruction
```

Reconstruction mode reading inputs from stdin:

```bash
cat filelist.txt | emphgridutils/bin/submit_emph_art.py reco emphproduction/scripts/g4gen_prod6.01.job.fcl --stdin
```

## Most Useful Options

Shared options:

- `--code-dir PATH`: source payload directory used to build the payload tarball; if omitted, the script reads `$EMPH_CODE_DIR`; this path must contain `setup/setup_emphatic.sh` (or `emphaticsoft/setup/setup_emphatic.sh`)
- `--build-dir PATH`: build payload directory used to build the payload tarball; if omitted, the script reads `$EMPH_BUILD_DIR`
- `--payload-tarball PATH`: reuse an existing payload tarball instead of creating one from `--code-dir`/`--build-dir`
- `--site {onsite,offsite,any}`: where jobs can run; default is `onsite`
- `--user USERNAME`: grid username override
- `--dry-run`: do not submit, only prepare/print
- `--print-jobsub` or `--print_jobsub`: print full command argv
- `--print-env` (alias: `--show-env`): print selected environment values before submit
- `--test`: shortcut for `--dry-run --print-jobsub`
- `--smoke-test`: do one real submission (`-N 1`) and force ART to run only 3 events

Generator options:

- `--njobs N`: number of generation jobs to submit (required)
- `--template PATH`: generation template FHiCL (optional; defaults to `g4gen_template.fcl`)
- `--run-number N`: base run number for generated jobs; default is `2408`
- `--first-subrun N`: starting subrun number; default is `1`
- `--subruns-per-run N`: when set, iterate both run and subrun
  - if omitted, the run stays fixed and the subrun increments with `PROCESS`
  - if set, the subrun increments within a run and the run increments after every `N` subruns
- `--nEvts N`: value written into `source.maxEvents` in the generated FHiCL; default is `10`
- `--output PATH`: output directory
  - required for non-smoke submissions
  - optional for smoke-test (auto-defaults to scratch)
  - must be under `/pnfs/emphatic/scratch/users/...` or `/pnfs/emphatic/persistent/users/...`
- `--outfile NAME`: art output filename
- `--wrapper NAME`: generated worker wrapper filename

Reconstruction options:

- `--stdin`: read additional input file paths from stdin
- `--input-list NAME`: generated input list filename used by worker jobs; it is written into the local staging directory
- `--output PATH`, `--outfile NAME`, `--wrapper NAME`
  - `--output` follows the same policy as generator mode

## Notes

- If you do not pass `--payload-tarball`, either pass `--code-dir` and `--build-dir` or define both environment variables before running:

```bash
export EMPH_CODE_DIR=/path/to/emphaticsoft
export EMPH_BUILD_DIR=/path/to/build
```

- Worker setup order is:
  1. `source setup_emphatic.sh`
  2. `source setup_for_grid.sh`
  3. `source setup_emphaticsoft` from the build area (if present)

  This avoids using `setup_for_development` on read-only CVMFS payloads.

- Use `--dry-run --print-jobsub` first when trying a new command. This lets you confirm what would be submitted before sending real jobs.
- In dry-run output, confirm payload arguments are present: `--tar_file_name dropbox://...` and `--use-cvmfs-dropbox`.
- `--smoke-test` injects `EMPH_TEST_EVENTS=3` into the worker environment, and the wrapper translates that to `art -n 3 ...`.
- In generator mode, the default metadata pattern is fixed run `2408` with subrun incremented from `1` using `PROCESS`.
- If you also pass `--subruns-per-run N`, the numbering rolls over so run increments after every `N` subruns.
- `--nEvts` sets `source.maxEvents` in the generated FHiCL. During smoke tests, the wrapper still runs `art -n 3`, so the smoke test stays a 3-event job regardless of `--nEvts`.
- `--smoke-test` is strict about reusing output directories; non-smoke submissions allow existing output directories.
- Scratch is preferred for active/short-lived production output. Copy only outputs you want to keep into persistent storage.
- Generated wrapper scripts and reconstruction input lists are written into a dedicated local staging directory under `staging_dir/`.
- At the end of preparation/submission, the script prints that staging path so you can remove it when you are done.
- If setup fails on a worker node, the generated wrapper prints clear diagnostics (missing files, missing environment variables, and whether `art` is available).
- If generation fails with `phase1c_Unknown.gdml`, geometry is being selected from RunHistory with an unresolved target for that run. Use a run with valid RunHistory DB metadata or override `GeometryService` in the FHiCL to use explicit `GDMLFile`.
- Prefer calling `submit_emph_art.py` directly.
- `submitGenerator.sh` and `submitReconstruction.sh` still work for now, but they are temporary compatibility wrappers and will be removed later.
