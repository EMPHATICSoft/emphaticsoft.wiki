# Databases

EMPHATIC uses PostgreSQL databases (standard for Fermilab experiments) via two
Fermilab-supported web interfaces:

- [Query Engine](https://cdcvs.fnal.gov/redmine/projects/qengine/wiki) — general
  query interface for flat tables (simple rows and columns)
- [Conditions Database](https://cdcvs.fnal.gov/redmine/projects/condb/wiki) —
  for conditions tables, where data is associated with a validity context (at
  minimum: timestamp and channel)

## IFBeam

EMPHATIC also uses the **IFBeam** database, which stores beamline settings and
readbacks. The `SpillInfo` package handles all IFBeam queries and populates the
`rb::Spill` data product.

- [IFBeam Wiki](https://cdcvs.fnal.gov/redmine/projects/ifbeamdata/wiki)
- [IFBeam Data Server](https://dbweb8.fnal.gov:8443/ifbeam/app/)
