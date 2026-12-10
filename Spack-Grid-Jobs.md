# Spack Grid Jobs

**Status (December 2026): in review, not yet released.** Until it is, submit
production and analysis jobs with the UPS build, as described on
[FermiGrid Batch Submission](FermiGrid-Batch-Submission).

`emphprod`'s `submit_emph_art.py` has always asked for the SL7 worker image
(`fnal-wn-sl7`) and run the UPS setup on the worker. A change in preparation,
not yet on GitHub, adds `--build-system spack`, described below. It has been
tested in a container that emulates a worker, not yet with `jobsub_submit`.

## Submitting with `--build-system spack`

Run on an AlmaLinux 9 GPVM (the submit side runs Spack to write the job's
environment). Same subcommands and options as before; instead of `--code-dir`
and `--build-dir`:

| Option | Meaning |
|---|---|
| `--build-system spack` | Use the Spack release on `fnal-wn-el9` |
| `--spack-env NAME` | Release environment, default `emphaticsoft-env` |
| `--spack-dev-area DIR` | Your `$DEV`. Its installed emphaticsoft is shipped and used instead of the release's. Run `spack install` there first. Omit to run the release unchanged |
| `--spack-dev-env NAME` | Environment in `$DEV`, default `local_emphaticsoft-env` |
| `--spack-package DIR` | Install directory of your own package (with `lib/` or `fcl/`), shipped and put in front of the release. Repeatable. Its directory name is used in the payload, so give each a distinct name |

Reconstruction with your development build, as a smoke test:

```bash
export DEV=/exp/emph/app/users/$USER/spack-dev
submit_emph_art.py reco --build-system spack --spack-dev-area $DEV \
  --smoke-test prod_reco_caf_job_mc.fcl /pnfs/emphatic/scratch/users/$USER/sim.dig.root
```

The release as installed, nothing of your own:

```bash
submit_emph_art.py reco --build-system spack \
  --output /pnfs/emphatic/scratch/users/$USER/reco-test \
  prod_reco_caf_job_mc.fcl --stdin < files.txt
```

On the worker, the job checks for AVX2 and for the `emphatic` and `larsoft`
CVMFS repositories, and stops with a clear message if either is missing.

## How it works

The design below has been tested in a container on a laptop that emulates a
worker: it sees only `/cvmfs` and the job directory, with no `/exp` and no home
area. It has not been tested with `jobsub_submit`.

**Running the release.** The worker needs only CVMFS:

```bash
source /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
spack env activate emphaticsoft-env
spack load emphaticsoft
art -c prod_reco_caf_job_mc.fcl -s input.root
```

Those three lines took about 3 minutes on the emulated worker. They can be
done once on the submit host instead, as a plain shell script that the job
sources in under a second:

```bash
source /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
{ spack env activate --sh emphaticsoft-env
  spack -e emphaticsoft-env load --sh emphaticsoft; } > emph_env.sh
```

The script contains only `/cvmfs` paths.

**Running your own build.** Your development area is under `/exp/emph/app`,
which the worker cannot see. The job carries your build in its tarball and puts
it in front of the release:

1. Submit side: tar your install directory
   (`spack location -i emphaticsoft`, about 77 MB, 11 MB compressed), plus any
   package of your own.
2. Worker: source `emph_env.sh`, unpack the tarball, then for each package
   prepend `<pkg>/lib` to `LD_LIBRARY_PATH`, `CET_PLUGIN_PATH` and
   `ROOT_LIBRARY_PATH`, `<pkg>/fcl` to `FHICL_FILE_PATH`, `<pkg>/include` to
   `ROOT_INCLUDE_PATH`, and set `CETPKG_SOURCE=<emphaticsoft>/source`.

In the emulated worker, all 48 emphaticsoft libraries the reco+CAF job loaded
came from the tarball and none from the release, and the 20-event job ran in
7 s.

## Open before this is supported

- Review and merge the `emphprod` change (`--build-system spack`).
- **CPU.** The release is built for `x86_64_v3`, which needs AVX2. Check that
  the sites we use offer it, or add a job requirement.
- A real test: `jobsub_submit` onsite, then offsite.
- Data jobs (`prod_reco_caf_job_data.fcl`) need the conditions database and
  IFBeam from the worker. Not tested.
