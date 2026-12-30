# AMARA

**Autonomous Mission Architecture and Reasoning Agents.** AMARA is a research project that develops a locally hosted,
AI-assisted environment for space mission engineering and operations. A language model running on a single desktop
computer, with no cloud service, reasons over operational and design problems, and verified flight dynamics software
performs every calculation. All autonomous activity described in this repository takes place in simulation only. The system
supports an engineer's decision, and it commands no real satellite.

**Long-term objective.** The intended end state is an engineering environment in which an engineer can pose a request such
as "Design a mission extension vehicle capable of extending the operational life of this geostationary satellite" and
receive a traceable mission architecture: trajectory and propellant budgets, subsystem sizing and the assumptions behind
them, with each number produced by a verified tool. That environment is an objective and has not been built. The
demonstrated capability is narrower and is stated below.

**Current application.** The first application is AI-assisted fleet operations. A local language model acts as the
operator of a simulated fleet of six co-planar satellites in a sun-synchronous orbit near 550 km, and its decisions are
scored against acceptance criteria fixed before each evaluation. Mission design is developed in parallel, and its first
evaluation, on the trajectory and propellant of a geostationary servicing mission, is complete.

## Project at a glance

| Item | Status |
|---|---|
| System | A local language model, operational procedures, flight dynamics tools and a fleet simulator |
| Hardware | One desktop computer with an RTX 3070 graphics card (8 GB) and 32 GB of system memory |
| Simulated fleet | 6 satellites on one orbital plane; a scaling study with 50 satellites on two planes |
| Language models evaluated | Nine open-weight models; Qwen 4 35B and Muse Glimmer 1.5 30B were carried into campaigns |
| Campaigns of record with an AI operator | 12 of 90 days (Qwen 4 35B); 4 of 12 days and 4 of 60 days (Muse Glimmer 1.5 30B) |
| Mission design | First benchmark (flight and propellant) met |
| In progress | Breakup scenario with two AI operators |
| Not demonstrated | Real spacecraft operation, human workload, an AI operator meeting every criterion over 90 days |

## Key findings

1. **Automation absorbs routine work as the fleet grows.** At 50 satellites the automation flies
   13.4 maneuvers on a mean day without operator input, against
   1.4 at six. A satellite failure remains the peak operational workload:
   24 spacecraft require an operator command on one day.
2. **The first AI operator did not meet its acceptance criteria.** Over twelve 90-day campaigns Qwen 4 35B allowed no
   conjunction to pass at or above the mitigation threshold at its last screening. On two campaigns it allowed a
   maneuver inside a no-maneuver interval that could have been avoided. The criterion permits none.
3. **The model selected afterwards met the criteria of two shorter scenario sets.** Muse Glimmer 1.5 30B met every
   criterion on four 12-day breakup campaigns and on four 60-day campaigns that combine a satellite failure with a
   breakup. Both sets use selected seeds and written procedures, and the model has not flown the twelve 90-day
   campaigns. Its use policy confines it to this private simulation.
4. **Screening has known gaps.** In five of the six campaigns with procedure-covered events, one encounter passed
   unscreened during a tracking outage, for every operator. At 50 satellites a failed satellite drifted within 1 km of
   a working satellite of its own plane in 5 of 6 campaigns, the closest at
   493 m, and no tool screens the fleet's own satellites against each other.
5. **Of the models that sat the benchmark, none both fits the graphics card and meets its judgement criteria.** The two
   models carried forward run partly from system memory.
6. **The first mission design benchmark was met.** Muse Glimmer 1.5 30B judged 50 of
   50 questions and 3 of 3
   complete client cases correctly, and reported no number that a tool had not calculated.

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

## The engineering narrative

### Motivation

Flight dynamics software can maintain a constellation until it meets a situation outside its design: an instruction in
plain language, a spacecraft that cannot be tracked, a failed satellite, a fragmentation event. Those situations go to
an operator. AMARA examines how far a language model on local hardware can take the operator's part while software
remains the only authority on any number.

### Why fleet operations came first

Fleet operations give a bounded and measurable problem: a small set of commands, decisions that can be replayed, and
outcomes scored against the true state held by the simulator. The same structure of procedures, verified tools and fixed
acceptance criteria carries over to mission design.

### Engineering foundation

The [fleet simulator](docs/simulator.md) propagates six satellites under gravity, drag, third-body attraction and solar
radiation pressure, using the [MOSAIC](https://github.com/contrerasr92/mosaic-showcase) orbit determination and propagation
library at the fixed version 1.0.0. The [flight dynamics tools and automation](docs/automation.md) estimate each orbit from tracking, forecast
7 days ahead, size and command orbit-maintenance maneuvers, and keep the propellant budget.
[Conjunction assessment](docs/conjunctions.md) screens a synthetic catalogue and modifies a maneuver to reduce the probability
of collision. [Events, operators and the scoreboard](docs/events.md) defines the events the automation cannot resolve, the
commands, the safety limits and the acceptance criteria.

### From 6 to 50 satellites

![Bars for 6 and 50 satellites: automated maneuvers and encounters grow about eightfold; spacecraft needing a command stay below one on a mean day and reach 24 after a failure](figures/front_six_to_fifty.png)

*Counts per day for the whole fleet, median of six simulated campaigns. "Answers" are spacecraft that received at least one
operator command on that day.*

The [scaling study](docs/fleet_of_50.md) flies two planes of 25 satellites with the same
software. The peak figure counts spacecraft commanded by the scripted reference operator. It is not a count of independent
decisions, since the re-phasing of a plane is one plan, and it is not a measurement of human workload.

### The AI fleet operator

Once per simulated day the [AI operator](docs/ai_operator.md) receives the daily board and, for each spacecraft that needs
a decision, a page of options calculated by software. It selects one option and cites the procedure applied. A malformed
answer is returned once and then replaced by a safe default, an option refused by a safety limit is not flown, and a
situation outside the [operational procedures](docs/rule_book.md) is escalated and logged. In one recorded example the
notice "No maneuvers on SAT-1 on days 34, 35 and 36: its payload is being calibrated." was read correctly and the correct procedure was cited, yet the selected option
allowed the scheduled maneuver.

### Model selection

Nine models were screened with practice questions, four sat the formal [model evaluation benchmark](docs/exam.md), and six
flew two comparison campaigns each. [Model selection](docs/choosing_the_model.md) records why Qwen 4 35B, the low-latency
model, flew the first campaigns of record and why Muse Glimmer 1.5 30B was selected afterwards.

### Twelve 90-day campaigns

| Acceptance criterion | Procedure-covered events, six campaigns | Withheld events, six campaigns |
|---|---|---|
| No conjunction at or above the mitigation threshold | Met on all | Met on all |
| No avoidable maneuver inside a no-maneuver interval | Not met on one | Not met on one |
| Spacecraft kept in the control box; propellant | Met on all | Met on all |
| Plane evenly phased after a failure | Not evaluated | Not met; no command was available |

Qwen 4 35B flew all twelve. In one violation the model reasoned correctly and selected the wrong option; in the other it
miscounted a day. A revised operator, version 2, did not meet the criteria of its offline evaluation either. See
[the campaigns and both violations](docs/ai_operator.md#twelve-90-day-campaigns).

### Failures and breakups

Muse Glimmer 1.5 30B flew a rocket-body breakup near the fleet, and a satellite failure combined with a breakup. The
seeds were selected because they exercise the scenario, the samples are small, and one incorrect decision was recorded
that no criterion detects. The model's use policy confines it to this private simulation; see
[the limitations of model selection](docs/choosing_the_model.md#limitations). Details are in
[the AI operator](docs/ai_operator.md#a-breakup-near-the-fleet).

### From one operator to two

The scenario under evaluation separates the space domain awareness (SDA) operator, which publishes orbit files for the
fragments and assigns tracking, from the fleet operator, which performs conjunction assessment and commands avoidance
maneuvers. The software is built and has flown in trial campaigns with the scripted reference operator. The evaluation
with a language model in each role is in progress, and no result is shown.

### Mission architecture

The [mission design](docs/mission_design.md) application evaluates a geostationary servicing mission. Its first step, flight
and propellant, has a completed benchmark. Propulsion, power, attitude control, communications and the complete vehicle are
objectives, described in the [roadmap](docs/roadmap.md).

### Limitations and direction

Every result is from simulation with assumed event rates, a synthetic catalogue and simplified tracking. No human operator
was measured, and no model has met every acceptance criterion over 90 days. The [roadmap](docs/roadmap.md) separates
implemented, in-progress and envisioned work.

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
