# The fleet simulator

The simulator is the truth side of the study. It holds the true state vector of each of the
6 co-planar satellites and advances it one simulated day
at a time under gravity, third-body attraction, solar radiation pressure, atmospheric drag and
commanded maneuvers. It contains no language model, and the operator side of the study does not
read its state.

[Overview](../README.md) | Next: [The tools and the automation](automation.md)

Within AMARA the simulator is the foundation of the fleet operations application: every operator, scripted or AI, is
scored against the true states it holds.

## Summary

| Question | Result |
|---|---|
| Is a campaign repeatable? | The same scenario and seed give the same results file, byte for byte. |
| Does the simulated decay agree with an independent estimate? | Over 90 days the two differ by 1.5 m at most for any satellite, 0.07 per cent of the decay, against a limit of 3 per cent. |
| What does a fleet with no maneuvers do? | The daily-mean semi-major axis falls by 24.7 to 26.5 m a day. Every satellite is outside the control box by day 2, counting from day 0. Over the campaign the satellites fall 2,133 to 2,273 m below the target, and they end it 115 to 122 degrees ahead of their phasing slots. |
| What moves the orbit with drag switched off? | With the gravity field flown in campaigns, almost nothing: over 90 days the daily-mean semi-major axis stays between 0.04 m below and 0.63 m above the target, and the phasing error within 0.040 degrees. |
| What is left out? | Gravity terms above degree and order 14, which for this orbit produce an oscillation of 38 to 40 m; any variation of the atmosphere beyond one scalar factor a day; the duration of a burn; attitude. See [Limits of the model](#limits-of-the-model). |

## What is simulated

| Element | Model | Values |
|---|---|---|
| Propagation | Numerical, by [MOSAIC](https://github.com/contrerasr92/mosaic-showcase) 1.0.0, an orbit determination and propagation library verified in its own project and used here at one fixed version | Tag `v1.0.0` |
| Earth gravity | EGM96 | Degree and order 14 |
| Third bodies | Sun and Moon, analytic positions | |
| Solar radiation pressure | Constant area and coefficient | 0.57 m2, coefficient 1.3 |
| Atmospheric drag | Harris-Priester density, constant area and drag coefficient | 0.57 m2, coefficient 2.2 |
| Density factor | One factor a day multiplies the density; the operator side is not told it | See [The hidden density factor](#the-hidden-density-factor) |
| Maneuvers | Impulsive delta-v in the radial, in-track and cross-track frame, with an execution error on the magnitude | Standard deviation 2 per cent |
| Propellant | Rocket equation; the mass, and with it the drag and radiation pressure per unit mass, follows the propellant used | Specific impulse 230 s, thrust 4 N |

Inside the simulator every quantity is in SI units, states are position and velocity in the
Geocentric Celestial Reference Frame, and time is Terrestrial Time in seconds since J2000. The
epoch of a scenario is given in UTC and converted once.

Every mission value carries its unit, its kind (accepted, sourced, calculated or assumption) and
its source in one mission file. None is the product of a design study. The principal values:

| Quantity | Value | Kind |
|---|---|---|
| Satellites | 6 | accepted |
| Orbital planes | 1 | accepted |
| Target mean semi-major axis | 6,928.137 km | accepted |
| Inclination | 97.593 deg | calculated |
| Local time of the descending node | 10.5 h | sourced |
| Semi-major axis control box half-width | 50.0 m | assumption |
| Phasing tolerance | 0.5 deg | assumption |
| Mass at start of life | 110.0 kg | sourced |
| Thrust | 4.0 N | assumption |
| Propellant load | 9.31 kg | calculated |

### One simulated day

1. The density factor of the day is taken from the campaign's sequence.
2. Each satellite is propagated through 86,400 s and its state recorded every 60 s.
3. A maneuver commanded for that day is applied at its time. The delivered delta-v is the
   commanded delta-v times one plus the execution error. The propellant used follows from the
   rocket equation. A maneuver that asks for more than the propellant holds delivers what the
   propellant holds and is marked.
4. The daily-mean semi-major axis and the phasing error of each satellite are computed from the
   recorded states.
5. The day is written to the results file.

### Definitions

**Daily-mean semi-major axis.** The time average of the osculating semi-major axis over the
largest whole number of revolutions completed within the day. A revolution
is 360 degrees of the satellite's own argument of latitude. The Earth's oblateness makes the
osculating semi-major axis swing by kilometres within each revolution. A day is not a whole
number of revolutions, so an average over the whole day keeps a part of that swing, which
changes from day to day with no force acting to change the orbit. The average over whole
revolutions does not. The control box applies to this quantity.

**Phasing error.** The average, over the same span, of the satellite's argument of latitude
minus that of its phasing slot. The slots are spaced 60 degrees apart from a reference
trajectory, a point propagated from the target elements with gravity, Sun and Moon only. A
positive phasing error means the satellite is ahead of its slot.

**Initial acquisition.** A satellite placed on the target elements as osculating elements does
not have the target mean elements. The initial osculating semi-major axis, inclination and mean
anomaly of each satellite and of the reference trajectory are therefore corrected, by repeated
propagation of the first day without drag, until the daily-mean semi-major axis equals the
target, the mean inclination equals the mission's inclination and the phasing error is zero.

### The hidden density factor

The Harris-Priester model gives a static atmosphere for mean solar activity. The density a
satellite meets is that density times a factor `f` that changes once a day:

```
ln f(d) = L + x(d)
L       drawn once for the campaign, normal, standard deviation sigma_c
x(d)    first-order autoregressive, standard deviation sigma_d, correlation time tau
```

| Symbol | Value | Kind |
|---|---|---|
| `sigma_c` | 0.30 | assumption |
| `sigma_d` | 0.25 | assumption |
| `tau` | 5 day | assumption |

The sequence depends on the seed of the campaign and on nothing the operator does, so the same
campaign can be flown several ways against the same atmosphere. The three values are chosen for
the demonstration and are not fitted to measured density data. The operator side has to estimate
the density level from the observed decay.

## Verification

The criteria and their limits were written before the simulator existed. One definition was
amended after the first tests of the simulator and before any judged run: the daily mean is
taken over whole revolutions, for the reason given under [Definitions](#definitions). No limit
was changed. All twelve criteria are met.

| No. | Criterion | Limit | Evidence |
|---|---|---|---|
| S1 | Two runs of the same scenario and seed write the same results file | Identical byte for byte | Test; the decay check below flies the recorded campaign again in a separate process |
| S2 | The density factor depends on the seed only, whether or not maneuvers are made | Identical for the same seed, different for another | Test |
| S3 | The density factor has the statistics asked for, over 20,000 simulated days | Day-to-day correlation within 0.02; standard deviation within 5 per cent | Test |
| S4 | The daily-mean semi-major axis of a Keplerian orbit equals its semi-major axis | 0.000001 m | Test |
| S5 | After initial acquisition each satellite has the target daily-mean semi-major axis and sits on its phasing slot | 0.5 m; 0.001 degrees | Test |
| S6 | A two-burn in-track maneuver commanded to raise the semi-major axis by 100 m raises the daily mean by that amount | 2 m | Test |
| S7 | Propellant follows the rocket equation; burn duration is delta-v times mass over thrust | 0.000000001 kg; 0.000000001 s | Test |
| S8 | A maneuver beyond the propellant held delivers what the propellant holds and is marked | Propellant exactly zero; mark present | Test |
| S9 | The execution error has the statistics asked for, over 2,000 maneuvers | Mean within 0.002; standard deviation within 10 per cent | Test |
| S10 | The decay of each satellite over the uncontrolled campaign agrees with an independent estimate | 3 per cent or 25 m, whichever is larger | Recorded run, below |
| S11 | The calculated entries of the mission file agree with their formulas | 0.01 degrees; 0.005 kg; 0.005 m | Test |
| S12 | The simulator runs on the fixed version of the propagation library and no other | The run stops with a message | Test |

These are software and numerical verification. No result of the simulator is compared with
flight data, so nothing here is physical validation.

### Decay against an independent estimate

The simulator integrates the equations of motion. The estimate does not: it integrates, along
the flown trajectory, the rate at which drag changes the orbital energy,

```
da/dt = (2 a^2 / mu) (a_drag . v)
a_drag = -(1/2) (Cd A / m) rho |v_rel| v_rel
```

with the drag acceleration written out separately from the propagator, the density from the
same atmosphere model and factor, and the mass at the start of each day. The simulated change
due to drag is the campaign minus the same campaign flown without drag, last day minus first
day.

| Satellite | Simulated [m] | Estimate [m] | Difference [m] | Limit [m] |
|---|---|---|---|---|
| SAT-1 | -2,124.4 | -2,122.9 | -1.50 | 63.7 |
| SAT-2 | -2,165.7 | -2,164.2 | -1.52 | 64.9 |
| SAT-3 | -2,149.5 | -2,148.0 | -1.45 | 64.4 |
| SAT-4 | -2,198.7 | -2,197.2 | -1.44 | 65.9 |
| SAT-5 | -2,209.3 | -2,207.9 | -1.40 | 66.2 |
| SAT-6 | -2,264.2 | -2,262.7 | -1.49 | 67.9 |

![Simulated decay minus the independent estimate against the day of the campaign, one line for each satellite](../figures/decay_check_difference.png)

*Simulated decay minus the independent estimate, by day. The difference grows steadily and with
the same sign for every satellite: it is a small systematic difference between the two methods,
not scatter.*

A second comparison removes the slow separation between a campaign and its twin: each day is
flown again without drag from the same starting state, and the day's change is compared with
the estimate for that day. Summed over the campaign the two differ by
0.067 to
0.067 per cent
across the satellites, and on the worst single day by
0.018 m.

A third, cruder figure is reported beside these: the circular-orbit formula
`da/dt = -(Cd A / m) rho sqrt(mu a)` with the density averaged along the trajectory gives
0.979 to
0.981 of the estimate. It
ignores the rotation of the atmosphere.

**What this shows.** The estimate uses a different method from the propagator and its own
statement of the drag acceleration. Agreement shows that the simulator applies drag, the density
factor, the mass and the hand-over from one day to the next consistently. The estimate takes the
density from the same atmosphere model, so agreement does not show that the atmosphere model is
right. Nothing in this study can show that.

## The uncontrolled campaign

Scenario `uncontrolled_90d`: epoch 2027-01-01T00:00:00 UTC, 90 days, seed
20270101, no maneuvers. The satellites start with different propellant loads, from full
(SAT-1) to half (SAT-6), so their masses and decay rates differ.

![Daily-mean semi-major axis minus the target for the six satellites over the campaign, with the control box as a band](../figures/uncontrolled_decay.png)

*Daily-mean semi-major axis minus the target, with no maneuvers. The band is the control box.*

| Satellite | Decay rate [m/day] | First day outside the control box | Lowest daily mean, below target [m] | Last day, phasing error [deg] |
|---|---|---|---|---|
| SAT-1 | 24.7 | 2 | 2,133 | 114.9 |
| SAT-2 | 25.3 | 2 | 2,175 | 115.3 |
| SAT-3 | 24.9 | 2 | 2,159 | 115.7 |
| SAT-4 | 25.7 | 2 | 2,208 | 118.2 |
| SAT-5 | 25.7 | 2 | 2,219 | 120.7 |
| SAT-6 | 26.5 | 2 | 2,273 | 122.3 |

The decay rate is the slope of a straight line fitted to the change due to drag over the whole
campaign. Days count from 0.

![Density factor of the campaign by day, with the atmosphere model's own level as a line at one](../figures/density_factor.png)

*The density factor of this seed. Its mean is 1.52, its
smallest value 0.90 and its largest
3.23.*

**Consequences for the study.**

- At these decay rates the control box of
  50 m either side of the
  target is crossed in days. Orbit maintenance is therefore frequent work for the automation: a
  drag make-up maneuver every few days for each satellite.
- A satellite below its target gains on its slot, and the phasing tolerance of
  0.5 degrees is passed within days of leaving
  the control box. Orbit maintenance and in-plane phasing cannot be treated separately.
- The decay follows the density factor: the steepest stretch of the first figure coincides with
  the peak of the second. A forecast of the decay is only as good as the estimate of the density
  level.

## Limits of the model

| Limit | Effect | Evidence |
|---|---|---|
| Gravity field cut at degree and order 14 | The orbit repeats its ground track after close to 15 revolutions, and gravity terms of order 15 then act in resonance. Flown with the field to degree 70 and no drag, the daily-mean semi-major axis of each satellite oscillates over a range of 38 to 40 m with a period of 28 to 29 days, and the satellites move up to 1.9 degrees from their slots in 45 days. The campaigns leave this out, so the simulated orbit is smoother than the real one and the tools of the operator side are not tested against it. | Characterisation run, figure below |
| Static atmosphere with one scalar factor a day | No dependence of density on solar flux, geomagnetic activity or season beyond the factor; the factor's statistics are chosen, not fitted to data | Stated assumption |
| Constant drag area and coefficient | No attitude, no change of area in a maneuver or in safe mode | Stated assumption |
| Impulsive maneuvers | The duration of a burn is reported from delta-v, mass and thrust, and is not flown. Adequate for burns of seconds; not for the disposal burn below | Stated assumption |
| Execution error on the magnitude only | No pointing error and no failed or partial burn unless an event introduces one | Stated assumption |
| Mean eccentricity vector and node not acquired | The satellites start with slightly different mean eccentricities. Neither the daily-mean semi-major axis nor the phasing error depends on it | Stated assumption |

![Daily-mean semi-major axis minus the target for the six satellites over 45 days with the full gravity field and no drag](../figures/full_field_oscillation.png)

*Daily-mean semi-major axis minus the target with the gravity field to degree
70 and no drag. Every line starts at zero because the initial
acquisition places the first day's mean on the target; the oscillation is therefore not centred
on the target. The period comes from a fit of one sinusoid to a run that covers less than two
cycles.*

## Disposal reserve

Disposal is not flown in the study. The propellant budget protects a delta-v reserve for it,
and that reserve and the disposal perigee altitude were checked for consistency.

One in-track burn at the target altitude that lowers perigee to
325 km
takes 62.9 m/s, and
66.6 m/s with
3 standard deviations of execution error. The
reserve is 67 m/s. The satellite at its dry mass is then
propagated until its daily-mean altitude is below 200 km.

| Density | Density factor | Lifetime [years] |
|---|---|---|
| Atmosphere model as it stands | 1.00 | 1.1 |
| One standard deviation of the campaign level lower | 0.74 | 1.5 |
| One standard deviation of the campaign level higher | 1.35 | 0.8 |
| Low solar activity, assumed | 0.50 | 2.2 |
| Low solar activity, assumed | 0.25 | 4.4 |

Every case evaluated is down within the limit of
5 years taken from reference 4 of the [notice](../NOTICE.md).
Three limits apply to this check. The two low-activity factors are assumed, not derived from a
model of the solar cycle. The burn is treated as impulsive, though one continuous burn would
last 1,605 s, 28
per cent of a revolution, so it would be split over several revolutions. And the reserve holds
no allowance for the loss of a long burn.

## Provenance

| Item | Value |
|---|---|
| Commit of the project | `646fd710696084681b0a85adcd298e4f0f2f5d21` |
| Propagation library | MOSAIC 1.0.0, commit `ca97518cd6951a7718d935adfd70332e9c1f71c5`, backend `cpp` |
| Python, NumPy, SciPy | 3.10.22, 1.25.2, 1.15.3 |
| Fingerprint of the campaign results file (SHA-256) | `793edf3db5c9b29fda289825ab216f3affc1275858bd57fce29f251435315382` |

Every number on this page except the limits of the criteria is filled in from the results files
of the recorded runs when the page is built.
