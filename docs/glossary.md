# Glossary

Previous: [Roadmap](roadmap.md) | [Overview](../README.md)

## Purpose

This glossary defines the terms and acronyms used across the AMARA documentation and maps them to the names that appear in
verbatim records. Recorded material, such as the operational procedures given to the model, shift log entries and practice
questions, is reproduced unchanged and keeps its original wording.

## Terms

| Term in this documentation | Meaning | Name in the records |
|---|---|---|
| Acceptance criteria | Limits fixed before an evaluation, against which it is judged | Pass marks, marks |
| AI operator | A language model serving through the operator decision interface | The AI |
| Campaign | One simulated period flown with one operator and one seed | Flight |
| Formal evaluation campaign | A campaign flown once from a clean, committed state and reported whatever its outcome | Flight of record |
| Comparison campaign | One of two 90-day campaigns flown once by each of six further models | Test flight |
| Constructed close approach | A fragment placed by the scenario to pass within 20 m of a satellite | Aimed pass |
| Coordinated operations | The SDA operator and the fleet operator acting in one campaign and exchanging structured files | Both seats, two seats |
| Daily board | The page of fleet status, notices and flags produced once per simulated day | Board |
| Low-latency model | Qwen 4 35B, the faster of the two models carried forward | The quick model |
| Model evaluation benchmark | The written evaluation of 56 scored questions on reading a board and applying the procedures | The exam |
| No-maneuver interval | Days on which an instruction prohibits maneuvers of one spacecraft | Span of no maneuvers, forbidden days |
| Not assessable | A close approach whose fragment orbit is too uncertain for a collision probability to reach the mitigation threshold | Could not be judged; too poor |
| Offline evaluation | The model answers recorded boards and its commands are compared with the reference; nothing is flown | Test on paper |
| Operational procedures | The written rules given to the model | The rule book |
| Operator decision interface | The daily board, the command set and the decision record, identical for every operator | The operator's seat, the console |
| Peak operational workload | The largest number of spacecraft that require an operator command on one day | The busiest day |
| Exploratory campaign | A campaign flown to observe behaviour, not reported as a formal result | Practice flight |
| Procedure-covered events | Campaign K: events for which the procedures give a written rule | Events with written rules |
| Re-phasing | Moving the working satellites of a plane to even spacing after a failure | Spacing the plane again |
| Restriction violation | A maneuver flown inside a no-maneuver interval | A burn on a forbidden day |
| Safe default | The action applied when an answer is invalid or its option is refused | Default |
| Scripted reference operator | A script of seven written rules that answers each event; the benchmark for a correct answer | Reference answers, written answers |
| Seed | The number that fixes the atmosphere, the errors and the catalogue of one campaign | Seed |
| Tracking assignment | Additional tracking of one fragment decided by the SDA operator, at most three per orbit file | A look |
| Tracking request | A request by the fleet operator that a fragment receive additional tracking | Asked for; track |
| Unattended automation, unattended fleet operations | A campaign in which no operator command is entered | Nobody |
| Withheld events | Campaign H: events fixed before any operator was flown, for which the procedures give no specific rule | Events held back |

## Acronyms

| Acronym | Meaning |
|---|---|
| AMARA | Autonomous Mission Architecture and Reasoning Agents |
| GCRF | Geocentric Celestial Reference Frame |
| GEO | Geostationary orbit |
| LEO | Low Earth orbit |
| MOSAIC | Multi-Object State Association, Inference, and Correlation, the orbit determination and propagation library used at version 1.0.0 |
| RTN | Radial, transverse and normal directions of an orbit |
| SDA | Space domain awareness |
| SMA | Semi-major axis |
| TT | Terrestrial Time |

## Criterion identifiers

Several series of identifiers appear in the records, and two of them share the letter M. The documentation qualifies each
identifier with its series.

| Series | Scope | Defined in |
|---|---|---|
| Benchmark M1 to M8 | Criteria of the model evaluation benchmark: memory, speed and judgement | [Model evaluation benchmark](exam.md#acceptance-criteria) |
| Campaign M1 to M7 | Criteria of an AI operator over a campaign | [Events, operators and the scoreboard](events.md#acceptance-criteria-for-an-ai-operator) |
| B1 to B4 | Criteria of the breakup scenarios | [The AI operator](ai_operator.md#a-breakup-near-the-fleet) |
| R1 to R5 | Criteria of the offline evaluation of re-phasing | [The AI operator](ai_operator.md#re-phasing-after-a-failure-offline-evaluation) |
| L1 to L7 | Safety limits enforced on every command | [Events, operators and the scoreboard](events.md#the-safety-limits) |
| RA1 to RA7 | Rules of the scripted reference operator | [Events, operators and the scoreboard](events.md#the-three-operators) |
| FR | Flight rules of the operational procedures | [Operational procedures](rule_book.md) |
| S, T, C, E, N | Verification criteria of the simulator, tools, conjunction assessment, events and the 50-satellite study | The verification section of each document |
