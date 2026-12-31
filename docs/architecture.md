# System architecture

[Overview](../README.md) | Next: [Roadmap](roadmap.md)

## Contents

- [Purpose](#purpose)
- [Components](#components)
- [Division of authority](#division-of-authority)
- [Operational decision sequence](#operational-decision-sequence)
- [Two-operator interaction](#two-operator-interaction)
- [Long-term mission architecture](#long-term-mission-architecture)
- [The operations animation](#the-operations-animation)
- [The coordination animation](#the-coordination-animation)
- [Model and hardware configuration](#model-and-hardware-configuration)
- [Limitations](#limitations)

## Purpose

This document describes how the parts of AMARA (Autonomous Mission Architecture and Reasoning Agents) are connected, which
part holds authority over each kind of decision, and how the language models were configured in the recorded evaluations.
It separates three states of maturity. The fleet operations system and the first mission design benchmark are implemented.
The coordinated two-operator breakup scenario is implemented and has four formal evaluation campaigns with a language model in both roles.
The mission architecture environment is an objective. Each diagram is labelled with the state it shows. All autonomous
activity takes place in simulation only.

## Components

![Diagram of the AMARA system, read from top to bottom. Scripted mission objectives and events enter the simulation environment, which holds the true orbits propagated with MOSAIC 1.0.0. Numerical engineering tools receive tracking data only and produce a status board and calculated options. The AMARA operator roles, a locally hosted language model applying written procedures, select one listed option. Command validation enforces seven safety limits in software. Accepted commands are applied as the simulation executes and the cycle repeats. Independent scoring evaluates acceptance criteria from the true states and the decision records](../figures/diagram_system_overview.svg)

*The implemented system at the highest level. The components behind each block are listed below.*

| Component | Function | State |
|---|---|---|
| [Fleet simulator](simulator.md) | Holds the true state of each satellite and propagates it one day at a time | Implemented and verified |
| [Flight dynamics tools](automation.md#the-tools) | Orbit estimation from tracking, forecast, maneuver sizing, propellant budget | Implemented and verified |
| [Conjunction assessment](conjunctions.md) | Screening of a synthetic catalogue, probability of collision, avoidance | Implemented and verified |
| [Automation](automation.md#the-daily-procedure) | A fixed daily procedure that maintains altitude and phasing | Implemented and verified |
| [Safety limits](events.md#the-safety-limits) | Seven limits enforced in code on every command, for every operator | Implemented and verified |
| [Operator decision interface](events.md#the-operator-in-the-loop) | The daily board, the commands and the decision record shared by all operators | Implemented |
| [Operational procedures](rule_book.md) | The written rules the language model applies | Implemented, two versions |
| Model interface | A local server that loads one language model and returns one answer per request | Implemented |
| [Scoreboard](events.md#the-scoreboard) | Measures of each campaign from the true states and the decision record | Implemented and verified |
| Mission design tools | Flight and propellant analysis for a geostationary servicing mission | First step implemented |

The source code of these components is held in private repositories. This repository publishes results, methods and
limitations.

## Division of authority

The language model reasons and selects. It is not the authority on any number.

| Decision or quantity | Authority |
|---|---|
| Orbit estimates, forecasts, maneuver sizes, probability of collision, propellant | Flight dynamics tools |
| Routine orbit-maintenance maneuvers and automated avoidance | Automation |
| Which spacecraft need a decision on a given day | Language model, from the daily board |
| Which of the calculated options is taken for a spacecraft | Language model, under the operational procedures |
| Whether a selected option may be flown | Safety limits in code |
| Whether an answer is well formed and cites only the page it was given | Validation software |
| Situations outside the procedures | Escalated to a person; in the recorded campaigns the escalation is logged and a safe default is applied |
| Scoring | Scoreboard software, from the simulator's true states and the decision record |

## Operational decision sequence

```mermaid
sequenceDiagram
    participant S as Fleet simulator
    participant A as Tools and automation
    participant M as Language model
    participant L as Validation and safety limits
    S->>A: Tracking of each satellite
    A->>A: Orbit fit, forecast, plan for the day
    A->>M: Daily board
    M->>A: Spacecraft that need a decision
    A->>M: Option page for each spacecraft, with calculated effects
    M->>L: Selected option and cited procedure
    alt Answer malformed twice, or option refused by a limit
        L->>S: Safe default (counted)
    else Answer valid and option allowed
        L->>S: Accepted command
    end
    S->>S: Propagate one day
    L->>A: Shift log entry with the model's stated reason
```

*Implemented. One simulated day of AI-assisted fleet operations. A malformed answer is returned to the model once before the
safe default is applied.*

![One day in seven steps, in two columns: code plans the routine and writes the board, the operator reads it, code calculates what a command would do, the operator chooses, code checks the safety limits and flies the next day; a person is asked when the rules do not cover the case](../figures/front_who_does_what.png)

*The same sequence as a division of work between software and the operator. In the recorded campaigns a question to a
person is logged and a safe default is applied; no person answered.*

## Two-operator interaction

![Diagram of the implemented two-operator investigation, read from top to bottom. The simulated fragmentation environment supplies true states to the catalogue generation software, which issues an orbit file every six hours. Conjunction assessment software turns the orbit file into a status board and option pages for the fleet operator and passes collision probabilities to conventional automation. The fleet operator sends tracking requests as a file to the SDA operator, which returns tracking assignments as a file to catalogue generation. A frame around the two roles states that they are one language model, invoked separately, with no shared memory. Selected options and automated avoidance maneuvers pass through command validation before they are applied, and an independent evaluation scores the true states and decision records](../figures/diagram_coordinated_operations.svg)


*Implemented, with four formal evaluation campaigns. The two operators exchange a tracking request and a tracking
assignment as structured files and nothing else, and the same model serves in each role without shared memory.*

The scenario covers 14 days with six satellites and a synthetic debris population of 20 large fragments, some
constructed to pass within 20 m of a satellite. No sensor is simulated: the orbit files are generated by software, and
the share of fragments catalogued in each file and the quality of each orbit follow a stated schedule that the tracking
assignments of the SDA operator improve. The model is invoked for one role at a time. The investigation, its results and
its limitations are documented in [Coordinated AI operations during an orbital breakup](coordinated_operations.md). How
that synthetic catalogue relates to orbit determination from observations, which MOSAIC investigates separately, is set
out in [orbit determination and the SDA operational environment](orbit_determination.md).

## Long-term mission architecture

![Diagram of the envisioned mission architecture, read from top to bottom. Mission objectives, for example a servicing vehicle for a geostationary satellite, lead to requirements interpretation, marked as an objective. A group of specialized engineering disciplines follows: flight dynamics and propellant is implemented with its first benchmark met; propulsion has rules and criteria fixed with evaluation pending; power, attitude control, communications and the complete vehicle are objectives. Integrated mission analysis, architecture trade studies, requirements verification and engineering recommendations follow, all marked as objectives and drawn with dashed outlines](../figures/diagram_mission_architecture.svg)


*Envisioned. Only the flight and propellant step has an implemented tool set and a completed benchmark. For propulsion
the rules and acceptance criteria are fixed and no model has been evaluated. The other blocks are objectives and imply
no implemented function.*

## The operations animation

The animation in the scaling section of the [overview](../README.md) shows two recorded simulation campaigns one after the other.
They are separate simulations and are divided by a title card.

| Scene | Campaign | Operator | Length |
|---|---|---|---|
| First | The [scaling study](fleet_of_50.md): 50 satellites on two orbital planes, procedure-covered events at the rate of the six-satellite campaigns | Scripted reference operator | 90 days, every second day shown |
| Second | One of the [60-day campaigns](ai_operator.md#a-failure-and-a-breakup-in-one-campaign) with a satellite failure and a breakup, six satellites | AI operator, Muse Glimmer 1.5 30B | 60 days |

Both are formal evaluation campaigns; the labels drawn in the animation use the earlier term "of record". The campaigns were fixed before the animation was drawn and were not selected for their
appearance. Every element drawn is read from the record of its campaign, and a test compares each frame with that record.

- **Orbital planes.** Each plane is drawn from the recorded inclination and right ascension of the ascending node of its
  reference orbit, in one fixed orthographic view.
- **Spacecraft status.** Marker shape and colour give the recorded status of each spacecraft on that day: nominal, maneuver
  flown, inside a no-maneuver interval, tracking outage or failed.
- **Counters of the first scene.** Maneuvers flown on that day and spacecraft given a command on that day.
- **Panel of the second scene.** The commands the model selected on that day and the verdict of the software. Every
  selected command in this campaign passed validation and the safety limits, so the animation shows no refusal. A
  maneuver selected on one day is flown on the next.
- **Timeline of the second scene.** The events of the campaign by kind: the satellite failure, the breakup, the no-maneuver
  intervals, a tracking outage, a weak thruster and the close approaches of objects catalogued late.

The animation is schematic. A spacecraft is drawn at its recorded initial position along the orbit plus its recorded
phasing error, with a common rotation added at a rate chosen for viewing; the true rate is about 15 revolutions per day.
The orbits are drawn at about twice the radius of the Earth, against a true ratio of about 1.09, and time is compressed.

## The coordination animation

The animation in the featured demonstration of the [overview](../README.md) shows one formal evaluation campaign of the
[coordinated two-operator investigation](coordinated_operations.md), seed 20270202. The campaign is the lowest of the
four seeds; the rule was fixed before the animation was drawn, and the other campaigns were not compared for their
appearance. Every element is read from the record of that campaign, and a test compares each frame with the record. No
text written by the model appears.

- **Frames.** One frame for each of the 26 orbit files of the campaign, every six hours while the event is open and
  once a day afterwards. Frames with a request, an assignment or a maneuver are held longer.
- **SDA operator panel.** Hours after the breakup, the state of the event, the number of fragments catalogued, the
  tracking requests received in that file and the additional tracking assigned.
- **Centre panel.** The six satellites and the catalogued fragments at their recorded positions in one fixed
  orthographic view. A fragment is drawn at its state in the orbit file. A satellite is drawn at its last daily orbit
  fit, at 0 h of the day, so it holds one position for up to four frames and then moves.
- **Fleet operator panel.** The close approaches marked too uncertain to assess, the tracking requested, and any
  avoidance maneuver with its origin: selected by the AI fleet operator and accepted by the software, or commanded by
  conventional automation. The collision probabilities before and after are those calculated by software.
- **Arrows and timeline.** An arrow marks each exchange in the file where it occurred. The timeline keeps a marker for
  every request, assignment and maneuver, and for the two close approaches with their recorded miss distances.

The animation is schematic in three respects, stated on every frame: the orbit radius is drawn 1.5 times too large,
time is compressed, and one frame stands for one orbit file. The software refused no command in this campaign, so no
refusal is drawn. The count of 20 fragments on the SDA panel is given for the viewer; the operators are not told how
many fragments exist.

## Model and hardware configuration

The values below are taken from the configuration recorded with each evaluation. All evaluations ran on one desktop
computer with an RTX 3070 graphics card (8 GB) and 32 GB of system memory, with the model server bound to the local
machine and started offline.

| Setting | Qwen 4 35B | Muse Glimmer 1.5 30B |
|---|---|---|
| Model file | Qwen4-35B-A3B, quantization UD-IQ4_XS | Muse-Glimmer-1.5-30B, quantization INT4-Q4_K |
| Model server | llama.cpp `llama-server`, build b13368 | llama.cpp `llama-server`, build b13489 |
| Context length | 8,192 tokens; 16,384 at 50 satellites | 8,192 tokens in comparison campaigns; 16,384 in formal evaluation campaigns, at 50 satellites and in mission design |
| Largest answer | 2,048 tokens | 2,048 tokens |
| Sampling | Temperature 0, seed 0 | Temperature 0, seed 0 |
| Parallel requests | 1 | 1 |
| Reasoning mode | Off | Requested off; cannot be disabled completely |
| Placement | All layers assigned to the graphics card, with the expert weights of 32 layers held in system memory | 21 of 52 layers on the graphics card |
| Median time per request | 20 s in the benchmark; 16 to 20 s in the 90-day campaigns | 99 s in the breakup campaigns; 150 s in the 60-day campaigns |

Qwen 4 35B is the low-latency model. Neither model fits entirely on the graphics card, so the benchmark criterion on
memory is not met by either.

## Limitations

- The diagrams describe a simulation. No component is connected to a real spacecraft, sensor or catalogue.
- The model interface serves one model and one request at a time. Throughput for a larger fleet was not measured.
- The processor of the desktop computer is not part of the evaluation records and is not stated here.
- The configuration of the seven other models is described in [Model selection](choosing_the_model.md) only as far as it
  was recorded.
