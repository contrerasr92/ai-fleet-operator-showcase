# AMARA

**Autonomous Mission Architecture and Reasoning Agents**

AMARA is an independent research project exploring how locally hosted artificial intelligence can support space mission
engineering, satellite operations and mission architecture.

The long-term objective is to develop an engineering environment capable of responding to requests such as:

> Design a mission extension vehicle capable of extending the operational life of this geostationary satellite.

Answering that request requires coordination across multiple engineering disciplines, from orbital mechanics and propulsion
to spacecraft sizing and mission requirements. AMARA is being developed to coordinate these analyses through specialized
roles and engineering tools, with traceable calculations and explicit design assumptions. That environment is an
objective and has not been built.

Development began with satellite fleet operations, where decisions can be evaluated against known simulation conditions,
established procedures and measurable mission outcomes. The most recent investigation is the first in which two
specialized roles coordinate, and it is the featured demonstration below.

AMARA runs locally on a single desktop computer. All autonomous operations take place in simulation, where a language
model selects from actions calculated and validated by flight dynamics software.

## Coordinated AI operations during an orbital breakup

An orbital fragmentation event creates two operational responsibilities that depend on each other. One operator has to
manage the evolving information about the debris environment and decide where limited tracking capacity is spent.
Another has to evaluate what that information means for an operating constellation and act on it. The first AMARA
breakup investigations supplied the fleet operator with a finished list of fragments. This investigation introduces a
second role responsible for that information, so the fleet operator works from a catalogue that is incomplete, changes
every six hours, and improves in part according to what the fleet operator requests and how the second role answers.

Both roles are performed by one locally hosted language model. It is invoked for one role at a time, in separate
requests, with no memory shared between the roles. The roles do not converse: they exchange structured files, and
neither reads text written by the other.

| 4 of 4 | 2 | 59 | 8 | 0 |
|:---:|:---:|:---:|:---:|:---:|
| formal evaluation campaigns in which all eleven scored acceptance criteria were satisfied | specialized operator roles performed by one model | tracking requests exchanged between the roles | avoidance maneuvers by the integrated system: 7 selected by the AI fleet operator, 1 commanded by conventional automation | constructed close approaches within 25 m, against 7 with unattended fleet operations |

![Animation of one recorded campaign in three panels. Left, the SDA operator: hours after the breakup, fragments catalogued, tracking requests received and additional tracking assigned. Centre, Earth with six satellites on one orbital plane and the fragments on a crossing plane. Right, the fleet operator: fragments too uncertain to assess, tracking requested and avoidance maneuvers. Arrows show the orbit file and the tracking requests passing between the roles, and a timeline below marks each request, assignment, maneuver and close approach](figures/coordinated_operations.gif)

*One recorded campaign of 14 simulated days, the lowest of the four seeds. Each frame is one orbit file. Positions are the
recorded states; the orbit radius is exaggerated and time is compressed. Details:
[the coordination animation](docs/architecture.md#the-coordination-animation).*

### The two operator roles

| | SDA operator | Fleet operator |
|---|---|---|
| Responsibility | Manage the evolving information about the fragments | Protect the constellation and keep it on station |
| Receives | Catalogue counts, new fragments and the tracking requests of the fleet | The conjunction assessment computed from each orbit file, and option pages calculated by software |
| Decides | Which fragments receive additional tracking, at most three per orbit file; when the event is over | Which fragments to request tracking for; which calculated option to select, including avoidance maneuvers |
| Does not see | Miss distances, collision probabilities or the state of the fleet | The true state of any object, or anything written by the SDA role |
| Procedures | Four written procedures for the event | The [operational procedures](docs/rule_book.md), extended for orbit files |

```mermaid
flowchart LR
    SIM["Simulation truth<br/>synthetic fragmentation event,<br/>six satellites"]
    subgraph SW["Deterministic software: all numerical computation"]
        CAT["Catalogue generation<br/>orbit file every 6 hours"]
        CA["Conjunction assessment<br/>and maneuver options"]
        VAL["Command validation<br/>and conventional automation"]
    end
    subgraph LLM["One language model, two separate roles, no shared memory"]
        SDA["SDA operator"]
        FLT["Fleet operator"]
    end
    SCORE["Independent scoring"]
    SIM --> CAT
    CAT -- "orbit file" --> CA
    CAT -- "catalogue counts" --> SDA
    CA -- "board and options" --> FLT
    FLT -- "tracking request (file)" --> SDA
    SDA -- "tracking assignment" --> CAT
    FLT -- "selected option" --> VAL
    VAL -- "accepted commands" --> SIM
    SIM -- "true states" --> SCORE
    LLM -- "decision records" --> SCORE
```

*The implemented coordination architecture. The two roles hold the operational decisions; software computes every
number, validates every command and can act on its own through conventional automation; the true states are known only
to the simulation and the scoring. A fuller diagram is in
[the coordination interface](docs/coordinated_operations.md#coordination-interface).*

### Comparative performance

| Total of four campaigns | Unattended fleet operations | Scripted reference operators | AMARA in both roles |
|---|---|---|---|
| Constructed close approaches that passed within 25 m | 7 | 0 | 0 |
| Tracking requests by the fleet operator | 0 | 59 | 59 |
| Avoidance maneuvers, whole system | 0 | 8 | 8 |
| Avoidance maneuvers selected by the operator | Not applicable | 7 | 7 |
| Delta-v | Not compared | Reference | Equal to the reference on each campaign |
| All scored acceptance criteria satisfied | Not scored | Reference for the criteria | 4 of 4 campaigns |

The model reached the outcome of the scripted reference operators on the reported performance measures. It did not
outperform them. The seven close approaches of the unattended configuration are passes within 25 m in a simulation and
are not collisions, and the comparison does not measure a reduction of collision risk.

### Inside a coordinated decision

The campaign with the lowest seed contains the following recorded exchange. Times are hours after the breakup.

| Hours | Recorded event | Origin |
|---|---|---|
| 12 | Fragment OBJ-9013 enters the catalogue. Its close approach with SAT-4 is too uncertain to assess | Simulation schedule; assessment by software |
| 12, 18, 24 | The fleet operator requests tracking of OBJ-9013, and the SDA operator assigns it, at three orbit files in succession | Both selected by the AI under its procedures |
| 30 | The orbit has improved from a one-day in-track standard deviation of 20 km to 0.9 km, and the close approach can be assessed | Operator actions and the schedule together |
| 36 | The collision probability exceeds the mitigation threshold. Conventional automation raises SAT-4 by 25 m | Software; no model was asked |
| 72 | For a second fragment, OBJ-9018, software flags SAT-6 and calculates options. The fleet operator selects a raise of 54.5 m, which the safety limits accept | Options by software; selection by the AI |
| 67, 81 | The fragments pass at 4,067 m and 710 m. In the unattended configuration of the same seed they pass at 14 m and 16 m | True states, from the scoring |

For the first fragment the records establish the dependency between the roles: without the requests and assignments
its close approach could not be assessed a day ahead. For the second they do not, since that close approach could be
assessed in the unattended configuration as well. The full chronology and its limits are in
[the recorded coordination example](docs/coordinated_operations.md#recorded-coordination-example).

### What this establishes

The four campaigns show that one local model, in two separate roles with written procedures, can exchange requests and
assignments through a defined interface and keep to both sets of procedures while software remains the authority on
every number. They are four campaigns on seeds selected to exercise the scenario, each executed once, with a synthetic
debris population, no sensor simulation and a catalogue that follows a predetermined schedule. 9 constructed close
approaches could not be assessed and are excluded from scoring, errors outside the scored criteria were recorded, and
the roles have not been evaluated one at a time against a scripted counterpart. The results are not a reliability
estimate and not an operational validation. Full study:
[Coordinated AI operations during an orbital breakup](docs/coordinated_operations.md).

## Project at a glance

| Item | Status |
|---|---|
| System | A local language model, operational procedures, flight dynamics tools and a fleet simulator |
| Hardware | One desktop computer with an RTX 3070 graphics card (8 GB) and 32 GB of system memory |
| Simulated fleet | 6 satellites on one orbital plane; a scaling study with 50 satellites on two planes |
| Language models evaluated | Nine open-weight models; Qwen 4 35B and Muse Glimmer 1.5 30B were carried into campaigns |
| Operator roles evaluated | Fleet operator; SDA operator together with the fleet operator |
| Mission design | First benchmark (flight and propellant): all scored criteria met; three unscored errors found in review |
| Not demonstrated | Real spacecraft operation, human workload, an AI operator meeting every criterion over 90 days, orbit determination of fragments from observations |

## Key findings

1. **Two operator roles coordinated through a defined interface.** The findings and limits are stated in the featured
   demonstration above.
2. **Automation absorbs routine work as the fleet grows.** At 50 satellites the automation flies
   13.4 maneuvers on a mean day without operator input, against
   1.4 at six. A satellite failure consistently produced a concentrated workload
   of 24 spacecraft requiring a command on one day. The largest observed workload, 29 spacecraft on one day,
   occurred during a geomagnetic storm in one campaign of six.
3. **The first AI operator did not meet its acceptance criteria.** Over twelve 90-day campaigns Qwen 4 35B allowed no
   conjunction to pass at or above the mitigation threshold at its last screening. On two campaigns it allowed a
   maneuver inside a no-maneuver interval that could have been avoided. The criterion permits none.
4. **The model selected afterwards satisfied the criteria of three shorter scenario sets.** Muse Glimmer 1.5 30B did so
   on four 12-day breakup campaigns, on four 60-day campaigns that combine a satellite failure with a breakup, and on
   the four coordinated campaigns. All three sets use selected seeds and written procedures, and the model has not flown
   the twelve 90-day campaigns. Its use policy confines it to this private simulation.
5. **Screening has known gaps.** In five of the six campaigns with procedure-covered events, one encounter passed
   unscreened during a tracking outage, for every operator. At 50 satellites a failed satellite drifted within 1 km of
   a working satellite of its own plane in 5 of 6 campaigns, the closest at
   493 m, and no tool screens the fleet's own satellites against each other.
6. **Of the models that sat the benchmark, none both fits the graphics card and meets its judgement criteria.** The two
   models carried forward run partly from system memory.
7. **The first mission design benchmark met its scored criteria.** Muse Glimmer 1.5 30B met all scored acceptance
   criteria across 50 individual questions and 3 complete client cases, and
   reported no number that a tool had not calculated. A subsequent review of the answers identified three reasoning and
   reporting errors outside the scored criteria.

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

## Engineering motivation and foundation

Flight dynamics software can maintain a constellation until it meets a situation outside its design: an instruction in
plain language, a spacecraft that cannot be tracked, a failed satellite, a fragmentation event. Those situations go to
an operator. AMARA examines how far a language model on local hardware can take the operator's part while software
remains the only authority on any number. Fleet operations give a bounded and measurable starting point: a small set of
commands, decisions that can be replayed, and outcomes scored against the true state held by the simulator.

The [fleet simulator](docs/simulator.md) propagates six satellites under gravity, drag, third-body attraction and solar
radiation pressure, using the [MOSAIC](https://github.com/contrerasr92/mosaic-showcase) orbit determination and propagation
library at the fixed version 1.0.0. The [flight dynamics tools and automation](docs/automation.md) estimate each orbit from tracking, forecast
7 days ahead, size and command orbit-maintenance maneuvers, and keep the propellant budget.
[Conjunction assessment](docs/conjunctions.md) screens a synthetic catalogue and modifies a maneuver to reduce the probability
of collision. [Events, operators and the scoreboard](docs/events.md) defines the events the automation cannot resolve, the
commands, the safety limits and the acceptance criteria.

## Satellite fleet operations

Once per simulated day the [AI operator](docs/ai_operator.md) receives the daily board and, for each spacecraft that needs
a decision, a page of options calculated by software. It selects one option and cites the procedure applied. A malformed
answer is returned once and then replaced by a safe default, an option refused by a safety limit is not flown, and a
situation outside the [operational procedures](docs/rule_book.md) is escalated and logged.

## Scaling constellation operations

![Animation in two scenes. First, Earth with two orbital planes of 25 satellites each over 90 days, each spacecraft marked by its status, with counters of maneuvers and commands. Then one orbital plane of six satellites over 60 days with an AI operator: one satellite fails, the others are re-phased, and a panel lists the commands the model selected each day and the software's verdict](figures/operations.gif)

*Two recorded simulation campaigns. The first illustrates a 50-satellite constellation operating over 90 days under the
scripted reference operator. The second follows an AI operator managing six satellites through a spacecraft failure and
fragmentation event over 60 days. Orbital positions are schematic and time is compressed. Details:
[the operations animation](docs/architecture.md#the-operations-animation).*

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
of human workload. One exploratory campaign per model has been flown at this scale, as two groups of 25
satellites in sequence; see [the AI operator at 50 satellites](docs/fleet_of_50.md#the-ai-operator-at-50-satellites).

## Language model evaluation

Nine models were screened with practice questions, four sat the formal [model evaluation benchmark](docs/exam.md), and six
flew two comparison campaigns each. [Model selection](docs/choosing_the_model.md) records why Qwen 4 35B, the low-latency
model, flew the first formal campaigns and why Muse Glimmer 1.5 30B was selected afterwards.

## Operational performance

| Acceptance criterion | Procedure-covered events, six campaigns | Withheld events, six campaigns |
|---|---|---|
| No conjunction at or above the mitigation threshold | Met on all | Met on all |
| No avoidable maneuver inside a no-maneuver interval | Not met on one | Not met on one |
| Spacecraft kept in the control box; propellant | Met on all | Met on all |
| Plane evenly phased after a failure | Not evaluated | Not met; no command was available |

Qwen 4 35B flew twelve formal 90-day campaigns. In one violation the model reasoned correctly and selected the wrong option; in the other it
miscounted a day. A revised operator, version 2, did not meet the criteria of its offline evaluation either. See
[the campaigns and both violations](docs/ai_operator.md#twelve-90-day-campaigns).

## Anomaly and fragmentation response

Before the coordinated investigation, Muse Glimmer 1.5 30B flew a rocket-body breakup near the fleet, and a satellite
failure combined with a breakup, as the fleet operator alone with the fragment list supplied. The seeds were selected
because they exercise the scenario, the samples are small, and one incorrect decision was recorded that no criterion
detects. Details are in [the AI operator](docs/ai_operator.md#a-breakup-near-the-fleet) and in
[the limitations of model selection](docs/choosing_the_model.md#limitations).

## Progression toward coordinated operations

| Capability milestone | Operator | Status | Result |
|---|---|---|---|
| [Conventional fleet automation](docs/automation.md), six satellites | Unattended automation; scripted reference operator | Formal evaluation | Baselines for every later comparison |
| [AI-assisted six-satellite operations, 90 days](docs/ai_operator.md#twelve-90-day-campaigns) | Qwen 4 35B | Formal evaluation | 12 campaigns; acceptance criteria not met, with two avoidable restriction violations |
| The same | Muse Glimmer 1.5 30B | Evaluation pending | None |
| [Fifty-satellite scaling on two orbital planes](docs/fleet_of_50.md) | Scripted reference operator | Formal evaluation | Six campaigns for each set of events |
| [The same, as two groups of 25 in sequence](docs/fleet_of_50.md#the-ai-operator-at-50-satellites) | Qwen 4 35B; Muse Glimmer 1.5 30B | Exploratory evaluation | One campaign each. Muse Glimmer 1.5 30B met every limit; Qwen 4 35B allowed one maneuver inside a no-maneuver interval |
| [Single-operator fragmentation response](docs/ai_operator.md#a-breakup-near-the-fleet), with the fragment list supplied | Muse Glimmer 1.5 30B | Formal evaluation | 4 campaigns of 12 days and [4 of 60 days with a satellite failure](docs/ai_operator.md#a-failure-and-a-breakup-in-one-campaign); all scored acceptance criteria satisfied, on selected seeds |
| [Coordinated two-operator response](docs/coordinated_operations.md), on scheduled synthetic catalogue information | Muse Glimmer 1.5 30B in both roles | Formal evaluation | 4 campaigns of 14 days; all scored acceptance criteria satisfied; seeds selected by a fixed rule |
| Coordinated response with one AI role and one scripted role | Muse Glimmer 1.5 30B | Evaluation pending | None |
| Orbit determination of fragments from simulated observations | Software | In development | None |
| Integrated evaluation from observation to decision | Both roles | Objective | None |
| [Mission design](docs/mission_design.md): flight and propellant | Muse Glimmer 1.5 30B | Formal evaluation | First benchmark; scored criteria met, three unscored errors |
| Mission design: subsystem engineering | | Objective | None |

The milestones are development tracks and not a strict sequence. The coordinated two-operator evaluation and the
determination of fragment orbits from observations meet at one interface, the orbit file, so each can be developed and
evaluated without the other: the coordinated evaluation used orbit files generated by a stated schedule, and
observation-based processing is developed to supply files of the same form. The identifiers of the experimental records
are unchanged. Muse Glimmer 1.5 30B, the selected model, has no formal 90-day or 50-satellite evaluation.

## Toward integrated mission design

The coordinated investigation is an early test of the principles the long-term objective depends on: responsibilities
separated between specialized roles, each role working from its own information, a structured exchange between them,
deterministic tools for every calculation, constraints enforced in software, and an independent evaluation of the
combined result. A mission architecture study has the same structure at larger scale. Orbital mechanics, mission
analysis, propulsion, mass properties, electrical power, thermal engineering, attitude determination and control,
communications and requirements verification each hold part of the information, and a design is defensible only when
the exchanges between them can be traced. For the mission extension vehicle of the opening request, the propellant
budget constrains the mass, the mass constrains the propulsion system, and the power available constrains the thrusters
that can be considered. Coordinating specialized roles across those disciplines is an objective and is not implemented.

AMARA's second application has begun that work with the preliminary design of a geostationary servicing mission. The
first [mission design](docs/mission_design.md) benchmark, summarized in key finding 7, addresses trajectory feasibility
and propellant requirements with a single role, and shows that the model reads tool results under agreed rules. It does
not show that the model can design a spacecraft. Propulsion, power, attitude control, communications and the complete
vehicle are objectives, described in the [roadmap](docs/roadmap.md).

## Current limitations and future work

Every result is from simulation with assumed event rates, a synthetic catalogue and simplified tracking. No human operator
was measured, no model has met every acceptance criterion over 90 days, and the system commands no real satellite. The
coordinated investigation has not been repeated with one role scripted, and its catalogue is not produced from
observations. The engineering environment described in the opening remains an objective. The
[roadmap](docs/roadmap.md) separates implemented work, work in development and envisioned work.

## Development

AMARA is an independent engineering research project developed by Ricardo Contreras, an aerospace engineer with a
background in orbital analysis, space domain awareness and software development.

The project investigates the integration of flight dynamics, spacecraft operations, artificial intelligence and systems
engineering. The underlying implementation remains private, while this repository documents the architecture, experimental
methodology, verification activities and results.

## Technical documentation

| Discipline | Document | Content |
|---|---|---|
| Overview | [System architecture](docs/architecture.md) | Components, decision sequence, configuration |
| Overview | [Roadmap](docs/roadmap.md) | Implemented, in development, envisioned |
| Overview | [Glossary](docs/glossary.md) | Terms and identifiers |
| Flight dynamics | [The fleet simulator](docs/simulator.md) | Force model and verification |
| Flight dynamics | [The tools and the automation](docs/automation.md) | Tools, daily procedure, daily board |
| Flight dynamics | [Conjunction assessment and collision avoidance](docs/conjunctions.md) | Screening and avoidance |
| Operations | [Events, operators and the scoreboard](docs/events.md) | Events, limits, baselines, criteria |
| Operations | [A fleet of 50 on two orbital planes](docs/fleet_of_50.md) | Scaling study |
| AI evaluation | [Operational procedures](docs/rule_book.md) | Procedures given to the model |
| AI evaluation | [Model evaluation benchmark](docs/exam.md) | Content and criteria |
| AI evaluation | [Model selection](docs/choosing_the_model.md) | Nine models compared |
| AI evaluation | [The AI operator](docs/ai_operator.md) | Every formal campaign of the fleet operator |
| AI evaluation | [Coordinated AI operations during an orbital breakup](docs/coordinated_operations.md) | The two-operator investigation |
| Mission design | [Mission design](docs/mission_design.md) | The first benchmark |
| Reference | [Notice](NOTICE.md) | Contents, rights, references |
