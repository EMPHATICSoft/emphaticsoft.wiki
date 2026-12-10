# Spack Developer Build

**Status: released for testing (October 2026).** The UPS + mrb build described
in [Computing Access](Computing-Access) is still supported. Please use this build
and report problems in `#emphatic_software`.

emphaticsoft and everything it needs (art 3.14.04, ROOT 6.28.12, Geant4 11.0.4,
Millepede, PyTorch, ...) are installed with Spack on CVMFS, in
`/cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1`, environment `emphaticsoft-env`.
PyTorch and CUDA come from LArSoft's `/cvmfs/larsoft.opensciencegrid.org/spack-fnal-v1.1.1`.

`emphaticsoft-env` always points at the current release, at present
`emphaticsoft-v08_00_00` (emphaticsoft 8.00.00). Older releases stay installed
under their own names.

The release has the full offline suite: simulation, reconstruction and CAFs,
alignment with Millepede (`pede` is on your `PATH`), the ARICH TorchML
reconstruction, and the raw-data unpackers, `RawDataMerger` and `WebDisplay`.
Online monitoring is not built.

There are two ways to use it:

- [Run the release](#run-the-release): use emphaticsoft as installed. Nothing to
  build.
- [Develop](#develop): build emphaticsoft from your own checkout on top of the
  release. Only emphaticsoft is compiled, in about 4 minutes.

## Where to run it

Run it on an EMPHATIC GPVM with AlmaLinux 9 (for example
`emphaticgpvm01.fnal.gov`). Put work areas under `/exp/emph/app/users/$USER`,
not in your home directory, which has a small quota.

If you are on a machine without AlmaLinux 9 (an SL7 VM, a laptop), use the
container described on [Spack Container Image](Spack-Container-Image) and run the
same commands inside it.

Check before you start:

```bash
cat /etc/redhat-release        # AlmaLinux release 9.x
ls /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
ls /cvmfs/larsoft.opensciencegrid.org/spack-fnal-v1.1.1/setup-env.sh
```

Both `ls` commands must succeed. If the LArSoft repository is not mounted, Spack
does not report an error: it ignores those packages and, when you develop, starts
building PyTorch and CUDA from source.

## Run the release

In any shell:

```bash
source /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
spack env activate emphaticsoft-env
spack load emphaticsoft
```

`art`, the EMPHATIC modules and fcl files are now on your paths, and
`$CETPKG_SOURCE` points at the installed runtime data (geometry, channel maps,
calibrations). Go to [Test it](#test-it).

## Develop

### One-time setup

If you made a development area before 19 October 2026, make a new one (a new
`$DEV` directory). The old one does not know about the LArSoft packages.

One command makes your own small Spack instance on top of the release, copies the
release environment into it as `local_emphaticsoft-env`, and checks out
emphaticsoft (`spack-dev`) for development (about 2 minutes):

```bash
export DEV=/exp/emph/app/users/$USER/spack-dev
mkdir -p $DEV
source /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
spack subspack --with-padding --local-env emphaticsoft-env \
  --dev-pkg emphaticsoft@spack-dev $DEV/spack
```

The checkout is inside the environment. Link it somewhere easier to reach, and
switch it to SSH so you can push:

```bash
ln -s $DEV/spack/var/spack/environments/local_emphaticsoft-env/emphaticsoft $DEV/emphaticsoft
git -C $DEV/emphaticsoft remote set-url origin git@github.com:EMPHATICSoft/emphaticsoft.git
```

Build it:

```bash
source $DEV/spack/setup-env.sh
spack env activate local_emphaticsoft-env
spack install -j 8
```

Only `emphaticsoft` should be listed as `Installing`. Everything else is shown as
`[+]` or `[^]` with a `/cvmfs/...` path. If Spack starts building art, ROOT or
Geant4, stop it (Ctrl-C) and ask in `#emphatic_software`: something in your
setup does not match the release.

The first build takes about 4 minutes on 20 cores. Expect longer on a shared GPVM
with `-j 8`. The first access to CVMFS can add a few minutes while the cache
fills.

Your environment is a copy of the release at the time you made it. When
`emphaticsoft-env` moves to a new release, make a new development area to follow it.

### Every new shell

```bash
export DEV=/exp/emph/app/users/$USER/spack-dev
source $DEV/spack/setup-env.sh
spack env activate local_emphaticsoft-env
spack load emphaticsoft
```

### Making a change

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

## Adding a package to emphaticsoft

Each package is a top-level directory with its own `CMakeLists.txt`. To add
one, for example `MyPkg` with an analyzer module:

```
MyPkg/
  CMakeLists.txt
  MyAnalyzer_module.cc
  myanalyzer_job.fcl
```

`MyPkg/CMakeLists.txt`, following `Demo/CMakeLists.txt`:

```cmake
cet_build_plugin(MyAnalyzer art::module
  LIBRARIES REG
    RawData
    RecoBase
    art_root_io::TFileService_service
    messagefacility::MF_MessageLogger
    ROOT::Hist
)
install_headers()
install_fhicl()
install_source()
```

Then add `add_subdirectory(MyPkg)` to the top-level `CMakeLists.txt`, in
alphabetical order with the others, and run `spack install` in your
development environment. The plugin is called
`libMyPkg_MyAnalyzer_module.so` and art finds it by `module_type: MyAnalyzer`.

If the package needs an optional dependency (Millepede, libtorch, the beam
database), put the `add_subdirectory` inside the matching `if(EMPH_...)` block.

## Your own package, outside emphaticsoft

For analysis code that does not belong in emphaticsoft, build a small CMake
project against the release. No development area is needed, and it builds in
seconds. A worked example, tested on 2026-12-08, is a two-level project:

```
myana/
  CMakeLists.txt
  MyAna/
    CMakeLists.txt
    SSDCount_module.cc
    ssdcount_job.fcl
```

Top-level `myana/CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20 FATAL_ERROR)
find_package(cetmodules REQUIRED)
project(myana VERSION 0.1.0 LANGUAGES CXX)
include(CetCMakeEnv)
cet_cmake_env()
find_package(emphaticsoft REQUIRED)
find_package(art REQUIRED EXPORT)
find_package(messagefacility REQUIRED)
include(BuildPlugins)
add_subdirectory(MyAna)
```

`myana/MyAna/CMakeLists.txt`:

```cmake
cet_build_plugin(SSDCount art::module
  LIBRARIES REG emphaticsoft::RawData messagefacility::MF_MessageLogger)
install_fhicl()
```

Link to emphaticsoft libraries as `emphaticsoft::<Package>`, for example
`emphaticsoft::RawData` or `emphaticsoft::RecoBase`.

Build and run it:

```bash
source /cvmfs/emphatic.opensciencegrid.org/spack/v1.1.1/setup-env.sh
spack env activate emphaticsoft-env
spack load emphaticsoft
GCC=$(spack find --format "{prefix}" gcc@12.5.0 | head -1)
export CC=$GCC/bin/gcc CXX=$GCC/bin/g++

cmake -S myana -B myana-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$PWD/myana-install
cmake --build myana-build -j 8 && cmake --install myana-build

export CET_PLUGIN_PATH=$PWD/myana-install/lib:$CET_PLUGIN_PATH
export LD_LIBRARY_PATH=$PWD/myana-install/lib:$LD_LIBRARY_PATH
export FHICL_FILE_PATH=$PWD/myana-install/fcl:$FHICL_FILE_PATH
art -c ssdcount_job.fcl -s sim.dig.root
```

Three things that go wrong:

- **Compiler.** Without `CC`/`CXX`, CMake picks the system `g++` 11.5, not the
  gcc 12.5.0 the release was built with. Set them as above.
- **Module at the top level.** Put modules in a subdirectory. A module in the
  project's top directory gets the library name `lib._SSDCount_module.so`, and
  art cannot find it.
- **`spack load cmake` fails** with "matches multiple packages". You do not need
  it: `spack env activate` already puts the release's `cmake` on your `PATH`.

## Grid jobs

Not supported yet. See [Spack Grid Jobs](Spack-Grid-Jobs).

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
mkdir -p /exp/emph/app/users/$USER/spack-test && cd /exp/emph/app/users/$USER/spack-test
art -c g4gen_job.fcl -n 20 -o sim.root
art -c digitization_job.fcl -s sim.root
art -c prod_reco_caf_job_mc.fcl -s sim.dig.root
```

Each job should end with `Art has completed and will exit with status 0`, and the
last one reports `Events total = 20 passed = 20`. It writes `sim.dig.caf.root`.
The three jobs take about a minute.

The simulation sometimes ends with a crash in ROOT's clean-up at exit
(`TGeoManager::~TGeoManager`, exit status 134) after `Art has completed`. Its
output file is complete. This happens in the UPS build too.

## Notes

- Why a copy of the release environment and not a new one: the copy has the
  release's lock file, so Spack reuses every installed package exactly and only
  builds your emphaticsoft. A new environment would let Spack solve again, and it
  can pick different builds of some packages and compile them.
- The build directories (`build-linux-almalinux9-x86_64_v3-<hash>`) are symlinks
  into `/tmp/$USER/spack-stage`. If `/tmp` is cleaned, the next `spack install`
  rebuilds everything (about 4 minutes again). Do not commit these symlinks.
- `emphaticsoft` is built with `~daq +beamdb +align +ml`, as in the release.
  `~daq` leaves out only the artdaq online components; the unpackers,
  `RawDataMerger` and `WebDisplay` are built.
- PyTorch is LArSoft's CUDA build. ARICHReco runs on the CPU, so no GPU is
  needed.
- The CVMFS release targets `x86_64_v3`, which needs a CPU with AVX2.
  `grep -c avx2 /proc/cpuinfo` must print a number above 0.
- `spack find` lists what the environment uses, and
  `spack location -i emphaticsoft` prints your install directory.
