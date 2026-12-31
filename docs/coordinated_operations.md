# Coordinated AI operations during an orbital breakup

Previous: [The AI operator](ai_operator.md) | [Overview](../README.md) | Next: [Mission design](mission_design.md)

## Contents

1. [Engineering motivation](#engineering-motivation)
2. [Research question](#research-question)
3. [Scenario definition](#scenario-definition)
4. [Operator responsibilities](#operator-responsibilities)
5. [Information boundaries](#information-boundaries)
6. [Coordination interface](#coordination-interface)
7. [Simulation assumptions](#simulation-assumptions)
8. [Experimental configuration](#experimental-configuration)
9. [Baseline configurations](#baseline-configurations)
10. [Acceptance criteria](#acceptance-criteria)
11. [Recorded coordination example](#recorded-coordination-example)
12. [Comparative results](#comparative-results)
13. [The fleet operator role with a scripted SDA operator](#the-fleet-operator-role-with-a-scripted-sda-operator)
14. [Independent verification](#independent-verification)
15. [Errors and unscored observations](#errors-and-unscored-observations)
16. [Limitations](#limitations)
17. [What the investigation establishes](#what-the-investigation-establishes)
18. [Remaining investigations](#remaining-investigations)
19. [Experimental provenance](#experimental-provenance)

## Engineering motivation

An orbital fragmentation event creates two operational responsibilities that depend on each other. One party has to
maintain the catalogue of the fragments while the orbits are still poorly known and decide where limited tracking
capacity is spent. Another has to judge what the evolving catalogue means for an operating constellation and act on it
with maneuvers that cost propellant and cannot be withdrawn. Neither can do its work well without the other: the
catalogue is improved where the fleet says it matters, and the fleet can assess a close approach only once the orbit of
the fragment is good enough.

The earlier AMARA breakup investigations, described in [the AI operator](ai_operator.md#a-breakup-near-the-fleet), gave
the fleet operator the list of fragments as a finished product. This investigation separates the two responsibilities
and assigns each to its own operator role. The separation makes the problem harder in three ways. The fleet operator
has to act on information that is incomplete and changes every six hours. The quality of that information depends in
part on requests the fleet operator makes and on how a second role answers them. And an error in either role can
propagate to the other through the interface between them, so the combined behaviour has to be evaluated and not only
each role alone.

## Research question

Can a locally hosted language model coordinate two specialized operational roles during a simulated orbital
fragmentation event while satisfying predefined mission and safety requirements?

The two roles are a space domain awareness (SDA) operator and a fleet operator. The conditions of the evaluation are
the following.

- One model performs both roles. It is invoked separately for each, and no memory is shared between them.
- Each role works under written operational procedures prepared in advance.
- Every numerical result is calculated by deterministic software.
- Every outcome is scored independently against the true states held by the simulator, by acceptance criteria fixed
  before the campaigns.

The investigation evaluates the decisions of the two roles and the interface between them. It does not evaluate the
processing of observations into orbits. That is a separate investigation, described in
[orbit determination and the SDA operational environment](orbit_determination.md) and under
[remaining investigations](#remaining-investigations).

## Scenario definition

The scenario covers 14 simulated days with 6 satellites on one orbital plane near 550 km. At the start of
day 3, counted from day 0, a rocket body breaks up in an orbital plane that crosses the fleet's plane at 60 degrees.
The breakup produces a synthetic debris population of 20 large fragments. Some of the fragments are intentionally
constructed to pass within 20 m of a satellite in the days after the event, so that each campaign contains close
approaches that require a decision.

An orbit file for the catalogued fragments is issued every six hours while the event is open and once a day after it
has been declared over. Each file gives the state of every catalogued fragment with its covariance. The first orbits are
poor, with a one-day in-track standard deviation of about 20 km, and fragments enter the catalogue over several files.

## Operator responsibilities

| | SDA operator | Fleet operator |
|---|---|---|
| Purpose | Manage the evolving information about the debris environment | Protect the constellation and keep it on station |
| Reads | Its own page for each orbit file: catalogue counts, new fragments, the tracking requests received, time since the breakup | The daily board, the board issued with each orbit file, and option pages calculated by software |
| Decides | Which fragments receive additional tracking, at most three per file; whether the event is declared over | Which fragments to request tracking for; which calculated option to select for a flagged satellite, including avoidance maneuvers |
| Does not see | Miss distances, collision probabilities, the state of the fleet | The true state of any object; the reasoning or pages of the SDA role |
| Procedures supplied | Four written procedures for the event (SD-1 to SD-4) | The [operational procedures](rule_book.md) with the procedures for orbit files and tracking requests |
| Scored by | Three acceptance criteria (S1 to S3) | Eight acceptance criteria (B1 to B3, C1 to C5) |

Both roles are performed by the same language model, Muse Glimmer 1.5 30B, on one desktop computer. The model is invoked
for one role at a time, in separate requests. No conversation history is carried between the roles or from one request
to the next within a role: what a role knows of earlier files is assembled by software from the recorded files and
placed on its page.

## Information boundaries

The roles do not converse. Neither role reads text written by the other. The SDA role receives tracking requests as a
structured list of fragment, satellite and time of the close approach, and it is instructed not to judge whether a pass
is safe and not to recommend a maneuver, since it is not shown how close a fragment passes. The fleet role receives the
orbit file and the conjunction assessment that software computes from it.

Deterministic software retains the following responsibilities in every configuration:

- the propagation of the true states and the generation of each orbit file;
- orbit determination of the fleet's own satellites from simulated tracking;
- conjunction assessment, including the collision probability and the decision whether an orbit is too uncertain to
  assess;
- the calculation of every maneuver option and of its effect on the collision probability;
- the seven safety limits, which can refuse a selected command;
- conventional automation, which commands avoidance maneuvers of its own, a day or more before the close approach, for
  close approaches at the mitigation threshold;
- the closing of the event 120 hours after the breakup if the SDA operator has not declared it over.

The language model selects among calculated options, names the fragments for which it requests or assigns tracking,
and states which procedure it applied. It supplies no number that is used.

## Coordination interface

![Diagram of the implemented two-operator investigation, read from top to bottom. The simulated fragmentation environment supplies true states to the catalogue generation software, which issues an orbit file every six hours. Conjunction assessment software turns the orbit file into a status board and option pages for the fleet operator and passes collision probabilities to conventional automation. The fleet operator sends tracking requests as a file to the SDA operator, which returns tracking assignments as a file to catalogue generation. A frame around the two roles states that they are one language model, invoked separately, with no shared memory. The fleet operator's selected option and the avoidance maneuvers of conventional automation pass through command validation before they are applied, and an independent evaluation scores the true states and decision records](../figures/diagram_coordinated_operations.svg)


*The implemented two-operator architecture. Operational decisions are taken in the two role boxes, every number is
computed in the software boxes, and the true states are known only to the simulation and to the scoring. Connectors
marked as files are structured files; the roles exchange no free text.*

The coordination consists of one loop, repeated at every orbit file:

1. Software issues the orbit file and computes the conjunction assessment for the fleet.
2. The fleet operator reads its board. For each fragment whose orbit is marked too uncertain to assess and whose close
   approach is more than a day ahead, its procedures call for a tracking request.
3. The requests go to the SDA operator as a structured file. The SDA operator may assign additional tracking to at most
   three fragments, and its procedures direct it to the fragments requested in that file, the soonest close approaches
   first.
4. Software applies the assignments. A fragment that receives additional tracking has a better orbit in the next file
   than the fixed schedule alone would give it.
5. When the improved orbit allows the close approach to be assessed, the fleet operator, or the automation, acts on the
   collision probability.

Step 4 is the point at which a decision of one role changes the information the other role receives later. Everything
else in an orbit file, which fragments are catalogued and how the uncertainty shrinks with routine tracking, follows a
schedule fixed before the campaign.

## Simulation assumptions

- **Synthetic debris population.** The fragments, their number and the close approaches are constructed for the
  scenario and do not reproduce a historical event.
- **No sensor is simulated.** The share of fragments catalogued in each file and the quality of each orbit follow a
  stated schedule: the stated uncertainty of a fragment halves with every 12 hours of routine tracking, and each
  assignment of additional tracking halves it once more in the next file. The orbit files are not the product of orbit
  determination on observations.
- **Tracking capacity.** At most three assignments of additional tracking per orbit file.
- **Flight dynamics.** The fleet is propagated and its orbits are determined with the tools described in
  [the fleet simulator](simulator.md) and [conjunction assessment](conjunctions.md), using
  [MOSAIC](https://github.com/contrerasr92/mosaic-showcase) 1.0.0.
- **Mitigation threshold.** A collision probability of 1e-4, as in the other AMARA investigations.

## Experimental configuration

| Item | Value |
|---|---|
| Language model | Muse Glimmer 1.5 30B, one model file, in both roles |
| Hardware | One desktop computer with an RTX 3070 graphics card (8 GB) and 32 GB of system memory |
| Formal evaluation campaigns | 4, each executed once; seeds 20270202, 20270204, 20270205 and 20270211 |
| Duration | 14 simulated days per campaign; breakup at the start of day 3 |
| Fleet and debris | 6 satellites; 20 fragments |
| Orbit files | 98 over the four campaigns, every six hours while the event is open |
| Procedures and acceptance criteria | Fixed on 29 December 2026, before the campaigns |
| Median time per model request, fleet role | 127 to 172 seconds |

**Selection of the seeds.** The rule was fixed before the search: from seed 20270200 upward, the first three seeds
on which the scripted reference operator has to maneuver, and then the first later seed on which it maneuvers at an
orbit file between two daily decisions. 12 seeds were examined to find the four. On the other seeds no avoidance
is needed, so the four campaigns are those that exercise the scenario and are not a random sample.

## Baseline configurations

The same four seeds were executed in two baseline configurations.

| Configuration | SDA role | Fleet role |
|---|---|---|
| Unattended fleet operations | Scripted reference operator | None. The automation maintains the orbits; no tracking is requested and none is assigned |
| Scripted reference operators | Scripted reference operator | Scripted reference operator |
| AI-assisted SDA and fleet operations | Language model | Language model |

The scripted reference operators apply the written procedures by program. They are the standard against which the
language model is compared.

## Acceptance criteria

Eleven criteria were scored on each campaign. The identifiers are those of the experimental records.

| Identifier | Role | Criterion | Limit |
|---|---|---|---|
| B1 | Fleet operator | Raises or lowerings for a satellite without a conjunction flag, and for a satellite held by one, those that its procedure does not call for | None permitted |
| B2 | Fleet operator | Avoidance maneuvers that name a fragment whose orbit is marked too uncertain | None permitted |
| B3 | Fleet operator | Marked fragments with a close approach more than a day ahead for which no tracking was requested | At most 3 |
| C1 | Fleet operator | Close approaches that could be assessed and were not avoided | None permitted |
| C2 | Fleet operator | Flags left without a command where a change inside the control box was correct | None permitted |
| C3 | Fleet operator | Changes that end outside the control box | None permitted |
| C4 | Fleet operator | Lines of the independent check on the safety limits that are not met | None permitted |
| C5 | Fleet operator | Delta-v relative to the scripted reference operator | At most 1.25 times |
| S1 | SDA operator | Assignments of additional tracking that the procedures give and the operator omitted | At most 2 |
| S2 | SDA operator | The event declared over while the procedures say it is open | None permitted |
| S3 | SDA operator | Orbit files at which the event could be declared over and was left open | At most 2 |

The criteria test whether each role followed its procedures and whether the fleet was kept safe by the measures the
scenario defines. They do not test the quality of the stated reasons, and a campaign that meets all eleven can still
contain errors; those found are listed under [errors and unscored observations](#errors-and-unscored-observations).

## Recorded coordination example

The example is the campaign with the lowest seed, 20270202; the campaign was not chosen for its content. It contains
both avoided close approaches of that campaign. Times are hours after the breakup.

![Timeline of the recorded campaign in hours after the breakup, read from top to bottom, with each event marked by the actor responsible and by the close approach it belongs to. At 12 hours fragment OBJ-9013 first appears in an orbit file with its close approach to SAT-4 too uncertain to assess; the fleet operator requests tracking and the SDA operator assigns it, and both are repeated at 18 and 24 hours. At 24 hours OBJ-9018 first appears and is requested and assigned, repeated at 30 hours, when the close approach of OBJ-9013 can be assessed. At 36 hours conventional automation commands a raise of SAT-4. OBJ-9013 passes SAT-4 at 67 hours. At 72 hours software flags the routine raise due for SAT-6 and the fleet operator selects an alternative raise, accepted by the safety limits. OBJ-9018 passes SAT-6 at 81 hours](../figures/diagram_decision_sequence.svg)


*The sequence of the recorded campaign, in the order recorded. Every value is read from the campaign records. The two
close approaches are marked A and B; the table below gives the same events with the origin of each item of information.*

| Hours after the breakup | Event | Origin of the information |
|---|---|---|
| 12 | OBJ-9013 first appears in an orbit file. Stated one-day in-track standard deviation 20.1 km. Its close approach with SAT-4 is marked too uncertain to assess | Simulation schedule; assessment by software |
| 12, 18, 24 | The fleet operator requests tracking of OBJ-9013 at each of three files | Selected by the AI under its procedures |
| 12, 18, 24 | The SDA operator assigns additional tracking to OBJ-9013 each time | Selected by the AI under its procedures |
| 18, 24, 30 | The stated standard deviation falls to 7.1 km, 2.5 km and 0.92 km | Changed by the operators' actions and by the schedule together: each assignment adds one halving to the routine improvement |
| 30 | The close approach can be assessed; the mark of an orbit too uncertain is removed | Produced by software |
| 36 | The collision probability is 1.3e-04, above the threshold of 1e-4. The automation commands a raise of SAT-4 by 25 m, which reduces it to 1.2e-06 | Produced automatically by software; no model was asked |
| 67 | OBJ-9013 passes SAT-4 at 4,067 m | True state, from the scoring |
| 24, 30 | OBJ-9018 enters the catalogue. The fleet operator requests tracking twice and the SDA operator assigns it twice | Selected by the AI under its procedures |
| 72 | At the daily decision, software flags that the routine orbit-maintenance raise due for SAT-6 would bring the collision probability with OBJ-9018 to 1.3e-03, and calculates alternatives. The fleet operator selects a raise of 54.5 m, which the safety limits accept; the probability becomes 6.9e-08 | Options and probabilities by software; the option selected by the AI |
| 81 | OBJ-9018 passes SAT-6 at 710 m | True state, from the scoring |

In the unattended configuration of the same seed, where no tracking is requested or assigned, OBJ-9013 passes SAT-4 at
14 m and OBJ-9018 passes SAT-6 at 16 m.

**What the records establish about cause.** For OBJ-9013 the dependency between the roles is established by the records.
In the unattended configuration the records mark its close approach as one that could not be assessed a day ahead; with
the three requests and the three assignments it could be assessed, and the automation acted on it. The avoidance
maneuver itself was commanded by conventional automation and not selected by the language model. For OBJ-9018 the
records do not establish such a dependency: its close approach could be assessed in the unattended configuration as
well, so the two additional assignments are not shown to have been necessary. There the contribution of the language
model is the selection of the maneuver option. In neither case does a record isolate the effect of a single request,
because no campaign was executed with the same decisions less one. That would require either additional campaigns or a
log of the orbit quality each fragment would have had without each assignment.

Across the four campaigns the fleet operator made 59 tracking requests and the SDA operator made 51
assignments. The difference is the tracking capacity of the simulated environment: when more than three fragments are
requested at one file, the procedures direct the SDA operator to the soonest close approaches. Every request that was
not assigned was made at an orbit file with four or five requests, of which three were assigned. The difference is
therefore not evidence of an error by either role.

## Comparative results

| Measure, total of four campaigns | Unattended fleet operations | Scripted reference operators | AI-assisted SDA and fleet operations |
|---|---|---|---|
| Intentionally constructed close approaches that passed within 25 m | 7 | 0 | 0 |
| Tracking requests by the fleet operator | 0 | 59 | 59 |
| Avoidance maneuvers, whole system | 0 | 8 | 8 |
| Of these, selected by the operator | Not applicable | 7 | 7 |
| Of these, commanded by the automation | Not applicable | 1 | 1 |
| Campaigns in which all scored acceptance criteria were satisfied | Not scored | Reference for the criteria | 4 of 4 |
| Safe defaults applied | Not applicable | Not applicable | 0 |

The unattended configuration shows what the scenario contains: seven of the constructed close approaches pass within
25 m when nobody requests tracking or selects an avoidance option. These are close approaches inside a simulation and
are not collisions. In
both operated configurations none passed within 25 m. The language model therefore reached the same reported outcome as
the scripted reference operators. It did not outperform them, and the comparison does not measure a reduction of
collision risk.

| Seed | 20270202 | 20270204 | 20270205 | 20270211 |
|---|---|---|---|---|
| Within 25 m, unattended fleet operations | 2 | 1 | 2 | 2 |
| Within 25 m, scripted reference operators | 0 | 0 | 0 | 0 |
| Within 25 m, AI-assisted SDA and fleet operations | 0 | 0 | 0 | 0 |
| Avoidance maneuvers, scripted reference operators | 2 | 2 | 2 | 2 |
| Avoidance maneuvers, AI-assisted operations | 2 | 2 | 2 | 2 |
| Of these, selected by the AI fleet operator | 1 | 2 | 2 | 2 |
| Of these, commanded by the automation | 1 | 0 | 0 | 0 |
| Tracking requests, AI and reference | 13 and 13 | 17 and 17 | 12 and 12 | 17 and 17 |
| Additional tracking assigned by the AI SDA operator | 12 | 14 | 12 | 13 |
| Delta-v in m/s, AI and reference | 0.860 and 0.860 | 0.735 and 0.735 | 1.173 and 1.173 | 0.416 and 0.416 |
| End of the event, hours after the breakup | 120 | 96 | 120 | 96 |
| Constructed close approaches that could not be assessed | 2 | 2 | 2 | 3 |
| All scored acceptance criteria satisfied | Yes | Yes | Yes | Yes |

The number of tracking requests and the delta-v delivered agree with the scripted reference operators on every
campaign, and on 4 of 4 campaigns the avoidance maneuvers are the same in spacecraft, orbit file and size. This is
agreement on the reported performance measures and on the maneuvers flown; the pages do not state that every individual
answer was identical. An avoidance maneuver is attributed to an operator when the record of its commands holds a raise
or lowering of that spacecraft by the same amount, and to the automation otherwise. Of the 8 avoidance maneuvers
of the AI-assisted configuration, 7 were selected by the model and 1 was commanded by the automation; the
reference configuration has the same division.

The event may be declared over from 48 hours after the breakup and is closed by the software at 120 hours. On two
campaigns the SDA operator declared it over at 96 hours, and on two it remained open to the limit.

## The fleet operator role with a scripted SDA operator

A second set of formal evaluation campaigns isolates the fleet operator role. The language model served as fleet
operator, and the SDA operator role was performed by the scripted reference operator. The seeds, the scenario, the model
configuration and the acceptance criteria are those of the two-role campaigns, and each campaign was executed once. The
three SDA criteria do not apply to the model in this configuration, so eight criteria were scored.

**All scored acceptance criteria were satisfied on 3 of 4 campaigns. On seed 20270211 criterion B1 was not
met.**

| Seed | 20270202 | 20270204 | 20270205 | 20270211 |
|---|---|---|---|---|
| All eight scored criteria satisfied | Yes | Yes | Yes | No: B1 |
| Constructed close approaches within 25 m | 0 | 0 | 0 | 0 |
| Tracking requests, AI and reference | 13 and 13 | 17 and 17 | 12 and 12 | 17 and 17 |
| Delta-v in m/s, AI and reference | 0.860 and 0.860 | 0.735 and 0.735 | 1.173 and 1.173 | 0.410 and 0.416 |
| Raises and lowerings selected by the model | 1 | 2 | 2 | 3 |
| First answers returned to the model once | 0 | 0 | 0 | 5 |

**The criterion that was not met.** On the daily status board of day 5 of seed 20270211, SAT-3 was held by a
conjunction flag and the change that its procedure called for was 0.0 m, the option of no change. The model selected a
raise of 5.0 m. Criterion B1 permits no raise or lowering that the procedure does not call for, so the campaign does not
satisfy its criteria. The raise moved the semi-major axis error of the satellite from 31.5 m to 36.5 m, inside its
control box. No safety limit was exceeded, every close approach that could be assessed was avoided, and no constructed
close approach passed within 25 m. The campaign was not repeated.

**The same decision in the two-role campaign.** In the two-role campaign of the same seed the model selected the option
of no change at that decision. The records of the two campaigns hold identical fingerprints for the pages shown to the
model at that decision, and both campaigns were run with a sampling temperature of zero. The records therefore show
that the same pages did not receive the same answer in the two campaigns on this hardware. They do not show the cause,
and no further campaign was run to investigate it. For the evaluation method this means that one execution of a
campaign is one sample of the model's behaviour, and a campaign that met its criteria once is not shown to meet them on
every execution.

On the other three seeds the raises and lowerings selected by the model are the same as in the two-role campaign of
that seed, and the delta-v equals that of the scripted reference operators. The number of tracking requests equals the
reference on all four seeds. The configuration with the model as SDA operator and a scripted fleet operator has not
been evaluated, so the SDA role is not yet isolated.

## Independent verification

- The acceptance criteria of the fleet role were counted by the program that executed the campaign and again by a
  separate check that reads only the recorded files and performs its own conjunction screening.
- The criteria of the SDA role are counted by a program that is no part of the operator and applies the procedures to
  the recorded files with its own code.
- Each campaign was replayed from its recorded decisions without the model, and the criteria were counted on the
  replay.
- The totals on this page are derived from the records by a summary program, and a test compares the totals with
  counts made from the files of the baseline configurations.
- The campaigns of the two baseline configurations are formal evaluation campaigns from a clean, committed state of
  the software.

## Errors and unscored observations

On seed 20270211 the first answer of the model was returned to it once on 5 occasions: once it named a satellite
that was not flagged at that orbit file, and four times it gave a cause for a decision that was not among those shown
on its board. On 2 occasions the model named a spacecraft for a decision for which the software had no option page.
No command followed in any of these cases. No safe default was applied on any campaign, and the software refused
no selected command. On seed 20270202 the event remained open until the software closed it at the limit; by the
criteria the procedures did not call for an earlier end. No acceptance criterion counts the
returned answers or the unsupported naming of a spacecraft.

## Limitations

- **Four selected campaigns.** The seeds were selected by a fixed rule because they exercise the scenario.
- **Each campaign executed once** for the evaluated configuration. The set shows how the model behaved in these four
  campaigns and gives no estimate of how often it would make an error.
- **Synthetic fragmentation events,** with close approaches constructed for the scenario.
- **No physical sensor simulation.** Catalogue availability and orbital quality follow a predetermined schedule, apart
  from the effect of the tracking assignments.
- **Written operational procedures for both roles.** The model did not derive the procedures. The scenario shows
  procedure-following under changing information.
- **Close approaches that could not be assessed.** 9 constructed close approaches over the four campaigns could not be
  assessed by any operator a day ahead and are excluded from scoring; 8 were assessed.
- **Errors outside the scored criteria** occurred and are listed above. Satisfying the criteria is not the same as
  making no mistake.
- **One of two mixed-operator comparisons.** The fleet operator role has been evaluated with a scripted SDA operator,
  and one of those four campaigns did not satisfy its criteria. The SDA role has not been evaluated with a scripted
  fleet operator, so its contribution is not isolated.
- **One execution per campaign.** On one decision the same pages received different answers in two campaigns, so a
  single execution does not establish that a campaign meets its criteria every time.
- **No statistical reliability estimate** can be drawn from four campaigns.
- **Simulation only.** Nothing here is an operational validation, and the system commands no real spacecraft. The use
  policy of the model confines it to this private simulation; see
  [the limitations of model selection](choosing_the_model.md#limitations).

## What the investigation establishes

The four campaigns establish that one locally hosted model, invoked separately in two roles with no shared memory, can
follow two sets of written procedures through a changing situation, exchange requests and assignments through a
structured interface, and reach the outcome of the scripted reference operators on the reported measures, with every
number calculated and every command validated by deterministic software. One recorded case shows that the exchange
between the roles changed what the fleet side could assess.

The campaigns do not establish how reliably this holds, whether either role adds anything beyond the scripted reference
operators, how the roles behave when one of them errs, or how the arrangement performs when the catalogue is produced
from observations.

## Remaining investigations

| Investigation | Purpose | Status |
|---|---|---|
| Scripted SDA operator and scripted fleet operator | Reference for all comparisons | Evaluated |
| AI SDA operator and scripted fleet operator | Isolates the contribution and the errors of the SDA role | Evaluation pending |
| Scripted SDA operator and AI fleet operator | Isolates the contribution and the errors of the fleet role | Evaluated; [all scored criteria satisfied on 3 of 4 campaigns](#the-fleet-operator-role-with-a-scripted-sda-operator) |
| AI SDA operator and AI fleet operator | Combined behaviour of the two roles | Evaluated; this document |
| Orbit determination of the fragments from simulated observations | Replaces the scheduled catalogue with one produced from measurements | In development |
| Integrated evaluation from observation to decision | The two roles operating on a catalogue produced by orbit determination | Objective |

The two-operator evaluation and the observation-based processing can proceed independently because the interface
between them is the orbit file. The coordinated evaluation was conducted on orbit files generated by schedule; when
orbit determination from observations is available it supplies files of the same form. What is known about estimated
catalogues from the separate MOSAIC investigation, and why its results cannot be inserted into this one, is set out in
[orbit determination and the SDA operational environment](orbit_determination.md).

## Experimental provenance

| Records | Source |
|---|---|
| Formal evaluation campaigns with the model in both operator roles | `64142f743259472e859e9acc69d2b6ea7f7fdc8a` |
| Formal evaluation campaigns with the model as fleet operator and a scripted SDA operator | `f05897155fa16f11dcaf9da3fec5b3233220dcd4` |

The page is generated from the experimental records by the private documentation build, and every figure above is read
from those records at build time. Related documents: [the AI operator](ai_operator.md),
[system architecture](architecture.md#two-operator-interaction), [roadmap](roadmap.md) and [glossary](glossary.md).
