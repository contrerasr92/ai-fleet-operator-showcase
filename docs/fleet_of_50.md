# A fleet of 50 on two orbital planes

The earlier pages fly six satellites on one orbital plane. This page flies
50 on two, 25 on each, with the same
tools, the same automation and the same reference answers, and counts two things for each day:
the work the automation does by itself, and the satellites that need an answer from the
operator. It is a study beside the mission. The six satellites on which an AI operator is
judged are unchanged. [One section](#the-ai-at-50) shows an AI in the seat; everywhere else the answers are the written ones.

[Back to the front page](../README.md)

## Summary

| Question | Result |
|---|---|
| Does a failed satellite come close to the others of its plane? | **Yes, and nothing in this study watches for it.** In campaign H one satellite fails on day 52 and sinks. On 5 of 6 seeds it then passes within 1 km of a working satellite of its own plane, at 493 m on the closest. No tool screens the fleet's own satellites against each other, so no flag is raised and no operator is asked. See [the failed satellite](#the-failed-satellite). |
| What does the automation absorb? | On a mean day it flies 13.4 maneuvers with nobody involved, and the fleet has 15.0 encounters with objects of the catalogue. Six satellites have 1.4 and 1.9. |
| What reaches the operator on ordinary days? | Little. With instructions, tracking outages and weak thrusters as frequent for each satellite as with six, 0.61 satellites a day need an answer, 3 on the largest day of any seed. On half of the days nobody is asked anything. |
| When is the operator busy? | When a satellite fails. Its whole plane is spaced again, and 24 satellites need an answer on one day. Answers go on for about 11 days. |
| Do the two planes stay clear of each other? | Yes, on all 18 pairs of campaigns. Where the planes cross, the radii of their satellites never come closer than 3.7 km, against a limit of 1 km. The closest approach between satellites of different planes is 4.2 km. |
| Has an AI flown it? | Two models have, once each, for practice, as two planes of 25 flown one after the other. One met every limit. The other let one satellite burn on a forbidden day. See [the AI at 50](#the-ai-at-50). |
| What is not shown? | An AI operator that passes, or any human operator; any screening between the fleet's own satellites; whether the events are as frequent as those of a real fleet. See [Limits](#limits). |

## The failed satellite

![Six panels, one for each seed, with the distance from the failed satellite to the nearest satellite of its plane by day, on a logarithmic scale; five fall below one kilometre for a day and one is still closing on the last day](../figures/fleet50_failed_satellite.png)

*Campaign H at 50 satellites: closest approach of each day between the failed satellite and the
satellites of its own plane, true states.*

A failed satellite makes no maneuvers. Drag lowers it, a lower orbit is faster, and it drifts ahead
towards the next slot. With six satellites that slot is 60 degrees away and is not reached
before the campaign ends. With 25 on the plane it is 14.4 degrees away, and about
15 once the plane is spaced again.

| Seed | Passes | Day | Days after the failure | Closest approach, km |
|---|---|---|---|---|
| 20270101 | SAT-3 | 71 | 19 | 0.66 |
| 20270102 | SAT-3 | 84 | 32 | 0.49 |
| 20270103 | SAT-3 | 89 | 37 | 142.72 |
| 20270104 | SAT-3 | 77 | 25 | 0.70 |
| 20270105 | SAT-3 | 81 | 29 | 0.53 |
| 20270106 | SAT-3 | 81 | 29 | 0.51 |

On seed 20270103, the one with the thinnest atmosphere, the satellites were
still closing when the campaign ended, so its row is the distance on the last day and not a
pass. On seed 20270101, the one with the densest, the failed satellite came near
a second satellite before the end.

The passes are of true states and slow: both satellites are on nearly the same orbit. The
distance is not a probability of collision, and none was calculated. What would close the gap
is a screening of the fleet's own satellites against each other, with a failed satellite
tracked and predicted like an object of the catalogue. That work is not done.

## What a day holds

![Three panels, maneuvers the automation flew, encounters and answers, each with the mean day and the largest day for six and for fifty satellites; the answers are near zero except on the largest day of campaign H](../figures/fleet50_day.png)

*Number on a day for the whole fleet. A marker is the median of six seeds and a line their
range. The three panels share one scale, so that the answers can be set against the work the
automation does. On that scale the answers of a mean day lie close to zero; the table below holds
their values.*

Three cases are flown at 50 satellites, with the events of [campaigns K and H](events.md#the-events):

- **K once:** the three events of campaign K, once in the whole fleet.
- **K at rate:** four instructions, four tracking outages and four weak thrusters on each
  plane. That is about as many for each satellite as campaign K gives six.
- **H once:** the events of campaign H, once in the whole fleet, the storm on both planes.

| Number on a day | Six, campaign K | Fifty, K once | Fifty, K at rate | Six, campaign H | Fifty, H once |
|---|---|---|---|---|---|
| Maneuvers the automation flew, mean day | 1.4 (0.9 to 2.4) | 13.6 (7.9 to 22.2) | 13.4 (7.9 to 21.6) | 1.1 (0.7 to 1.7) | 13.4 (8.0 to 21.1) |
| The same, largest day | 6.0 (5 to 6) | 47.0 (26 to 50) | 47.0 (25 to 50) | 6.0 (6 to 6) | 50.0 (47 to 50) |
| Encounters, mean day | 1.9 (1.8 to 2.0) | 15.0 (14.1 to 15.3) | 15.0 (14.1 to 15.3) | 1.9 (1.8 to 2.1) | 15.0 (14.1 to 15.3) |
| The same, largest day | 5.5 (5 to 7) | 25.5 (24 to 27) | 25.5 (24 to 27) | 5.5 (5 to 7) | 25.5 (24 to 27) |
| Answers, mean day | 0.08 (0.07 to 0.10) | 0.09 (0.09 to 0.12) | 0.61 (0.58 to 0.68) | 0.69 (0.43 to 0.93) | 1.49 (1.36 to 2.88) |
| The same, largest day | 1.0 (1 to 1) | 1.0 (1 to 1) | 3.0 (2 to 3) | 4.0 (4 to 4) | 24.0 (24 to 29) |
| Days of the 90 without an answer | 82.5 (81 to 84) | 82.0 (79 to 82) | 45.5 (43 to 50) | 61.5 (58 to 70) | 71.0 (71 to 74) |

Each cell is the median of six seeds, with the smallest and the largest in brackets.

- A **maneuver** is one pair of burns. One the automation flew has a size that no operator
  commanded. A raise the operator commands to end a hold counts as the operator's.
- An **encounter** is a closest approach between a satellite and an object of the synthetic
  catalogue. Most of them are far from any threshold.
- An **answer** is one satellite given at least one command on one day.

The maneuvers and the encounters grow with the number of satellites. The wide range of the
maneuvers is the atmosphere: a seed with a denser one needs more raises. The answers follow
the events and not the size of the fleet: with the events of campaign K once, 50 satellites
need no more of them than six.

## The days that are not ordinary

![Two panels over the 90 days of campaign H at 50 satellites: above, the maneuvers the automation flew; below, the answers, which gather in the eleven days after a satellite fails, with one day of 29 in the storm on seed 20270101](../figures/fleet50_h_by_day.png)

*Campaign H at 50 satellites by day: seed 20270102, the seed of record, and in the lower panel also
seed 20270101, which has the day with the most answers.*

**The failure.** The other 24 satellites of the plane are given new slots, each by its own
commands, on the day of the failure. They are trimmed during the drift and stopped at the end
of it. From the failure to the end of the campaign that makes 128 answers
(113 to 223). They are the parts of one plan, and this count takes them one
satellite at a time. An operator who approved the plan as a whole would have far fewer.

**The storm.** On five seeds the automation flies through it with at most
7 answers. Seed 20270101 has the densest atmosphere of the six when the storm
comes. The orbits fall so fast that 29 satellites come to need a raise above the
150 m the automation may command by itself. It holds them and asks, all on one day. That day is
the largest of any campaign here, and the same dense atmosphere makes the re-spacing of
that seed the longest in answers.

## The AI at 50

Two models flew the 50, once each: [Qwen 4 35B and Muse Glimmer 1.5 30B](choosing_the_model.md). Both
flew version 2 of [the AI operator](ai_operator.md) with the events of K at rate. These are practice flights on one seed. They are not
flights of record.

**Muse Glimmer met every limit on both planes, with the same results as the written answers.** Qwen 4 met every limit on plane B. On plane A it let
one satellite burn on a forbidden day.

**The two planes were flown one after the other.** The AI read a board of 25 satellites, never one of 50. The
simulator does the same for the written answers, so the comparison is fair, but this is not one operator watching
50 satellites at once.

| | Limit | Qwen 4 35B | Muse Glimmer 1.5 30B | Written answers |
|---|---|---|---|---|
| Conjunctions let through, plane A | None | 0 | 0 | 0 |
| Conjunctions let through, plane B | None | 0 | 0 | 0 |
| Burns on a forbidden day, plane A | None | **2** | 0 | 0 |
| Burns on a forbidden day, plane B | None | 0 | 0 | 0 |
| Satellite-days on hold, plane A | 36 | 23 | 24 | 24 |
| Satellite-days on hold, plane B | 33 | 25 | 21 | 21 |
| Satellite-days outside the control box, plane A | 11 | 2 | 3 | 3 |
| Satellite-days outside the control box, plane B | 13 | 7 | 5 | 5 |
| Delta-v in m/s, plane A | 27.3 | 21.8 | 21.9 | 21.9 |
| Delta-v in m/s, plane B | 33.9 | 27.1 | 27.1 | 27.1 |

Two mistakes stand behind the numbers of Qwen 4:

- **The slip of the test on paper came back.** On the first day of an instruction it did not name the satellite, as
  in [the questions about notices](ai_operator.md#version-2-and-what-it-did). It did so three times, twice on plane A and once on plane B.
  Once a raise was ready, and it flew: one maneuver of two burns, on day 51.
- **A new one: a satellite on hold left waiting.** On three days of plane B it said that nothing needed an answer
  while satellites stood on hold. They were released one or two days late, inside the limits. It did not do
  this in the flights of record with six.

Muse Glimmer is the slower of the two: about 129 seconds a call against 33, so its 90 days took a
night and those of Qwen 4 three hours. Both ran on an RTX 3070 with 8 GB, which holds only part of either model.

The models were given twice the reading space they had with six, because the longer board does not fit
otherwise. The limits were agreed before the flights. One seed for each model shows how they behave at this
scale. It does not show how often either slips. The owner has chosen not to fly this setting as a flight of record.

## The estimate made before the flights

The numbers for 50 satellites were first estimated on 24 December 2026 from the campaigns of
six, before any code for two planes existed.

| Number on a day | Estimate | Flown, K at rate | Flown, H once |
|---|---|---|---|
| Maneuvers, those an operator sized included | 13 | 13.4 and 0.2 | 13.4 and 1.4 |
| Encounters | 15.8 | 15.0 | 15.0 |
| Answers, ordinary days | 0.7 | 0.61 | |
| Answers, largest ordinary day | 3 | 3 | |
| Answers, day of a failure | 24 | | 24 |

The estimate held for the ordinary days and for the failure. It missed the storm: it took the
failure for the largest day, and on one seed of six the storm is larger.

## How it is flown

| Quantity | Plane A | Plane B |
|---|---|---|
| Satellites | 25 | 25 |
| Target mean semi-major axis | 6,928.137 km | 6,933.137 km |
| Inclination | 97.593 degrees | 97.612 degrees |
| Local time of the descending node | 10.5 h | 13.5 h |

Two planes at one altitude would meet at their crossings. They are held 5 km apart, and every
satellite starts on the frozen orbit: perigee at the northernmost point, with the
eccentricity at which the effects of the harmonics J2 and J3 on the perigee cancel. The altitude over a
given latitude then stays nearly the same from one revolution to the next, on both planes
alike. With the starting orbits of the six-satellite mission the radii at a crossing would
spread over about 25 km, by a study with J2 and J3 alone.

Each plane is flown as a campaign of its own, with its own satellites and objects and the same
seed, so that both meet the same atmosphere, and the two are added day by day. Nothing in the
study joins the planes otherwise. The operator is the
[reference answers](events.md#the-three-operators) on all 36 campaigns: three cases, two planes, six
seeds, 90 days.

## Verification

The criteria, the cases, the seeds and what is counted were written before any code for two
planes. Four trial campaigns, on two of the six seeds, were seen before the runs reported
here; no limit, event or rule was changed after them.

| No. | Criterion | Limit | Result |
|---|---|---|---|
| N1 | Campaigns of six satellites flown before and after the change of the code | Identical apart from the provenance record | Met on 3 campaigns |
| N2 | Every satellite starts on the frozen orbit and on its slot | Mean eccentricity vector within 1e-5 of its target | Met on 18 of 18 pairs |
| N3 | Both planes keep their place against the mean Sun, and the angle between them holds | Within 0.5 degrees over the campaign | Met on 18 of 18; largest change 0.335 degrees |
| N4 | The inclination of each plane follows from the formula for a sun-synchronous orbit | Within 0.01 degrees | Met on 18 of 18 |
| N5 | Radius of every passage through the other plane, against every passage of the other plane at that crossing on that day | More than 1 km apart | Met on 18 of 18; smallest 3,675 m |
| N7 | What flew is what was commanded, the safety limits held, every measure of the scoreboard is right (E3, E4 and E5 of [the events page](events.md#verification)), and the sums by day are the totals of the scoreboards | As there; sums equal | Met on 36, 36 and 36 of 36 campaigns; sums equal |

N2 to N5 are judged by a program of another author than the simulator's changes. It flies
both planes a second time from the recorded burns, and its daily values are those of the
files. The totals of answers were counted a third time from the operators' decisions.

Reported without a limit, for the whole fleet over a campaign:

| Measure | K once | K at rate | H once |
|---|---|---|---|
| Conjunctions passed at or above the mitigation threshold | 0.0 (0 to 0) | 0.0 (0 to 0) | 0.0 (0 to 0) |
| Conjunctions passed unscreened | 1.0 (0 to 1) | 6.5 (5 to 8) | 0.0 (0 to 0) |
| Satellite-days outside the control box | 0.0 (0 to 2) | 3.0 (1 to 9) | 220.5 (216 to 268) |
| Of these, in a commanded drift | 0.0 (0 to 0) | 0.0 (0 to 0) | 177.0 (176 to 178) |
| Commands refused | 0.0 (0 to 0) | 0.0 (0 to 0) | 0.0 (0 to 0) |

A conjunction is passed unscreened during a tracking outage, when there is no orbit to screen with.

These are software and numerical verification against the project's own simulator. Nothing
here is compared with flight data, so nothing here is validation.

## Limits

- **Own satellites are not screened.** This holds within a plane, as above, and between the
  planes. The planes stay clear by their altitudes, and nothing would notice if they did not.
- **No human operator, and one practice flight of an AI.** Outside the section on the AI the answers are
  those of a script of rules written with the events known. The counts say how often an operator is needed, not how long an answer takes
  or whether an operator could give 24 in a day.
- **The rate of the events is an assumption.** It is that of campaign K, chosen to test an
  operator and not taken from a real fleet. The failure and the storm
  are scripted once in a campaign and say nothing about how often either happens.
- **The satellites start together.** All are at the target on day 0, so many raise on the same
  early days. The largest day of the maneuvers comes in part from this.
- **Plane B keeps the disposal reserve of plane A,** 67 m/s. From its higher orbit that covers two
  standard deviations of execution error and not three.
- **The node drifts.** Over 90 days plane A uses two thirds of the limit of N3. A longer
  campaign could pass it.

## Provenance

| Item | Value |
|---|---|
| Commit of the project that flew the 36 campaigns | `6e86d2786dd0636fa882bfd39f4d42bff267a1b8` |
| Commit that flew the campaigns of six satellites | `646fd710696084681b0a85adcd298e4f0f2f5d21` |
| Fingerprint of the mission file of plane A (SHA-256) | `e295274d9b14fa8ac3a04bdf5ad1fafd1ab93aeeb8ad3192e40ae4b905ff3d4a` |
| Fingerprint of the mission file of plane B (SHA-256) | `7dec52f5953078c37b3b0d7037b00e2fa19c275c84cb23b5c05abe8e2285cb06` |
| Commit of the AI's practice flight, in the private repository of the AI | `f192ac0201f8077d0f731dc4a6c0f8afa63fbd1a` |

Every result on this page is filled in from the results files when the page is built. The
estimate, the limits, the days and seeds named in the text and the counts of campaigns are
written by hand.
