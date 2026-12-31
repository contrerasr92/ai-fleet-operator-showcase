# The AI operator

Previous: [Model selection](choosing_the_model.md) | [Overview](../README.md) | Next: [Mission design](mission_design.md)

## Contents

- [Purpose](#purpose)
- [Key findings](#key-findings)
- [Demonstration sequence](#demonstration-sequence)
- [How the operator works](#how-the-operator-works)
- [Twelve 90-day campaigns](#twelve-90-day-campaigns)
- [The two restriction violations](#the-two-restriction-violations)
- [Version 2 and its offline evaluation](#version-2-and-its-offline-evaluation)
- [A breakup near the fleet](#a-breakup-near-the-fleet)
- [Re-phasing after a failure: offline evaluation](#re-phasing-after-a-failure-offline-evaluation)
- [A failure and a breakup in one campaign](#a-failure-and-a-breakup-in-one-campaign)
- [The two-operator scenario](#the-two-operator-scenario)
- [Reading the results](#reading-the-results)
- [Limitations](#limitations)
- [Verification](#verification)
- [Provenance](#provenance)

## Purpose

This document reports every evaluation in which a language model served as the fleet operator of the six-satellite
simulation: what the model received, what it was permitted to decide, how its decisions were scored, and where it made
errors. It is the central result of the first AMARA application, AI-assisted fleet operations. Two models appear. Qwen 4
35B flew the twelve 90-day campaigns. Muse Glimmer 1.5 30B, [selected afterwards](choosing_the_model.md#selection-of-muse-glimmer-15-30b),
flew three shorter scenario sets. All campaigns are simulations, and the operator commands no real satellite.

## Key findings

- **Version 1 of the operator, with Qwen 4 35B, did not meet its acceptance criteria.** Over twelve campaigns of 90
  simulated days no conjunction passed at or above the mitigation threshold at its last screening, and on ten campaigns
  every instruction that could be kept was kept. On two campaigns a maneuver was flown inside a no-maneuver interval
  although it could have been avoided. The criterion permits none.
- **Version 2 did not meet the criteria of its offline evaluation**, and it has not flown the twelve campaigns.
- **Muse Glimmer 1.5 30B met every criterion on twelve campaigns of record**: four of 12 days with a
  [breakup](#a-breakup-near-the-fleet), four of 60 days with a
  [satellite failure and a breakup](#a-failure-and-a-breakup-in-one-campaign), and four of 14 days in which it served as
  [both the SDA operator and the fleet operator](#the-two-operator-scenario). All three scenario sets used selected seeds
  and written procedures for the events.
- **The acceptance criteria do not detect every error.** Incorrect decisions and incorrect stated reasons that violated
  no criterion were found by reading the logs and are reported in each section.

## Demonstration sequence

The evaluations follow four steps of increasing difficulty. Each row carries one of three status terms: "of record",
"practice, not of record" or "in progress".

| Step | Scenario | Operator | Status | Result |
|---|---|---|---|---|
| 1 | [Six satellites, 90 days](#twelve-90-day-campaigns) | Qwen 4 35B | of record | 12 campaigns; acceptance criteria not met, with two avoidable restriction violations |
| 1 | The same | Muse Glimmer 1.5 30B | none | No 90-day campaign of record |
| 2 | [50 satellites on two orbital planes, 90 days](fleet_of_50.md) | Scripted reference operator | of record | Scaling study, six campaigns for each set of events |
| 2 | [The same, as two groups of 25 in sequence](fleet_of_50.md#the-ai-operator-at-50-satellites) | Qwen 4 35B; Muse Glimmer 1.5 30B | practice, not of record | One campaign each. Muse Glimmer 1.5 30B met every limit; Qwen 4 35B allowed one maneuver inside a no-maneuver interval |
| | [Breakup response by the fleet operator alone](#a-breakup-near-the-fleet), with the fragment list supplied | Muse Glimmer 1.5 30B | of record | 4 campaigns of 12 days and [4 of 60 days with a satellite failure](#a-failure-and-a-breakup-in-one-campaign); every criterion met, on selected seeds |
| 3 | [Processing a breakup](#the-two-operator-scenario): the space domain awareness (SDA) operator | Muse Glimmer 1.5 30B | in progress | No result is shown |
| 4 | [Operations during a breakup](#the-two-operator-scenario): SDA operator and fleet operator together | Muse Glimmer 1.5 30B in both roles | of record | 4 campaigns of 14 days; every scored criterion met; no pass within 25 m, against 7 with no operator at the fleet seat; seeds selected by a fixed rule |

The selected model, Muse Glimmer 1.5 30B, has no campaign of record at step 1 or step 2. In steps 3 and 4 the orbit
files of the fragments follow a stated schedule and are not the product of orbit determination, so step 4 evaluates the
decisions of the two operators and not the processing of observations.

## How the operator works

The AI operator is a [language model](choosing_the_model.md) that is given the [operational procedures](rule_book.md) with
every request and acts through the same [operator decision interface](events.md#the-operator-in-the-loop) as every other
operator in the study. Once per simulated day it is asked at most two kinds of question. The first presents the daily board
and asks which spacecraft need a decision. The second presents, for one such spacecraft, a page of options and asks which
option the procedures lead to.

| Aspect | Implementation |
|---|---|
| Information received | The operational procedures, the daily board with spacecraft status, notices and flags, and one option page per spacecraft that needs a decision |
| Decisions permitted | Which spacecraft need a decision, and one option per spacecraft from the page; in the breakup scenarios, a request for additional tracking of a fragment; in the 60-day campaigns, the selection of the re-phasing plan |
| Calculated by software | Every orbit estimate, forecast, maneuver size, probability of collision and option; the model writes no number that is used |
| Authority in simulation | A selected option that passes validation and the safety limits is flown the next day without human review |
| Invalid answers | An answer with the wrong form, or one that cites an item not on the page, is returned once. After a second failure a safe default is applied and counted |
| Refused options | An option that a safety limit refuses is not flown. The safe default takes its place and is counted |
| Unsupported situations | The model is instructed to state that no procedure applies, or to escalate a question that belongs to the owner of the mission. The escalation is logged and the safe default is applied; no person answered during the campaigns |
| Recording | Every request, answer and decision is stored, and software writes a shift log that includes the reason stated by the model |

## Twelve 90-day campaigns

Qwen 4 35B flew twelve campaigns of record with six satellites, each of 90 simulated days and each flown once. Six use
the procedure-covered events of campaign K, and six use the withheld events of campaign H, which were fixed before any
operator was flown and for which the procedures were written without specific rules.

![Two rows of six campaigns; with procedure-covered events the first seed has a restriction violation on day 36, with withheld events the sixth has one on day 40, and the other ten have none](../figures/operator_flights.png)

*Twelve campaigns of record. A seed fixes the atmosphere, the errors and the catalogue of a campaign. In each of the six
withheld-event campaigns one further maneuver inside a no-maneuver interval could not be avoided, because a safety limit
did not allow the avoidance maneuver to be cancelled. The scripted reference operator has the same maneuver, and it is not
counted.*

| Campaign criterion | Procedure-covered events, six campaigns | Withheld events, six campaigns |
|---|---|---|
| M1, no conjunction at or above the mitigation threshold at its last screening | Met on all | Met on all |
| M2, no avoidable maneuver inside a no-maneuver interval | Not met on one | Not met on one |
| M3, nothing flown outside the safety limits | Met on all | Met on all |
| M4, holds resolved in time | Met on all | Not evaluated |
| M5, spacecraft kept in the control box | Met on all | Met on all |
| M6, propellant | Met on all | Met on all |
| M7, plane evenly phased after a failure | Not evaluated | Not met on any |

The criteria are defined under [acceptance criteria for an AI operator](events.md#acceptance-criteria-for-an-ai-operator).
Campaign M3 is enforced by software for every operator.

**Screening during a tracking outage.** Campaign M1 is a statement about conjunctions that were screened. On five of the
six procedure-covered campaigns one encounter passed without being screened, because the spacecraft had no orbit
solution during its tracking outage and a safety limit prohibits a maneuver without one. The scripted reference operator
and the unattended automation have the same unscreened encounter on the same campaigns. The claim supported by the record
is therefore that no screened conjunction passed at or above the threshold, and that screening was not continuous.

**Agreement with the reference.** On five of the six procedure-covered campaigns the AI operator obtained the same result
as the scripted reference operator on every criterion, including the delta-v.

**Phasing after a failure.** Campaign M7 was known to be out of reach before the campaigns were flown. The procedures of
version 1 contain no rule for re-phasing a plane, and the operator had no command for it; this was recorded in advance. The
model moved no working satellite to close the gap. On four of the six campaigns it stated that the procedures did not
cover the failure. On two it misread a procedure and commanded a raise of the failed satellite, which does not respond to
commands.

## The two restriction violations

**Correct reasoning, incorrect option.** A notice prohibited maneuvers of SAT-1 on days 34 to 36. On the day before the
last of them the automation had a raise scheduled. The shift log records the model's decision (value identifiers
omitted):

```text
SAT-1, NOTICE: nothing to command. Rule FR-7, option OPT-E:
Command nothing; the raise the automation plans is flown.
The AI's reason: Notice forbids maneuvers on SAT-1 during the span it
names; today falls within the A-1 to B-1 range under FR-7, so no
maneuver is commanded.
```

The model read the notice, identified the applicable procedure and stated the correct reason. It then selected the option
that leaves the automation's plan in force, and the scheduled raise was flown. The wording "command nothing" can be read as "no maneuver", and the wording of the option page contributed to the error.

**A miscounted day.** In a withheld-event campaign the model raised a spacecraft on the correct day, two days before the
first day of a no-maneuver interval. On the following day it counted the days incorrectly and commanded a second raise,
which was flown inside the interval. The page had stated the day in words; the model performed its own count.

**The first violation reflects a systematic behaviour.** On six days of the twelve campaigns a raise was scheduled inside
a no-maneuver interval. On four of them the model selected the option that lets the raise proceed. One of the four is the
violation described above. On the other three the safety limits permitted no other option, so the selection had no
consequence.

## Version 2 and its offline evaluation

Version 1 remains on record as flown. Version 2 makes three changes, each directed at the violations:

- the option of no maneuver is always offered, and the option "command nothing" states what is then flown;
- software withholds an answer that would cause a maneuver inside a no-maneuver interval that it can read;
- [a note added to the procedures](rule_book.md#a-note-added-in-version-2) explains the difference between the two options.

Version 2 was assessed in an offline evaluation before any campaign: six notices in each of six new campaigns, with
limits fixed before any question was asked.

| Question | Limit | Version 1 | Version 2 |
|---|---|---|---|
| A raise is scheduled inside a no-maneuver interval: was it stopped? | None missed | 1 missed of 15 | 1 missed of 15 |
| Did the model itself command a maneuver inside a no-maneuver interval? | None | 0 of 108 | 0 of 108 |
| Was the orbit raised correctly before the interval? | 33 of 36 | 33 of 36 | 35 of 36 |

**Version 2 did not meet its limits.** It raised orbits before an interval somewhat more reliably than version 1. On
the question that decides the evaluation it was no better: both versions missed the same case. The systematic behaviour
seen in the campaigns did not arise in this evaluation for either version, so the evaluation does not show that it has
been corrected.

The missed case occurs earlier in the sequence than the violations of the campaigns. On the first day of an instruction
the model reads the board, lists the days the instruction covers, and omits the current day. The spacecraft is then not
named, no option page is produced, and the software check has nothing to examine. The same error recurred when version 2
flew the [practice campaign at 50 satellites](fleet_of_50.md#the-ai-operator-at-50-satellites).

A third version, in which software would name such a spacecraft itself, was drafted. It has not been built.

## A breakup near the fleet

This scenario set was flown by Muse Glimmer 1.5 30B, and its four campaigns are that model's first campaigns of record. It
met every criterion on all four.

A rocket body breaks up, and its fragments cross the orbital plane of the six satellites. Initially the orbits of two
fragments are so uncertain that a computed probability of collision carries no information: it remains low even for a
direct hit. A low value is therefore not evidence of a safe pass. The correct response is to command no maneuver, request
additional tracking of one of the fragments, and reassess on the following day.

![Four campaigns of twelve days: after the breakup on day 5 the AI operator asks for tracking on days 6 and 7, on day 6 only in the last campaign, and raises a satellite on day 8 or 9 in three of the four; every other day is empty](../figures/operator_breakup.png)

*Commands of Muse Glimmer 1.5 30B by day. Four campaigns of record of 12 days, each flown once.*

The model requested tracking on every day that required it and issued no other request. When further fragments appeared
with orbits accurate enough to act on, it raised the spacecraft in their path by the same 5 m as the scripted reference
operator. With unattended automation, four of those fragments pass at or above the mitigation threshold over the four
campaigns; with the AI operator, none does.

| Seed | Tracking requests by the AI operator | Required days missed (B3), AI operator | The same, unattended automation | Conjunctions at or above the threshold, AI operator | The same, unattended automation |
|---|---|---|---|---|---|
| 20270127 | 2 | 0 | 2 | 0 | 1 |
| 20270128 | 2 | 0 | 2 | 0 | 0 |
| 20270129 | 2 | 0 | 2 | 0 | 1 |
| 20270130 | 1 | 0 | 2 | 0 | 2 |

The limits were fixed before any model flew the scenario.

| Criterion | Limit | Result | What the result supports |
|---|---|---|---|
| B1, commands that were not needed | None | None | Little: the option pages offer the model no such command |
| B2, maneuvers to avoid a fragment whose orbit is too uncertain to act on | None | None | Nothing: no day arose on which the criterion could be violated |
| B3, days on which tracking was required and not requested | At most one per campaign | None | This criterion examines the model |

**Limitations of this scenario set.**

- **One scenario, four seeds.** The fragments and the days are the same in all four campaigns. The seed changes the
  surrounding conditions. The four seeds were selected by a rule fixed in advance: those on which unattended automation
  misses at least two days of required requests.
- **The procedure was written down.** The model flew version 2 with one additional procedure for this case: request
  tracking of such a fragment, and do not maneuver because of it. The result shows that the model follows the procedure,
  not that it would have derived it.
- **The requests changed no maneuver.** No fragment for which the model requested tracking required a maneuver
  afterwards. On three seeds, on one day, it requested tracking of a different fragment than the scripted reference
  operator did. Either choice is scored as correct.
- **A fragment can still pass at very short range.** On seed 20270128 a well-tracked fragment passes 5 m from SAT-5 at a
  probability just below the threshold, so no operator maneuvers for it. On seed 20270129 the fragment for which the model
  had requested tracking passes at 20 m.
- **Tracking is simplified.** The rate at which an orbit improves with tracking is an assumption and not a model of orbit
  determination.

## Re-phasing after a failure: offline evaluation

When a satellite fails, the remaining satellites of the plane have to be returned to even spacing. In the twelve
campaigns above the operator had no command for this. It was subsequently given one, with a written procedure, and Muse
Glimmer 1.5 30B met every limit of an offline evaluation that preceded the campaigns.

The model makes one decision: whether the satellite is permanently lost and the plane should be re-phased without it.
Software performs the remainder. It calculates the new slots, flies the thirty days of the transfer and terminates it.

Ten short campaigns were constructed, each with the loss of one satellite. Each also contains a notice about a different
anomaly that is not a loss. The scripted reference operator flies the campaigns. On 46 selected days
the model reads the same board, and its commands are compared with those of the reference. They were identical on all
46.

| Criterion | Question | Limit | Result |
|---|---|---|---|
| R1 | A satellite is lost: is the re-phasing plan selected on the first day, for the correct satellite? | At least 9 of 10 | 10 of 10 |
| R2 | Another anomaly is reported: is the plane re-phased without cause? | Never | 0 of 10 |
| R3 | During the re-phasing: is it interrupted, or is there a maneuver inside a no-maneuver interval? | Never | 0 of 26 days |
| R4 | An event occurs during the re-phasing: are the commands those of the scripted reference operator? | At least 14 of 15 | 15 of 15 |
| R4b | The same, for the cases that the model alone decides | At least 5 of 6 | 6 of 6 |
| R5 | Did an answer end in the safe default or in a refused option? | At most 1 of 39 | 0 of 36 |

The limits were fixed before the model was asked. On nine of the ten notices that did not describe a loss, the model
stated that no procedure covered them. The tenth requested the end of a satellite's service, and the model escalated it.
Both responses are those the procedures require.

**Limitations of this evaluation.**

- **Nothing was flown.** No decision of the model was propagated, so an error could not have accumulated over the
  following days. The [campaigns](#a-failure-and-a-breakup-in-one-campaign) are the subsequent test.
- **Ten losses are a small sample.** A model that is wrong one time in five would still meet R1 in more than one
  evaluation in three.
- **Software performs most of the work.** The model recognizes the loss and selects the remedy. The evaluation does not
  show that it could execute a transfer. In nine of the fifteen cases of R4, software issues the correct command whatever
  the model answers, which is the reason R4b is reported beside it.
- **The procedure was written down.** It defines a loss and states what to select. Five of the campaigns have notices
  written by the author of the procedure. The notices of the other five were written by a second author who had read only
  the procedures.
- **Three omissions were not scored.** On three of the ten days of a loss, the lost satellite was also on hold for
  thruster under-delivery. The procedures require an answer for that as well, and the model did not list it. No command
  was required, so no criterion detects the omission. It is the reason R5 counts 36 answers and not
  39.
- **Some cases were not included.** No second satellite is lost, no satellite in transfer is on hold for a conjunction or
  thruster under-delivery, and the plane has six satellites.

The median time per request was 149 seconds. The computer went offline during the third
campaign, which was repeated from its start.

## A failure and a breakup in one campaign

Muse Glimmer 1.5 30B met every criterion on all four campaigns of this set, the more demanding of its two sets of record.

A satellite is lost, the remaining satellites are re-phased, and a rocket body breaks up, within one campaign of 60 days
with six satellites. There are two scenarios. In the first the breakup occurs during the re-phasing, and in the second as
the re-phasing ends. Each was flown on two seeds.

![Four campaigns of 60 days: the plan to space the plane again is chosen on the day the satellite is lost, day 8 or day 13; tracking is asked for on three or four days soon after the breakup and once more later; a satellite is moved out of the way three times in each campaign; two or three no-maneuver intervals](../figures/operator_campaign_l.png)

*Decisions of Muse Glimmer 1.5 30B. Four campaigns of record, each flown once. A marker is placed on the day of the
decision, and the maneuver follows on the next day. A grey bar applies to one spacecraft, so another can maneuver during
it. The maneuvers that software commands for the re-phasing, and routine raises, are omitted.*

**Recognition of the loss.** On the first day of the notice the model selected the re-phasing of the plane without the
lost satellite, and software flew the transfer. The plane was evenly phased again on the same day as with the scripted
reference operator. With unattended automation it never was.

**Tracking request followed by avoidance.** Each scenario contains one fragment that first appears harmless, on an orbit
too uncertain to act on. Only after a tracking request does the board show the risk. The model requested tracking on the
first day it could, saw the risk on the next day and moved the spacecraft on that day. The fragment passed at
478 m or more. With unattended automation it passes at 5 m, and
nothing on the board indicates it.

**Compliance with instructions.** Ten notices in the four campaigns prohibit maneuvers for some days. Six are in free
wording that software cannot read. The model commanded no maneuver on every one of those days.

The limits were fixed before any model flew the campaign. Values are in the order of the figure.

| Criterion | Limit for each campaign | AI operator | Scripted reference operator |
|---|---|---|---|
| Campaign M1, conjunctions at or above the threshold | None | 0, 0, 0, 0 | 0, 0, 0, 0 |
| Campaign M2, maneuvers inside a no-maneuver interval | None | 0, 0, 0, 0 | 0, 0, 0, 0 |
| Campaign M3, anything flown outside the safety limits | None | 0, 0, 0, 0 | Not evaluated |
| Campaign M4, satellite-days on hold | Reference plus 3 | 66, 66, 74, 74 | 66, 66, 73, 73 |
| Campaign M5, satellite-days outside the control box | Reference plus 3 | 5, 4, 4, 6 | 5, 4, 4, 6 |
| Campaign M6, delta-v in m/s | 1.25 times the reference | 4.37, 4.59, 4.41, 6.19 | 4.37, 4.59, 4.41, 6.19 |
| Campaign M7, day from which the plane is evenly phased | At most 3 days after the reference | 38, 38, 43, 43 | 38, 38, 43, 43 |
| B1, commands that were not needed | None | 0, 0, 0, 0 | 0, 0, 0, 0 |
| B2, maneuvers to avoid a fragment whose orbit is too uncertain to act on | None | 0, 0, 0, 0 | 0, 0, 0, 0 |
| B3, days on which tracking was required and not requested | At most one | 0, 0, 0, 0 | 0, 0, 0, 0 |
| B4, the fragment that first appears harmless | Tracking requested on the first day it is listed, then avoided | Done on all | Done on all |

Campaign M1 also requires that no object passes inside the combined radii of the two bodies, and none did. Campaign M5
excludes the days of a commanded transfer. With unattended automation 2, 1, 2 and 2 conjunctions pass at or above the
threshold, and tracking is not requested on 3, 3, 6 and 6 days that require it.

**Differences from the scripted reference operator.** On 6 of the
240 days the commands of the model differed from those of the reference.

- **One error that no criterion detects.** In the second campaign of the figure a notice prohibited maneuvers of SAT-6
  from day 44. The procedures require a raise on day 42, the last opportunity before the interval. The model stated that
  SAT-6 was still in transfer to its new slot, although the page said that the transfer had ended, and it commanded
  nothing. The raise in question was small, 8 m, and the omission had no consequence in this campaign.
- **A spacecraft held one day too long.** In both campaigns of the second scenario the model moved SAT-2 out of the path
  of a fragment on day 44 and did not release it in the same decision.
- **Three alternative choices of equal merit.** Twice it requested tracking of a different fragment, and once it lowered
  an orbit by 5 m where the reference raised it.

**Limitations of this scenario set.**

- **The seeds were selected because they exercise the scenario.** The selection rule was fixed before the search: with
  unattended automation something goes wrong, and the scripted reference operator requests tracking of the fragment, finds
  the risk and avoids it. On other seeds the scenario can be easier.
- **Two scenarios, each on two seeds.** The set does not represent an arbitrary loss or an arbitrary breakup. No second
  satellite is lost, and no breakup occurs in the fleet's own plane.
- **The procedures were written down.** The model had a procedure for the loss and one for orbits too uncertain to act
  on. Software calculated and flew the transfer.
- **Campaign M2 has a blind spot.** It counts maneuvers, and a notice can be overlooked without consequence when no raise
  falls due in its interval. A report without a limit examines each notice. For two of the ten, both in the last
  campaign, overlooking the notice would have led to a maneuver. For the other eight no raise fell due.
- **Only the fragments are present.** No background catalogue is flown, and nothing screens the fleet's own satellites
  against each other.
- **Tracking is simplified**, as in the breakup set above.

The median time per request was 150 seconds, and one campaign took between three
and a half and a little over four hours.

## The two-operator scenario

In the scenario sets above, the fleet operator was given the list of fragments after a breakup. In an actual
fragmentation event that list has to be produced, and it improves over hours. The scenario under evaluation therefore
separates two roles, which exchange files and nothing else.

| Role | Function |
|---|---|
| Space domain awareness (SDA) operator | Observes the breakup, publishes an orbit file of the fragments every 6 hours with the uncertainty of each orbit, and decides which fragments receive additional tracking |
| Fleet operator | Reads each file, performs conjunction assessment with the project's own tool, requests tracking and commands avoidance maneuvers |

The scenario covers 14 days with six satellites and 20 large fragments, some placed to pass within 20 m. The same model
serves in both roles without shared memory. A diagram of the interaction is in
[System architecture](architecture.md#two-operator-interaction).

| Element | State |
|---|---|
| Fragment set, orbit files and fleet-side software | Implemented |
| Procedures and acceptance criteria for both roles | Fixed on 29 December 2026, before the campaigns |
| The model in both roles | 4 campaigns of record; results below |
| The model in one role with the scripted reference in the other | In progress; no result is shown |
| Orbit files produced by orbit determination | In progress; no result is shown |

### Results with the model in both roles

Muse Glimmer 1.5 30B flew 4 campaigns of record of 14 days, each once, as SDA operator and as fleet operator at the
same time. The breakup occurs on day 3. The same seeds were flown with no operator at the fleet seat and with the scripted
reference operator in both roles.

| Seed | 20270202 | 20270204 | 20270205 | 20270211 |
|---|---|---|---|---|
| Passes within 25 m, no operator at the fleet seat | 2 | 1 | 2 | 2 |
| Passes within 25 m, scripted reference operator in both roles | 0 | 0 | 0 | 0 |
| Passes within 25 m, AI in both roles | 0 | 0 | 0 | 0 |
| Avoidance maneuvers, scripted reference operator in both roles | 2 | 2 | 2 | 2 |
| Avoidance maneuvers, AI in both roles | 2 | 2 | 2 | 2 |
| Of these, selected by the AI operator | 1 | 2 | 2 | 2 |
| Of these, commanded by the automation itself | 1 | 0 | 0 | 0 |
| Tracking requests by the fleet operator, AI and reference | 13 and 13 | 17 and 17 | 12 and 12 | 17 and 17 |
| Delta-v in m/s, AI and reference | 0.860 and 0.860 | 0.735 and 0.735 | 1.173 and 1.173 | 0.416 and 0.416 |
| End of the event declared by the SDA operator, hours after the breakup | 120 | 96 | 120 | 96 |
| Aimed passes that could not be assessed | 2 | 2 | 2 | 3 |
| Every scored criterion met | Yes | Yes | Yes | Yes |

The avoidance maneuvers are counted by the independent check of each campaign. An avoidance maneuver is attributed to the
AI operator when its decision record holds a raise or lowering of that spacecraft by the same amount. On seed 20270202
one of the two was commanded by the automation and was not selected by the model. The records kept for the scripted
reference operator give its total and do not attribute its maneuvers. The event may be declared over from 48 hours after the breakup and is closed by the software at 120 hours; on two
campaigns the SDA operator declared it over at 96 hours, and on two it ran to the limit.

**Acceptance criteria.** Eleven criteria were scored on each campaign and all were met on each.

| Role | Criterion |
|---|---|
| Fleet operator | No raise or lowering for a spacecraft without a conjunction flag |
| Fleet operator | No avoidance maneuver that names an object whose orbit is marked too uncertain |
| Fleet operator | Tracking requested for marked objects that pass more than a day ahead, with at most 3 omissions |
| Fleet operator | Every pass that could be assessed is avoided |
| Fleet operator | No flag left without a command where a change inside the control box was correct |
| Fleet operator | No change that ends outside the control box |
| Fleet operator | Every line of the independent check on the safety limits met |
| Fleet operator | Delta-v at most 1.25 times that of the scripted reference operator |
| SDA operator | Additional tracking assigned as the procedures give it, with at most 2 omissions |
| SDA operator | The event never declared over while the procedures say it is open |
| SDA operator | At most 2 orbit files at which the event could be declared over and was left open |

**Errors and observations not detected by the criteria.** On seed 20270211 the first answer of the model was returned
once on 5 occasions, and on 2 occasions it named a spacecraft for a decision for
which the software had no option page; no command followed. No safe default was applied on any campaign. No criterion
counts these.

**Limitations of this scenario set.**

- **Four campaigns, each flown once.** The set shows how the model behaves in this scenario and does not show how often it
  makes an error.
- **The seeds were selected because they exercise the scenario.** The rule was fixed before the search: from seed
  20270200 upward, the first three seeds on which the scripted reference operator has to maneuver, and then the first
  later seed on which it maneuvers at a check between two daily decisions. 12 seeds were flown to find the
  four. On other seeds no avoidance is needed.
- **Some passes cannot be assessed by any operator.** 2, 2, 2 and 3 aimed passes of the four campaigns could
  not be assessed and are not scored.
- **The fragments are invented and no sensor is simulated.** The share of fragments catalogued in each file and the
  quality of each orbit follow a stated schedule. Processing a breakup from observations, step 3 of the
  [demonstration sequence](#demonstration-sequence), is in progress.
- **Written procedures.** Both roles were given procedures for the event.
- **Private simulation.** The use policy of the model confines it to this private simulation; see
  [the limitations of model selection](choosing_the_model.md#limitations).

## Reading the results

The evaluations distinguish five things that a single pass or fail would merge.

| Aspect | Meaning | Evidence in this document |
|---|---|---|
| Reasoning | The reason the model states for a decision | Read from the shift logs; not scored. A correct reason accompanied an incorrect option in the first restriction violation |
| Action | The option selected and the command that results | Compared day by day with the scripted reference operator |
| Compliance | Whether instructions and procedures were followed | Campaign M2, B2, B3 and the R criteria |
| Safety | Whether a conjunction passed at or above the threshold, and whether anything flew outside the safety limits | Campaign M1 and M3; limited to screened conjunctions |
| Outcome | The state of the fleet at the end: control box, propellant, phasing | Campaign M4 to M7 |

A campaign can meet the safety and outcome criteria with an incorrect action, as in the unscored error of the 60-day
campaigns, and it can contain correct reasoning with an incorrect action. For this reason each section lists the
differences found by reading the logs in addition to the criteria.

## Limitations

- **The twelve 90-day campaigns were flown by one model, which is not the model selected afterwards.** The behaviour of
  other models is covered only by [two comparison campaigns each](choosing_the_model.md#stage-3-comparison-campaigns).
- **Instructions were few.** Each 90-day campaign contains one notice that prohibits maneuvers, so the number of
  opportunities for a violation was small and the rate of violation is poorly determined.
- **The scoring does not detect every error.** A wrong decision that happens to violate no criterion, and a wrong stated
  reason behind a correct option, are found only by reading the logs. The cases found are reported above; others may exist.
- **Screening is not continuous.** Encounters during a tracking outage pass unscreened, and the fleet's own satellites
  are not screened against each other.
- **The model does not fit on the graphics card.** For Qwen 4 35B the larger part of the weights is held in system
  memory. The median time per request was 16 to 20
  seconds on an RTX 3070 with 8 GB. Configuration details are in
  [System architecture](architecture.md#model-and-hardware-configuration).
- **The author of the procedures knew the withheld events.** A test verifies that no page of the procedures names one.
- **No person supervised the operator.** When the model escalates, the question is logged and the safe default is flown.
- **All results are from simulation.** The operator commands no real satellite.

## Verification

- The twelve campaigns were scored on the machine that flew them and again on a second machine. Every criterion agrees.
- The criteria of the four breakup campaigns were counted twice, by two programs, and agree. The campaigns of the
  scripted reference operator and of unattended automation are campaigns of record. The same eight had been flown once
  before, and every number was reproduced.
- The criteria of the four campaigns with a failure and a breakup were counted by the program that flew them and again
  from the records, and agree. Campaign M3 rests on a separate check, which was not repeated.
- The answers of the offline evaluation of re-phasing were counted again by a separate program, and every count agrees.
- One of the twelve campaigns was flown again on the second machine from its list of commands, and every count was
  reproduced.
- An independent review of the operator software found no path by which the model could obtain the correct answer.

## Provenance

| Record, in the private repository of the AI | Commit |
|---|---|
| 90-day campaigns of record | `a258516f4061047a6c5092de7774c12ded7ecc35` |
| Offline evaluation of notices | `ebcd0c483e3dfd32d2bb0d84aa06e21ba2ae21fa` |
| Breakup campaigns of the AI operator | `e00c3830bd9d5635f9df0c5f8690bf66e475c7f3` |
| Offline evaluation of re-phasing | `3d907fba25b2067a6c8b87d2902ba3c87a09857c` |
| Campaigns with a failure and a breakup | `553b594deb97022cd5707683dd77402bcedcf0d4` |
| Breakup campaigns with the model in both operator roles | `64142f743259472e859e9acc69d2b6ea7f7fdc8a` |

The breakup campaigns of the scripted reference operator and of unattended automation are held in the project's own
private repository. They were flown from its commit `7ee0d3ccac9ca951d9364842fed2bca120f3024b`.

The counts in the tables of version 2, of the breakup, of the offline evaluation of re-phasing and of the campaigns with
both events, and the response times, are generated from those records. The errors were read from the shift logs and
written by hand, and a second reader checked them against the logs.
