# Orbit determination and the SDA operational environment

Previous: [Conjunction assessment and collision avoidance](conjunctions.md) | [Overview](../README.md) | Next: [Events, operators and the scoreboard](events.md)

## Contents

1. [Purpose](#purpose)
2. [From fragment detection to fleet operations](#from-fragment-detection-to-fleet-operations)
3. [Numerical software and the language model](#numerical-software-and-the-language-model)
4. [MOSAIC versions and the results they support](#mosaic-versions-and-the-results-they-support)
5. [The MOSAIC fragmentation recovery study](#the-mosaic-fragmentation-recovery-study)
6. [The catalogue of the AMARA coordinated investigation](#the-catalogue-of-the-amara-coordinated-investigation)
7. [Three separate investigations](#three-separate-investigations)
8. [What an integrated investigation has to establish](#what-an-integrated-investigation-has-to-establish)
9. [Kinds of information kept apart](#kinds-of-information-kept-apart)
10. [Limitations](#limitations)
11. [Provenance](#provenance)

## Purpose

AMARA's [coordinated investigation](coordinated_operations.md) evaluates how a space domain awareness (SDA) operator
role and a fleet operator role act on a catalogue of fragments. It does not evaluate how such a catalogue is obtained.
That second question, the estimation of orbits from observations, is investigated in
[MOSAIC](https://github.com/contrerasr92/mosaic-showcase), a separate astrodynamics and multi-object orbit determination
framework by the same author. This document states what each project has shown, which software version produced each
result, and what has not been connected. It summarizes the MOSAIC study and links to it; the authoritative record of
that study is the MOSAIC documentation.

## From fragment detection to fleet operations

| Step | What happens | Performed by | Investigated in |
|---|---|---|---|
| 1 | A fragmentation event produces objects whose orbital states are initially unknown | The simulated environment | Both projects, with different synthetic events |
| 2 | Observations provide incomplete information: angle measurements, false detections, no object assignment | Simulated sensors | MOSAIC |
| 3 | Orbit determination estimates each orbital state and the uncertainty of the estimate | Numerical software | MOSAIC |
| 4 | The operational information is managed and tracking priorities are set | SDA operator role, on values calculated by software | AMARA |
| 5 | The implications for a constellation are evaluated and a response is selected | Fleet operator role, among options calculated by software | AMARA |
| 6 | Every numerical result is calculated and every command is validated | Deterministic engineering software | Both projects |

The step between 3 and 4 is where the two projects would meet: the output of orbit determination becomes the input of
the SDA operator role. That interface exists in AMARA as the orbit file, and it is supplied by a synthetic catalogue.

## Numerical software and the language model

MOSAIC performs numerical astrodynamics and estimation: propagation, the measurement model, tracklet formation, initial
orbit solutions, measurement association across many objects, batch least squares and covariance. AMARA's flight
dynamics software performs orbit fits of the fleet's own satellites, forecasts, maneuver sizing and conjunction
assessment. In both projects these are deterministic programs with their own verification.

The language model interprets the engineering information that this software calculates and coordinates operational
decisions through defined interfaces: a status board, option pages, tracking requests and tracking assignments. It
selects among listed options under written operational procedures. It does not estimate an orbit, associate a
measurement, calculate a collision probability or size a maneuver, and it does not see simulation truth. The procedures
it applies were written for it in advance; it did not derive them.

## MOSAIC versions and the results they support

| Result | MOSAIC version | Role of MOSAIC | Status |
|---|---|---|---|
| Every published AMARA campaign, including the coordinated investigation | Release 1.0.0, tag `v1.0.0` | Orbit propagation in the fleet simulator. No MOSAIC orbit determination of fragments is used | Accepted release, used at one fixed version |
| MOSAIC fragmentation recovery study, eight events | Package version 0.1.0, computed before the accepted release | The complete study: simulation, search, scoring | Experimental finding, published in the MOSAIC documentation |
| Stage-by-stage repetition of three of those events | Release 1.0.0 | The same searches with every stage recorded | Every stored count reproduced exactly in all twelve searches; a tighter gate, every stored number within one part in a million, was missed in eight of the twelve, with a largest relative difference of 7.3e-05 |
| MOSAIC 2.0 | In development | A sequential filter, additional atmospheric density options, a study on published orbits and conjunction assessment are being developed | No result is published and none is used by AMARA |

No AMARA result was produced with a development version of MOSAIC, and no result of the fragmentation study is
attributed here to a later version than the one that computed it.

## The MOSAIC fragmentation recovery study

The study asks how many fragments of a breakup in low Earth orbit receive an orbit of their own from optical angle
measurements alone, and after how many nights of observation.

| Item | Value |
|---|---|
| Synthetic fragmentation events | 8, drawn from NASA's standard breakup model, with a notional parent of 1,000 kg at 800 km altitude and 65 degrees inclination |
| Fragments | 327 in orbit in total, about 41 per event, of at least 0.3 m characteristic length |
| Observation sites | 6 notional ground-based optical sites, 60 degrees apart in longitude |
| Observation type | Right ascension and declination, with a noise of 5 arcseconds per axis, a detection probability of 90 % and false detections added at 0.1 per true detection |
| Prior orbital information | None. No prior orbit, no knowledge of the parent or of the time of the breakup |
| Number of fragments | Not known to the estimator |
| Assignment of measurements to objects | Not given to the estimator |
| Observation duration | One, two and three nights; each search processes all data to the end of its last night |
| Scoring | Against the simulation truth, after each search has ended |

### Fragment recovery

A fragment is recovered when exactly one estimated object holds 60 % or more of its tracklets. The recovery share is
the number of fragments recovered divided by the number of fragments seen, where a fragment is seen when the data given
to the search contain at least one detection of it. It is calculated for each event and averaged over the eight events,
with a 95 % bootstrap interval over the events.

| Mean recovery share, % of fragments seen [95 % interval] | One night | Two nights | Three nights |
|---|:---:|:---:|:---:|
| Default configuration | 53 [27, 80] | 58 [47, 69] | 46 [39, 53] |
| Drag parameter estimated | 53 [27, 80] | 71 [53, 90] | 73 [59, 88] |

Summed over the events, the default configuration recovers 171 of the 310 fragments seen after one night, 190 of 327
after two nights and 151 of 327 after three. The denominator excludes fragments that were never detected, which were 17
of 327 after one night and none after two, and the population contains no fragment smaller than 0.3 m. The shares
therefore describe the observed large fragments of these synthetic events. They are not a recovery rate for a complete
debris population.

The default configuration estimates a drag parameter only for objects with a perigee below 700 km. Its recovery share
falls after the third night in six of the eight events, mostly for fragments of high area-to-mass ratio, and the study
does not separate drag from radiation pressure as the cause. Estimating the drag parameter above 700 km as well raises
the mean share after three nights from 46 % to 73 %. That configuration is evaluated on these synthetic events only and
is not the default of the software.

### Measurement association

Over the 128 searches of the study, none of the 4,146 objects stated is mixed, meaning that none has more than one
detection in twenty from another fragment or from a false detection, and none consists of false detections alone. The
errors of association that do occur are of another kind: a fragment split between two or more objects, or a fragment
whose tracklets enter no object. In the event with the lowest recovery, 22 of 41 fragments form tracklets and end in no
object after three nights, and the cause was not isolated. The estimator's stated range for the number of distinct
objects contains the number of fragments seen in none of the eight events in the default configuration and in two of
eight with drag estimation, so it is not a reliable fragment count. The absence of mixed objects is a finding under
matched models and is not a general property of the method.

### Prediction accuracy

| Median position error over the events, after three nights | Default configuration | Drag parameter estimated |
|---|:---:|:---:|
| At the last detection | 15 m | 10 m |
| One day after the last detection | 0.228 km | 0.020 km |

The error is the distance between the final estimated orbit and the true position, taken as the median over the
recovered fragments of each event and then the median over the events. Fragments that were not recovered have no
estimate and do not enter it. After one night the corresponding errors one day later are 0.848 km and 0.662 km, and the
largest errors are far above the medians.

### Covariance consistency

| After three nights | True states inside the stated 90 % level | Beyond the 99 % point |
|---|:---:|:---:|
| Default configuration | 79 % | 19 of 151 |
| Drag parameter estimated | 93 % | 9 of 240 |

In the default configuration the stated covariance is too small, because it does not account for the drag and radiation
pressure that the configuration does not estimate. With drag estimation the share inside the 90 % level is 93 % after
three nights and 88 % after two. In both configurations more orbits lie beyond the 99 % point than a consistent
covariance would place there. Consistency is evaluated at the last detection and is not scored one day later.

### Limitations stated by the study

- **Matched models.** The estimator and the simulated truth share the gravity field, the static atmospheric density
  table, the third-body and radiation-pressure models, the Earth orientation model and the integrator. They differ only
  in the drag and radiation-pressure coefficients of each fragment. Drag estimates and predictions are a best case.
- **Synthetic atmosphere.** The density table is static. A separate MOSAIC study measures what a density with a
  day-side bulge costs an estimator that does not model it, for one intact object.
- **Idealized observations.** White, unbiased noise of exactly the stated size, exact site positions, no clock or
  pointing error, no weather, Moon or sky brightness, and no catalogued objects in the field.
- **Observation availability.** Sites observe only at night, above 30 degrees elevation, and only sunlit fragments
  brighter than the sensor limit. Recovery differs strongly between events with the lighting and the orbital plane.
- **Small sample.** Eight events give wide intervals.
- **One batch search per variant.** Objects are not carried forward from night to night, so the study is not a
  sequential estimate of an evolving catalogue.
- **No real measurements.** Nothing is compared with observations of real objects, and the study is not an operational
  validation.

Figures, per-event tables, scoring definitions and the reproduction record are on the MOSAIC pages:
[LEO fragmentation recovery](https://github.com/contrerasr92/mosaic-showcase/blob/main/applications/leo-fragmentation/README.md),
[evidence](https://github.com/contrerasr92/mosaic-showcase/blob/main/applications/leo-fragmentation/evidence.md) and
[multi-object orbit determination](https://github.com/contrerasr92/mosaic-showcase/blob/main/docs/multi-object-iod.md).

## The catalogue of the AMARA coordinated investigation

The coordinated investigation simulates no sensor and performs no orbit determination of the fragments. AMARA software
generates each orbit file from the true states of the simulation under a stated schedule:

- a fragment enters the catalogue at a scheduled orbit file;
- the stated uncertainty of its orbit halves with every 12 hours of routine tracking;
- each assignment of additional tracking by the SDA operator halves it once more in the next orbit file;
- at most three fragments can be assigned additional tracking at each orbit file.

The uncertainty stated in an orbit file is consequently correct by construction, a fragment enters the catalogue when
the schedule says so and not when a sensor happens to see it, and no measurement is ever attributed to the wrong
object. The MOSAIC study shows that none of these properties can be assumed of an estimated catalogue. The fleet's own satellites are a separate
matter: their orbits are fitted from simulated tracking by AMARA's flight dynamics tools, as described in
[the tools and the automation](automation.md).

## Three separate investigations

![Diagram of the relationship between MOSAIC and AMARA, read from top to bottom. MOSAIC is an independently developed astrodynamics framework containing release 1.0.0, a fragmentation recovery study that is not connected to AMARA, and version 2.0 in development with no published results. A solid connector shows the one implemented dependency: AMARA's fleet simulation propagates orbits with MOSAIC 1.0.0. Inside AMARA the true states feed a synthetic catalogue whose orbit files reach the SDA and fleet operator roles. Dashed elements show what is not implemented: a catalogue derived from simulated observations by a batch orbit fit](../figures/diagram_mosaic_and_amara.svg)

*Solid elements are implemented and used in published results. Dashed elements are not implemented.*

| | A. MOSAIC fragmentation recovery | B. AMARA coordinated operations | C. Integrated investigation |
|---|---|---|---|
| Engineering capability | Orbit determination of uncatalogued fragments from optical angle measurements | Coordination of an SDA operator role and a fleet operator role during a fragmentation event | The coordinated roles working from independently estimated orbits |
| Responsible component | MOSAIC numerical software | One locally hosted language model in two roles; AMARA flight dynamics software for every number | MOSAIC estimation supplying AMARA's coordinated environment |
| Input information | Simulated angle measurements with false detections; no prior orbit, no object count, no object assignment | A synthetic catalogue issued every six hours, with scheduled uncertainty that additional tracking reduces | Orbit files estimated from simulated observations |
| Output information | Estimated orbits with covariance, scored against simulation truth after the search ends | Tracking requests, tracking assignments and selected maneuver options, validated by software | Operational decisions made on estimated orbits and estimated uncertainty |
| Implementation status | Completed study on eight synthetic events | Four formal evaluation campaigns completed | Not implemented. An orbit determination step for the AMARA scenario is in development, with its method fixed before its evaluation campaigns |
| Verification status | Experimental findings under matched models; main results computed a second time by independent code. No comparison with real measurements | All eleven scored acceptance criteria satisfied on four of four campaigns; independent recount of the records | Evaluation pending |
| Synthetic event | NASA standard breakup model; about 41 fragments per event at 800 km | 20 synthetic fragments, with intentionally constructed close approaches to six satellites near 550 km | To be defined |
| Documentation | [MOSAIC: LEO fragmentation recovery](https://github.com/contrerasr92/mosaic-showcase/blob/main/applications/leo-fragmentation/README.md) | [Coordinated AI operations](coordinated_operations.md) | This document and the [roadmap](roadmap.md) |

The two completed investigations do not share a scenario. Their fragment populations, altitudes, observation models and
time scales differ, so a result of one cannot be inserted into the other.

Evaluating numerical estimation and operational reasoning independently has three uses in this program. A fault can be
attributed to one component: an estimator is judged against a known truth by recovery, error and covariance consistency,
and an operator role is judged against procedures and mission outcomes. The operator roles can be developed against a
catalogue of controlled quality while the estimation matures. Each component also keeps a verification record that
does not depend on the other.

Verification of an individual component does not validate an integrated system. The coordinated campaigns establish
that the roles follow their procedures when the stated uncertainty is correct and improves on schedule. They establish
nothing about roles working from estimated orbits.

## What an integrated investigation has to establish

The properties of an estimated catalogue that the MOSAIC study measured are the ones the coordinated roles have not
met.

| Property of an estimated catalogue | Evidence in the MOSAIC study | Consequence for the operator roles |
|---|---|---|
| Some fragments have no orbit | Mean recovery of 46 % to 73 % of the fragments seen after three nights | A close approach with an uncatalogued fragment cannot be requested, assessed or avoided |
| The stated covariance can be too small | 79 % inside the 90 % level in the default configuration | A collision probability calculated from it is not conservative, and the test of whether a close approach can be assessed is affected |
| One fragment can appear as several objects | 391 objects stated for 327 fragments seen, default configuration, three nights | Tracking capacity is spent on duplicates |
| The object count is unreliable | Stated range contains the true count in none to two of eight events | The SDA operator's judgement that an event is over rests on counts |
| Orbits improve in steps, with data | One batch search per night of data | The six-hour catalogue cycle and the scheduled improvement of the coordinated scenario have no counterpart yet |

An orbit determination step for the AMARA scenario is in development. Its method was fixed before its evaluation
campaigns, and no result of it is published. Until it has been evaluated, the integrated investigation remains an
objective, and the capability milestone that depends on it is listed as in development in the
[roadmap](roadmap.md).

## Kinds of information kept apart

| Kind of information | Meaning in these investigations |
|---|---|
| Simulation truth | The true states held by the simulator. Used for propagation and for scoring; never shown to an estimator or an operator role |
| Synthetic observations | Simulated angle measurements, as in the MOSAIC study. AMARA's coordinated investigation contains none of the fragments |
| Simulated catalogue information | AMARA's orbit files, derived from the truth by a stated schedule |
| Observation-derived orbital estimates | Orbits estimated from observations by numerical software. Produced in the MOSAIC study; not used in a published AMARA campaign |
| Estimated covariance | The uncertainty an estimator states for its own estimate, which may be inconsistent with its actual error |
| AI operational decisions | Selections made by a language model role among calculated options, recorded with the procedure it cites |
| Conventional automation | Rule-based software that commands maneuvers without a model |
| Independent scoring | Evaluation against acceptance criteria fixed in advance, from the true states and the decision records |

## Limitations

- The MOSAIC results summarized here are experimental findings under matched models on eight synthetic events, with
  the limitations listed above. They have not been compared with real measurements.
- The AMARA coordinated investigation uses a synthetic catalogue. Its results do not show that the roles can work from
  estimated orbits.
- The two investigations use different synthetic events and cannot be combined numerically.
- No integrated investigation has been run. Statements about it in this document describe an objective.
- The summary of the MOSAIC study is abridged. Where this document and the MOSAIC documentation differ, the MOSAIC
  documentation is authoritative.

## Provenance

| Content | Source |
|---|---|
| MOSAIC study figures | The public [MOSAIC documentation](https://github.com/contrerasr92/mosaic-showcase) as published on 13 December 2026, checked against the study's result file and the record of the three repeated events |
| MOSAIC version of the AMARA campaigns | Release 1.0.0, commit `ca97518cd6951a7718d935adfd70332e9c1f71c5`, as recorded in the AMARA results |
| AMARA coordinated investigation | [Coordinated AI operations during an orbital breakup](coordinated_operations.md) |

The figures of the MOSAIC study are transcribed from its published documentation and are not recalculated by the AMARA
documentation build. Related documents: [system architecture](architecture.md), [roadmap](roadmap.md) and
[glossary](glossary.md).
