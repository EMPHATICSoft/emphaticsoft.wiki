# EMPHATIC Known Quirks

Some known quirks in `emphaticsoft`: things that look like bugs but aren't, or
that are easy to misread. Recorded so people stop rediscovering them.

Line numbers refer to `main` at the time of writing.

## 1. BeamGen is in cm, everything else is mm

`BeamGen` positions are in **cm**. Everything downstream of Geant4 is in **mm**.

The single conversion is in `G4Base/ConvertMCTruthToG4.cxx` (~line 133):

```cpp
// Get the vertex. Note that LArSoft/ROOT uses cm, but Geant4/CLHEP uses mm.
G4double x = particle.Vx() * CLHEP::cm;
```

CLHEP's base length unit is mm, so `CLHEP::cm == 10`. Multiplying by it means
"this number is in cm, convert it to internal units", which gives mm.

On the way out, `G4EMPH/ParticleListAction.cxx` (~line 488):

```cpp
// Remember that we use mm, ns, GeV
TLorentzVector fourPos(position.x() / CLHEP::mm, ...);
```

Dividing by `CLHEP::mm` is dividing by 1, so it does nothing numerically. It
documents that the output is mm; it is not a second conversion.

**In cm:**

* `BeamGen.fcl` position parameters: `Zstart`, `Xmax`/`Xmin`, `Ymax`/`Ymin`,
  `Xmean`/`Xsigma`, `Ymean`/`Ysigma`
* `BeamGen_module.cc`: `pos[0..2]`
* Any histogram BeamGen reads, meaning `hX_for_slicing` and the y axis of the
  `h3D_slice_*` histograms in `beam_profiles_master.root`. Whatever builds
  those profiles has to convert mm to cm on write.

**Not affected:** `PX*`/`PY*` are slopes and dimensionless, `PMean`/`Psigma`
are GeV, and the two angle axes of `h3D_slice_*` are slopes. Everything
downstream is mm: G4 internals, `sim::Particle`, CAF truth, GDML, geometry,
reco.

**Why it is like this.** `G4Base/` is inherited from LArSoft, which uses cm.
LArSoft's own `ParticleListAction` writes `/ CLHEP::cm`, so upstream the chain
is symmetric: cm in, cm out, with mm only inside G4. We forked
`ParticleListAction` into `G4EMPH/` and switched the output to mm to match our
GDML, which is in mm, but left `ConvertMCTruthToG4` alone.

Nothing is broken, since every handoff correctly interprets what the previous
step produced. Changing it would mean updating every config that sets a beam
position in the same commit, and anything missed would give a 10x smaller beam
with no error message. Decided in August 2026 to leave it as is.

## 2. Station 7 is absent from data for early runs

There is no station 7 for runs up to 2172. Worth remembering when
analyzing SSD information for runs before that.

## 3. `@SSD_shift` index 27 uses 19.23 instead of 18.23

Confirmed typo. Decided in April 2026 to leave it as is.

`Geometry/gdml/phase1c/generate_gdml.pl` line 152, the active `@SSD_shift`:

```perl
..., [-18.23, 0], [18.23, 0], [0, -18.23], [0, 19.23]
                                                ^^^^^  index 27
```

Every other sensor with a large offset in stations 5, 6 and 7 uses **18.23**,
while index 27 uses **19.23**. Index 27 corresponds to station 7, plane 1,
sensor 1.

18.23 mm is the half height of a sensor. These stations have two SSDs per
plane, so they are offset by exactly that much, which is why 18.23 is the
correct value everywhere.

Line 153 is the previous version of this array, now commented out. It uses
19.23 and 13.62 where the active one uses 18.23 and 12.92, so the migration to
the new values missed the last entry.

The alignment constants are derived with respect to this geometry, so the extra
1 mm is already absorbed into them. Fixing the GDML would mean regenerating
them, so it is left alone.