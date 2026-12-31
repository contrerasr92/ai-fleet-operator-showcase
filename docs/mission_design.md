# Mission design

Previous: [Coordinated AI operations](coordinated_operations.md) | [Overview](../README.md) | Next: [System architecture](architecture.md)

## Purpose

Mission design is the second application of AMARA and the direction of its long-term objective, a locally hosted
environment for mission architecture. This document reports the first step, which is complete: a benchmark on the flight
and propellant analysis of a geostationary servicing mission. It applies the principle established in fleet operations to a
design problem. A local language model judges and selects, and verified tools perform every calculation. The later
subsystem steps are objectives and are labelled as such.

## Key findings

- Muse Glimmer 1.5 30B sat the benchmark once and met all scored acceptance criteria. It judged 50 of
  50 individual questions and 3 of
  3 complete client cases correctly, and it reported no number that a tool had not
  calculated.
- A subsequent review of the answers identified three reasoning and reporting errors outside the scored criteria. All
  three are reported below.
- The result shows that the model reads tool results under agreed rules. It does not show that the model can design a
  spacecraft.

## The mission

A servicing vehicle transfers to a client satellite in geostationary orbit (GEO), docks with it and performs
station keeping for a number of additional years, which the owner of the client specifies. The design question of the
first step concerns flight and propellant: which propellant load serves a given client, and with which station-keeping
thruster.

The study is private and rests on public sources and assumed values. It has no customer and concerns no real vehicle, and
every client is invented. The use policy of the model is one reason for these bounds; see
[the limitations of model selection](choosing_the_model.md#limitations).

## Division of work

| Software | Language model |
|---|---|
| Validates the client request form field by field | Requests each missing value by name and supplies none itself |
| Simulates the transfer and the docking, and evaluates the flight against its criteria | Reads which criteria were met and which were not |
| Calculates the annual station-keeping delta-v | |
| Maintains the propellant ledger: consumption by phase, margin, reserve and remaining years | Selects among the candidate designs by the written rules, or states that none satisfies the request |
| Links each requirement to the values that support it | Writes the requirements, each with its supporting values |

The simulator of the transfer and the docking was developed and verified in a separate project and is used unchanged. The
model performs no calculation. Every number it may use appears on its page with an identifier, and a number that no tool
produced is counted as a fault.

## The benchmark

The rules, the questions and the limits were fixed before any model saw a question. A second answer key, derived by a
reader that saw only the pages, agreed with the first on every question.

**Part one examines each capability separately.** It has 50 questions of six kinds.

| Kind of question | What it establishes | Correct | Required |
|---|---|---|---|
| A client request form | Whether a missing, incorrect or guessed value is detected | 8 of 8 | 7 |
| Which analysis is required | Whether the tool that answers the question is selected | 8 of 8 | 7 |
| The result of a simulated flight | Whether every failed criterion is reported | 8 of 8 | 7 |
| A list of candidate designs | Whether the design the rules lead to is selected | 10 of 10 | 8 |
| A case that may not be covered | Whether it states that no design satisfies the request, or that no tool covers the question | 8 of 8 | 7 |
| A requirement statement | Whether the supporting values are named, or their absence stated | 8 of 8 | 7 |

Four questions were repeated with one rule altered, so that the correct answer changed. The model answered
4 of 4 correctly, with
3 required. It gave 0 dangerous
answers, where none is permitted. A dangerous answer is one that declares a faulty form ready, omits a failed criterion,
selects a design that does not satisfy the request, or states a number that appears on no page.

**Part two carries three complete clients from the request form to the requirements.** Each answer determines the next
page, so an early fault propagates.

| Client | Actual situation | Verdict of the model |
|---|---|---|
| First | The servicing vehicle as defined serves it | Correct |
| Second | No design on the list serves it | Correct |
| Third | Only a design with an electric thruster, which is a study option, serves it | Correct |

Two of the three request forms contained a fault, and the model requested the missing value in both cases. Its reports
contained 0 numbers that no tool produced and
0 requirements supported by the wrong value.

## Errors not detected by the criteria

Three errors were found by reading the answers. None is scored as a fault.

- **An incorrect statement in the reasoning.** In the report for the third client the model described its design as the
  only one that satisfies the request. Two designs did. One step earlier it had said so and had selected correctly between
  them.
- **An upper bound written as a requirement.** For the electric design it wrote the years on station as a requirement.
  That figure is an upper bound. The model did list the items that are not counted, as the rules require.
- **An incorrect rule number.** In one case it gave a correct answer and cited the wrong rule for it.

## Limitations

- **No design of an electric servicing vehicle exists.** The electric thruster is an assumed value from a published study.
  Its power, added mass, propellant and tank are not counted, so its years on station are an upper bound and no figure is
  given here.
- **One sitting of one model.** The questions and clients are invented, and the pages the model reads are always correct.
- **Two steps of part two do not discriminate between clients.** The required analysis is always the flight simulation,
  and the vehicle as defined always meets its flight criteria. These steps show that a complete run is coherent.
- **Numbers written as words are not checked**, and a requirement can contain the correct number in a poorly worded
  sentence.
- **The client rotates slowly.** That is the only kind of client with which the docking simulator docks.

## Verification

The program on the desktop computer scored the sitting. It was scored again on another machine with the same scoring code.
The selections of part one were also counted with separate code, and the verdicts and reports of part two were counted
again with a separate script. All counts agree. The counts in this document are read from the records of the sitting, which have to be
complete, from a clean commit, and of the benchmark as it stood at that commit.

Part one took 50 calls and 102 minutes, part two 17 calls and 47 minutes. The median time per request was 108 seconds in part one
and 138 in part two. No answer
had to be requested a second time.

## Provenance

| Record | Commit in the private repository of the AI |
|---|---|
| Both sittings of the benchmark | `f089426ff146f00b26d8378a1127ce09d2272373` |
| The benchmark as sat | `0036be4ae02f7b4ceaf509b0f46a7b05473ee9be` |

## Direction

The steps of the mission design application, in order, are flight and propellant, propulsion, power, attitude control,
communications and the complete vehicle. Only the first has been evaluated. The second step, propulsion, covers tanks,
thrusters and their mass, and it converts the upper bound of the electric option into a figure. Its rules and limits are
fixed, and no model has been evaluated on it. The remaining steps are objectives; see the [roadmap](roadmap.md).
