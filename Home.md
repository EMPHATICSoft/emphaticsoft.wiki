Welcome to EMPHATIC!

All things related to the EMPHATIC software
([emphaticsoft](https://github.com/EMPHATICSoft/emphaticsoft)) can be found on this
wiki.

One of the first things you will need to do is get
[Computing Access](Computing-Access).

To get started with the collaboration, join the EMPHATIC Slack workspace
(`emphatic-t1396.slack.com`). Key channels: `#general`, `#emphatic_software`,
`#operations`, `#daq`. Email Jon if you have trouble joining.

## Data

- [Runs](Runs) — data-taking periods (Run 1b, Run 1c) with good-run lists
- [Production](Production) — production versions and file locations
- [Production: Unpacking the Data](Production-Unpacking-the-Data) — converting raw
  DAQ output to art ROOT files and CAFs
- [Data Acquisition (DAQ)](Data-Acquisition) — DAQ system documentation
- How to run on the grid: [FermiGrid Batch Submission](FermiGrid-Batch-Submission)
- [File Storage](File-Storage)
- [Databases](Databases) — conditions DB, IFBeam

## Analysis

- [Analysis](Analysis) — CAF file analysis, adding new data products
- [Making CAF Files](Making-CAF-Files)

## Detector & simulation

- [Simulation](Simulation) — G4EMPH simulation chain
- [Getting and Tweaking the Geometry](Getting-and-Tweaking-the-Geometry) — GDML
  and alignment constants
- [MTest Gas Cherenkov information](MTest-Gas-Cherenkov-information)
- [Event Display](EventDisplayv2) — interactive 3D event display
- [Online Monitoring (OnMon)](Online-Monitoring)

## Alignment

- [Millepede-II](Millepede-II) — track-based SSD alignment

## Developer reference

- [Architecture](Architecture) — data-flow overview and design choices
- [Packages](Packages) — full package inventory, services table, utility libraries
- [Unit Tests](Unit-Tests) — Boost.Test unit tests for pure-C++ algorithm layers
- [Spack Developer Build](Spack-Developer-Build): build emphaticsoft with Spack on top of the CVMFS release (testing)

## Other

- What's a TOF? Is EMPHATIC an acronym? See the [Acronyms](Acronyms) page
- [Computing Access](Computing-Access) — Fermilab accounts, GPVM login, build setup
- [Known Quirks](Known-Quirks) — surprising behaviour in the code that looks like bugs but isn't
- [Phase 2 Operations](Phase-2-Operations)
