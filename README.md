# AMARA

**Autonomous Mission Architecture and Reasoning Agents**

AMARA is an independent research project exploring how locally hosted artificial intelligence can support space mission
engineering, satellite operations and mission architecture.

The long-term objective is to develop an engineering environment capable of responding to requests such as:

> Design a mission extension vehicle capable of extending the operational life of this geostationary satellite.

Answering that request requires coordination across multiple engineering disciplines, from orbital mechanics and propulsion
to spacecraft sizing and mission requirements. AMARA is being developed to coordinate these analyses through specialized
engineering tools, with traceable calculations and explicit design assumptions. That environment is an objective and has
not been built.

Development began with satellite fleet operations, where decisions can be evaluated against known simulation conditions,
established procedures and measurable mission outcomes.

AMARA runs locally on a single desktop computer. All autonomous operations take place in simulation, where a language
model selects from actions calculated and validated by flight dynamics software.

![Animation in two scenes. First, Earth with two orbital planes of 25 satellites each over 90 days, each spacecraft marked by its status, with counters of maneuvers and commands. Then one orbital plane of six satellites over 60 days with an AI operator: one satellite fails, the others are re-phased, and a panel lists the commands the model selected each day and the software's verdict](figures/operations.gif)

*Two recorded simulation campaigns. The first illustrates a 50-satellite constellation operating over 90 days under the
scripted reference operator. The second follows an AI operator managing six satellites through a spacecraft failure and
fragmentation event over 60 days. Orbital positions are schematic and time is compressed. Details:
[the operations animation](docs/architecture.md#the-operations-animation).*

## Project at a glance

| Item | Status |
|---|---|
| System | A local language model, operational procedures, flight dynamics tools and a fleet simulator |
| Hardware | One desktop computer with an RTX 3070 graphics card (8 GB) and 32 GB of system memory |
| Simulated fleet | 6 satellites on one orbital plane; a scaling study with 50 satellites on two planes |
| Language models evaluated | Nine open-weight models; Qwen 4 35B and Muse Glimmer 1.5 30B were carried into campaigns |
| Mission design | First benchmark (flight and propellant): all scored criteria met; three unscored errors found in review |
| Not demonstrated | Real spacecraft operation, human workload, an AI operator meeting every criterion over 90 days |

## Key findings

1. **Automation absorbs routine work as the fleet grows.** At 50 satellites the automation flies
   13.4 maneuvers on a mean day without operator input, against
   1.4 at six. A satellite failure consistently produced a concentrated workload
   of 24 spacecraft requiring a command on one day. The largest observed workload, 29 spacecraft on one day,
   occurred during a geomagnetic storm in one campaign of six.
2. **The first AI operator did not meet its acceptance criteria.** Over twelve 90-day campaigns Qwen 4 35B allowed no
   conjunction to pass at or above the mitigation threshold at its last screening. On two campaigns it allowed a
   maneuver inside a no-maneuver interval that could have been avoided. The criterion permits none.
3. **The model selected afterwards met the criteria of three shorter scenario sets.** Muse Glimmer 1.5 30B met every
   criterion on four 12-day breakup campaigns, on four 60-day campaigns that combine a satellite failure with a
   breakup, and on four 14-day breakup campaigns in which it served as both the SDA operator and the fleet operator.
   All three sets use selected seeds and written procedures, and the model has not flown the twelve 90-day
   campaigns. Its use policy confines it to this private simulation.
4. **Screening has known gaps.** In five of the six campaigns with procedure-covered events, one encounter passed
   unscreened during a tracking outage, for every operator. At 50 satellites a failed satellite drifted within 1 km of
   a working satellite of its own plane in 5 of 6 campaigns, the closest at
   493 m, and no tool screens the fleet's own satellites against each other.
5. **Of the models that sat the benchmark, none both fits the graphics card and meets its judgement criteria.** The two
   models carried forward run partly from system memory.
6. **The first mission design benchmark met its scored criteria.** Muse Glimmer 1.5 30B met all scored acceptance
   criteria across 50 individual questions and 3 complete client cases, and
   reported no number that a tool had not calculated. A subsequent review of the answers identified three reasoning and
   reporting errors outside the scored criteria.

## Demonstration sequence

The evaluations follow four steps of increasing difficulty. Each row carries one of three status terms: "of record",
"practice, not of record" or "in progress".

| Step | Scenario | Operator | Status | Result |
|---|---|---|---|---|
| 1 | [Six satellites, 90 days](docs/ai_operator.md#twelve-90-day-campaigns) | Qwen 4 35B | of record | 12 campaigns; acceptance criteria not met, with two avoidable restriction violations |
| 1 | The same | Muse Glimmer 1.5 30B | none | No 90-day campaign of record |
| 2 | [50 satellites on two orbital planes, 90 days](docs/fleet_of_50.md) | Scripted reference operator | of record | Scaling study, six campaigns for each set of events |
| 2 | [The same, as two groups of 25 in sequence](docs/fleet_of_50.md#the-ai-operator-at-50-satellites) | Qwen 4 35B; Muse Glimmer 1.5 30B | practice, not of record | One campaign each. Muse Glimmer 1.5 30B met every limit; Qwen 4 35B allowed one maneuver inside a no-maneuver interval |
| | [Breakup response by the fleet operator alone](docs/ai_operator.md#a-breakup-near-the-fleet), with the fragment list supplied | Muse Glimmer 1.5 30B | of record | 4 campaigns of 12 days and [4 of 60 days with a satellite failure](docs/ai_operator.md#a-failure-and-a-breakup-in-one-campaign); every criterion met, on selected seeds |
| 3 | [Processing a breakup](docs/ai_operator.md#the-two-operator-scenario): the space domain awareness (SDA) operator | Muse Glimmer 1.5 30B | in progress | No result is shown |
| 4 | [Operations during a breakup](docs/ai_operator.md#the-two-operator-scenario): SDA operator and fleet operator together | Muse Glimmer 1.5 30B in both roles | of record | 4 campaigns of 14 days; every scored criterion met; no pass within 25 m, against 7 with no operator at the fleet seat; seeds selected by a fixed rule |

The selected model, Muse Glimmer 1.5 30B, has no campaign of record at step 1 or step 2. In steps 3 and 4 the orbit
files of the fragments follow a stated schedule and are not the product of orbit determination, so step 4 evaluates the
decisions of the two operators and not the processing of observations.

## System architecture

```mermaid
flowchart LR
    subgraph TRUTH["Fleet simulator (truth side)"]
        DYN["Orbit propagation<br/>gravity, drag, third bodies,<br/>radiation pressure, maneuvers"]
        EVT["Scripted events<br/>instructions, outages, faults,<br/>failures, breakups"]
    end
    subgraph OPS["Operator side"]
        TOOLS["Flight dynamics tools<br/>orbit fit, forecast, maneuver sizing,<br/>conjunction assessment, propellant"]
        AUTO["Automation<br/>fixed daily procedure"]
        BOARD["Daily board and option pages"]
        LIMITS["Seven safety limits<br/>enforced in code"]
    end
    subgraph DEC["Operator decision interface"]
        LLM["Local language model<br/>with operational procedures"]
        REF["Scripted reference operator"]
        UNATT["Unattended automation"]
    end
    SCORE["Scoreboard and<br/>acceptance criteria"]
    TRUTH -- "tracking only" --> TOOLS
    TOOLS --> AUTO --> BOARD --> DEC
    DEC -- "one option per spacecraft" --> LIMITS
    LIMITS -- "accepted commands" --> TRUTH
    TRUTH -- "true states" --> SCORE
    DEC -- "decision record" --> SCORE
```

*The implemented system. The operator side receives tracking and never the true state. Each campaign is flown with one of
three operators, which share the board, commands and safety limits. The language model selects among calculated options
and supplies no number that is used. Further diagrams: [System architecture](docs/architecture.md).*

## Engineering motivation

Flight dynamics software can maintain a constellation until it meets a situation outside its design: an instruction in
plain language, a spacecraft that cannot be tracked, a failed satellite, a fragmentation event. Those situations go to
an operator. AMARA examines how far a language model on local hardware can take the operator's part while software
remains the only authority on any number.

## Satellite fleet operations as a starting point

Fleet operations give a bounded and measurable problem: a small set of commands, decisions that can be replayed, and
outcomes scored against the true state held by the simulator.

## Flight dynamics and automation

The [fleet simulator](docs/simulator.md) propagates six satellites under gravity, drag, third-body attraction and solar
radiation pressure, using the [MOSAIC](https://github.com/contrerasr92/mosaic-showcase) orbit determination and propagation
library at the fixed version 1.0.0. The [flight dynamics tools and automation](docs/automation.md) estimate each orbit from tracking, forecast
7 days ahead, size and command orbit-maintenance maneuvers, and keep the propellant budget.
[Conjunction assessment](docs/conjunctions.md) screens a synthetic catalogue and modifies a maneuver to reduce the probability
of collision. [Events, operators and the scoreboard](docs/events.md) defines the events the automation cannot resolve, the
commands, the safety limits and the acceptance criteria.

## AI-assisted fleet operations

Once per simulated day the [AI operator](docs/ai_operator.md) receives the daily board and, for each spacecraft that needs
a decision, a page of options calculated by software. It selects one option and cites the procedure applied. A malformed
answer is returned once and then replaced by a safe default, an option refused by a safety limit is not flown, and a
situation outside the [operational procedures](docs/rule_book.md) is escalated and logged.

## Language model evaluation

Nine models were screened with practice questions, four sat the formal [model evaluation benchmark](docs/exam.md), and six
flew two comparison campaigns each. [Model selection](docs/choosing_the_model.md) records why Qwen 4 35B, the low-latency
model, flew the first campaigns of record and why Muse Glimmer 1.5 30B was selected afterwards.

## Operational performance

| Acceptance criterion | Procedure-covered events, six campaigns | Withheld events, six campaigns |
|---|---|---|
| No conjunction at or above the mitigation threshold | Met on all | Met on all |
| No avoidable maneuver inside a no-maneuver interval | Not met on one | Not met on one |
| Spacecraft kept in the control box; propellant | Met on all | Met on all |
| Plane evenly phased after a failure | Not evaluated | Not met; no command was available |

Qwen 4 35B flew twelve 90-day campaigns of record. In one violation the model reasoned correctly and selected the wrong option; in the other it
miscounted a day. A revised operator, version 2, did not meet the criteria of its offline evaluation either. See
[the campaigns and both violations](docs/ai_operator.md#twelve-90-day-campaigns).

## Scaling constellation operations

![Bars for 6 and 50 satellites: automated maneuvers and encounters grow about eightfold; spacecraft needing a command stay below one on a mean day and reach 24 after a failure](figures/front_six_to_fifty.png)

*Counts per day for the whole fleet, median of six campaigns. "Answers" are spacecraft given at least one operator
command on that day.*

The [scaling study](docs/fleet_of_50.md) flies two planes of 25 satellites with the same
software, and counts spacecraft commanded by the scripted reference operator.

| Event | Spacecraft requiring a command on one day |
|---|---|
| Ordinary operating day | 0 to 3 |
| Satellite failure and re-phasing of its plane | 24, in every campaign |
| Largest observed geomagnetic storm response | 29, in one campaign of six; at most 7 in the other five |

These are not counts of independent decisions, since the re-phasing of a plane is one plan, and they are not a measurement
of human workload. One practice campaign per model has been flown at this scale, as two groups of 25
satellites in sequence; see [the AI operator at 50 satellites](docs/fleet_of_50.md#the-ai-operator-at-50-satellites).

## Anomaly and fragmentation response

Muse Glimmer 1.5 30B flew a rocket-body breakup near the fleet, and a satellite failure combined with a breakup. The
seeds were selected because they exercise the scenario, the samples are small, and one incorrect decision was recorded
that no criterion detects. Details are in [the AI operator](docs/ai_operator.md#a-breakup-near-the-fleet) and in
[the limitations of model selection](docs/choosing_the_model.md#limitations).

## Coordinated spacecraft operations

The scenario under evaluation separates the space domain awareness (SDA) operator, which publishes orbit files for the
fragments and assigns tracking, from the fleet operator, which performs conjunction assessment and commands avoidance
maneuvers. Muse Glimmer 1.5 30B served in both roles, without shared memory, on 4 campaigns of record of 14 days.

| Fleet seat | Passes within 25 m, four campaigns | Avoidance maneuvers per campaign |
|---|---|---|
| No operator | 7 | 0 |
| Scripted reference operator | 0 | 2 |
| AI operator, with the AI as SDA operator | 0 | 2, of which the model selected 1, 2, 2 and 2; the automation commanded the rest |

Every scored criterion of both roles was met on all four campaigns, and the delta-v equalled that of the scripted
reference operator on each. The seeds were selected by a rule fixed beforehand that picks campaigns in which the
reference operator has to maneuver, the fragments are invented, and their orbit files follow a stated schedule. Step 3,
orbit determination by the SDA operator, is in progress. Details and limitations are in
[the two-operator scenario](docs/ai_operator.md#the-two-operator-scenario).

## Toward integrated mission design

The fleet operations investigation provides a framework for interpreting engineering information, coordinating numerical
tools, applying constraints and evaluating decisions against measurable outcomes. The same responsibilities arise during
mission design, where the system must evaluate competing configurations against mission requirements.

AMARA's second application investigates this capability through the preliminary design of a geostationary servicing
mission. The first evaluation addresses trajectory feasibility and propellant requirements. Subsequent evaluations are
intended to incorporate spacecraft subsystem sizing and integrated design trades in stages.

The first [mission design](docs/mission_design.md) benchmark, summarized in key finding 6, shows that the model reads
tool results under agreed rules. It does not show that the model can design a spacecraft. Propulsion, power, attitude control, communications and the complete
vehicle are objectives, described in the [roadmap](docs/roadmap.md).

## Current limitations and future work

Every result is from simulation with assumed event rates, a synthetic catalogue and simplified tracking. No human operator
was measured, no model has met every acceptance criterion over 90 days, and the system commands no real satellite. The engineering environment
described in the opening remains an objective. The [roadmap](docs/roadmap.md) separates implemented, in-progress and
envisioned work.

## Development

AMARA is an independent engineering research project developed by Ricardo Contreras, an aerospace engineer with a
background in orbital analysis, space domain awareness and software development.

The project investigates the integration of flight dynamics, spacecraft operations, artificial intelligence and systems
engineering. The underlying implementation remains private, while this repository documents the architecture, experimental
methodology, verification activities and results.

## Documentation

| Discipline | Document | Content |
|---|---|---|
| Overview | [System architecture](docs/architecture.md) | Components, decision sequence, configuration |
| Overview | [Roadmap](docs/roadmap.md) | Implemented, in progress, envisioned |
| Overview | [Glossary](docs/glossary.md) | Terms and identifiers |
| Flight dynamics | [The fleet simulator](docs/simulator.md) | Force model and verification |
| Flight dynamics | [The tools and the automation](docs/automation.md) | Tools, daily procedure, daily board |
| Flight dynamics | [Conjunction assessment and collision avoidance](docs/conjunctions.md) | Screening and avoidance |
| Operations | [Events, operators and the scoreboard](docs/events.md) | Events, limits, baselines, criteria |
| Operations | [A fleet of 50 on two orbital planes](docs/fleet_of_50.md) | Scaling study |
| AI evaluation | [Operational procedures](docs/rule_book.md) | Procedures given to the model |
| AI evaluation | [Model evaluation benchmark](docs/exam.md) | Content and criteria |
| AI evaluation | [Model selection](docs/choosing_the_model.md) | Nine models compared |
| AI evaluation | [The AI operator](docs/ai_operator.md) | Every campaign of record |
| Mission design | [Mission design](docs/mission_design.md) | The first benchmark |
| Reference | [Notice](NOTICE.md) | Contents, rights, references |
