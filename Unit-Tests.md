# Unit Tests

EMPHATICSoft uses Boost.Test via cetmodules' `cet_test` + `USE_BOOST_UNIT`.
Tests that exercise only pure-C++ math require no art event loop or art services.

## Running tests

From the build directory:

```bash
ctest                                                   # all tests
ctest -R test_propagator                                # Kalman propagator
ctest -R test_recoutils                                 # RecoUtils geometry
ctest -R "test_propagator|test_recoutils" -V            # both, verbose
```

## KalmanReco — `test_propagator.cc`

Tests the pure-math Kalman filter layer. `KalmanAlg` is **not** tested here
because it requires `GeometryService` and `MagneticFieldService` (art services
that need a full art environment).

| Suite | Cases | What is verified |
|---|---|---|
| `StateTests` | 5 | Default ctor zeros all fields; 2-arg ctor sets z+par; 3-arg stores cov; assignment copies; setters overwrite |
| `PropagatorExtrapolate` | 7 | Zero-field identity; slope advances position by $t_x \cdot s_t$; both slopes independent; path-length $ds = s_t\sqrt{1+t_x^2+t_y^2}$; $B_y \neq 0$ deflects $+q$ in $-x$ and $-q$ in $+x$; $q/p$ conserved; identity Jacobian preserves covariance |
| `PropagatorAddNoise` | 4 | Var($t_x$) and Var($t_y$) grow from zero; Var($x$) and Var($y$) grow ($\propto \Delta z^2$); off-diagonal $C(t_x, t_y)$ non-zero for sloped track; noise scales with radiation length |

**Analytical check** for the $B_y$ deflection test: first-order kick is
$\Delta t_x = \kappa \cdot (q/p) \cdot (-B_y) \cdot \Delta z$,
where $\kappa = 2.997925 \times 10^{-4}$ (GeV/c)·kG⁻¹·mm⁻¹.
A 1 mm step is used so higher-order corrections are < 0.05%.

## RecoUtils — `test_recoutils.cc`

Tests geometric utility functions in `ru::RecoUtils`. `findTrackIntersection`
is excluded because `rb::TrackSegment` pulls in `canvas::canvas` (a hard art
dependency).

| Suite | Cases | What is verified |
|---|---|---|
| `GetMomentum` | 3 | $p = 64.649 / (\theta \times 10^3)$ GeV/c; inverse ordering; exact constant $p \cdot \theta \cdot 10^3 = 64.649$ |
| `FindRecoAngle` | 4 | Parallel → 0; perpendicular → $\pi/2$; anti-parallel → $\pi$; 45° → $\pi/4$ |
| `ClosestApproach` | 4 | Perpendicular SSD-like strips crossing at origin; off-origin crossing; individual intersection points at origin; skew-line DOCA midpoint |
| `FindLine` | 4 | z-axis points recover endpoints; diagonal slope in x; diagonal slope in y; graceful return for <2 points (no crash, outputs zeroed) |

> **Note:** All tests use valid (happy-path) inputs — none trigger the
> `mf::LogError` error branches, so MessageFacility does not need to be
> initialised.

## Writing a new unit test

**1.** Create `<Package>/test/test_<name>.cc`:

```cpp
#define BOOST_TEST_MODULE test_<name>
#include <boost/test/unit_test.hpp>

BOOST_AUTO_TEST_SUITE(MySuite)
BOOST_AUTO_TEST_CASE(MyCase)
{
  BOOST_CHECK_CLOSE(result, expected, 1e-6);
  BOOST_CHECK_SMALL(value,  1e-12);
}
BOOST_AUTO_TEST_SUITE_END()
```

**2.** Create `<Package>/test/CMakeLists.txt`:

```cmake
cet_test(test_<name>
  SOURCES test_<name>.cc
  USE_BOOST_UNIT
  LIBRARIES PRIVATE
    <Package>
    ROOT::Core
    # ... other deps (no art/canvas needed for pure-math tests)
)
```

**3.** Add `add_subdirectory(test)` to `<Package>/CMakeLists.txt` if not already present.

## Build wiring (existing tests)

| File | Change |
|---|---|
| `KalmanReco/CMakeLists.txt` | Added `add_subdirectory(test)` |
| `RecoUtils/CMakeLists.txt` | Added `add_subdirectory(test)` |
| `KalmanReco/test/CMakeLists.txt` | `cet_test(test_propagator … USE_BOOST_UNIT LIBRARIES PRIVATE KalmanReco ROOT::Core ROOT::Matrix)` |
| `RecoUtils/test/CMakeLists.txt` | `cet_test(test_recoutils … USE_BOOST_UNIT LIBRARIES PRIVATE RecoUtils ROOT::Core ROOT::Physics ROOT::GenVector ROOT::Matrix)` |
