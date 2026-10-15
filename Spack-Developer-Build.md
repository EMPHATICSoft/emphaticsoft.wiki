# Spack Developer Build

**Status: testing (October 2026).** The UPS + mrb build described in
[Computing Access](Computing-Access) is still the supported one. Please try this
build and report problems in `#emphatic_software`.

This page builds emphaticsoft from your own checkout with Spack, on top of the
EMPHATIC Spack release on CVMFS. Only emphaticsoft is compiled. The other 113
packages (art 3.14.04, ROOT 6.28.12, Geant4 11.0.4, ...) come from
`/cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1`, environment
`emph-deps-art3_14_04`.

## Where to run it

Run it on an EMPHATIC GPVM with AlmaLinux 9 (for example
`emphaticgpvm01.fnal.gov`). Put the work area under `/exp/emph/app/users/$USER`,
not in your home directory, which has a small quota.

If you are on a machine without AlmaLinux 9 (an SL7 VM, a laptop), use the
container described on [Spack Container Image](Spack-Container-Image) and run the
same commands inside it.

Check before you start:

```bash
cat /etc/redhat-release        # AlmaLinux release 9.x
ls /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
```

## One-time setup

Your own small Spack instance on top of the release (about 30 s):

```bash
export DEV=/exp/emph/app/users/$USER/spack-dev
mkdir -p $DEV
source /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
spack subspack --with-padding $DEV/spack
source $DEV/spack/setup-env.sh
```

An environment made from the release's lock file, so every dependency is reused
from CVMFS:

```bash
spack env create emphdev \
  /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/var/spack/environments/emph-deps-art3_14_04/spack.lock
spack env activate emphdev
```

Check out emphaticsoft and build it:

```bash
git clone -b spack-dev git@github.com:EMPHATICSoft/emphaticsoft.git $DEV/emphaticsoft
spack develop --no-clone --path $DEV/emphaticsoft emphaticsoft@spack-dev
spack concretize
spack install -j 8
```

Only `emphaticsoft` should be listed as `Installing`. Everything else is shown as
`[+]` with a `/cvmfs/emphatic...` path. If Spack starts building art, ROOT or
Geant4, stop it (Ctrl-C) and ask in `#emphatic_software`: something in your
setup does not match the release.

The first build takes about 4 minutes on 20 cores. Expect longer on a shared GPVM
with `-j 8`. The first access to CVMFS can add a few minutes while the cache
fills.

## Every new shell

```bash
export DEV=/exp/emph/app/users/$USER/spack-dev
source $DEV/spack/setup-env.sh
spack env activate emphdev
spack load emphaticsoft
```

## Test it

Check the environment:

```bash
art --version                     # art 3.14.04
echo $CETPKG_SOURCE               # .../emphaticsoft-spack-dev-<hash>/source
ls $CETPKG_SOURCE/ConstBase       # geometry, bad channels, calibration, ...
```

Run a short MC chain: simulation, digitisation, then the production MC
reconstruction and CAF job. Use a scratch directory:

```bash
mkdir -p $DEV/test && cd $DEV/test
printf '#include "g4gen_job.fcl"\nphysics.producers.generator: @local::standard_beamgen\n' > sim_test.fcl
art -c sim_test.fcl -n 20 -o sim.root
art -c digitization_job.fcl -s sim.root
art -c prod_reco_caf_job_mc.fcl -s sim.dig.root
```

Each job should end with `Art has completed and will exit with status 0`, and the
last one reports `Events total = 20 passed = 20`. It writes `sim.dig.caf.root`.
The three jobs take about a minute.

`sim_test.fcl` swaps the default `proton_sliced` beam for the Gaussian 120 GeV
proton beam. On the current `spack-dev` and `main`, `proton_sliced` crashes in
`BeamGen::produce` in any build, because its histograms are never loaded. The fix
is in [#323](https://github.com/EMPHATICSoft/emphaticsoft/pull/323). Once it is
merged, plain `g4gen_job.fcl` works too.

## Making a change

emphaticsoft is one CMake project. Each package is a subdirectory, and a rebuild
only recompiles what changed.

```bash
cd $DEV/emphaticsoft
git switch -c feature/<you>/<topic>
# edit, e.g. CAFMaker/HeaderFiller.cxx
spack install                    # about 35 s after editing one .cxx file
art -c ...                       # same shell, nothing to reload
```

Changing a header that many packages include (for example in `StandardRecord/`)
takes a few minutes.

Run the unit tests in the build directory that Spack keeps:

```bash
spack build-env emphaticsoft -- ctest --test-dir $(spack location --build-dir emphaticsoft)
```

Push your branch and open a pull request into `spack-dev`:

```bash
git commit -am "Describe the change"
git push -u origin HEAD
```

## Notes

- The build directories (`build-linux-almalinux9-x86_64_v3-<hash>`) are symlinks
  into `/tmp/$USER/spack-stage`. If `/tmp` is cleaned, the next `spack install`
  rebuilds everything (about 4 minutes again). Do not commit these symlinks.
- `emphaticsoft` is built with `~daq +beamdb ~align ~ml`, as in the release. The
  ARICH TorchML reconstruction (`+ml`), the DAQ unpacker (`+daq`) and Millepede
  alignment (`+align`) are not in this build yet.
- The CVMFS release targets `x86_64_v3`, which needs a CPU with AVX2.
  `grep -c avx2 /proc/cpuinfo` must print a number above 0.
- `spack find` lists what the environment uses, and
  `spack location -i emphaticsoft` prints your install directory.
