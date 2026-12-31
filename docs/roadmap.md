# Roadmap

Previous: [System architecture](architecture.md) | [Overview](../README.md) | Next: [Glossary](glossary.md)

## Purpose

This document separates what AMARA has implemented and evaluated from what is in development and what is an objective. An
entry under "Implemented" has recorded results in this repository. An entry under "In development" has software or criteria
in place and no result shown. An entry under "Envisioned" is an objective with no implementation, and nothing in this
repository should be read as evidence for it.

## Implemented and evaluated

| Capability | Evidence | Principal limitation |
|---|---|---|
| Six-satellite fleet simulator and flight dynamics tools | [Simulator](simulator.md), [tools and automation](automation.md), [conjunction assessment](conjunctions.md) | Numerical verification against the project's own simulator; not validated against flight data |
| Events, safety limits, baseline operators and acceptance criteria | [Events, operators and the scoreboard](events.md) | Event rates and limits are assumptions of the study |
| Scaling of the automation to 50 satellites on two planes | [A fleet of 50](fleet_of_50.md) | The fleet's own satellites are not screened against each other |
| Model evaluation benchmark and selection among nine models | [Benchmark](exam.md), [model selection](choosing_the_model.md) | One sitting per model file; comparison campaigns favour the later models |
| AI fleet operator over twelve 90-day campaigns (Qwen 4 35B) | [The AI operator](ai_operator.md#twelve-90-day-campaigns) | Two avoidable restriction violations; acceptance criteria not met |
| AI fleet operator over three 90-day campaigns with procedure-covered events (Muse Glimmer 1.5 30B) | [The AI operator](ai_operator.md#three-90-day-campaigns-with-the-selected-model) | Every criterion that applies met on 3 of 3; three of six seeds, no withheld events, and an operator configuration that differs from the twelve campaigns of Qwen 4 35B |
| AI fleet operator in a breakup, and in a failure combined with a breakup (Muse Glimmer 1.5 30B) | [The AI operator](ai_operator.md#a-breakup-near-the-fleet) | Eight short campaigns on selected seeds, with written procedures for both events |
| Coordinated SDA operator and fleet operator in a breakup (Muse Glimmer 1.5 30B in both roles) | [Coordinated AI operations](coordinated_operations.md) | Four 14-day campaigns on selected seeds, each executed once; orbit files follow a stated schedule |
| AI fleet operator with a scripted SDA operator in the same breakup scenario (Muse Glimmer 1.5 30B) | [The fleet operator role with a scripted SDA operator](coordinated_operations.md#the-fleet-operator-role-with-a-scripted-sda-operator) | All scored criteria satisfied on 3 of 4 campaigns; on one, a raise that the procedure did not call for. At one decision the same pages received a different answer than in the two-role campaign |
| Mission design, step 1: flight and propellant for a geostationary servicing mission | [Mission design](mission_design.md) | One sitting of one model on invented clients |

## In development

| Work | State |
|---|---|
| Coordinated breakup scenario: AI SDA operator with scripted fleet operator | Isolates the contribution and the errors of the SDA role. Evaluation pending |
| Orbit determination of fragments from simulated observations | Software in development, with its method fixed before its evaluation campaigns; no result shown. Relation to the separate MOSAIC study: [orbit determination and the SDA operational environment](orbit_determination.md) |
| Mission design, step 2: propulsion | Rules and acceptance criteria are fixed. No model has been evaluated |

## Envisioned

These items are objectives. None is implemented.

| Objective | Dependence |
|---|---|
| An AI operator that meets every acceptance criterion over the full set of 90-day campaigns | All six seeds of both event sets under one operator configuration, including re-phasing after a failure |
| A single daily board for 50 satellites | The exploratory campaigns presented each plane of 25 separately |
| Screening of the fleet's own satellites, including a failed satellite | A new flight dynamics tool; see [the failed satellite](fleet_of_50.md#the-failed-satellite) |
| Integrated evaluation from observation to decision | The two operator roles working from orbit files produced by orbit determination in place of the stated schedule. Neither the MOSAIC fragmentation study nor the coordinated campaigns establish it; see [what an integrated investigation has to establish](orbit_determination.md#what-an-integrated-investigation-has-to-establish) |
| Coordination of specialized mission engineering roles | The separation of roles, structured exchange and independent scoring of the coordinated investigation, applied to mission design disciplines |
| Mission design steps 3 to 6: power, attitude control, communications and the complete vehicle | Each step requires verified tools, written rules and a benchmark with criteria fixed in advance |
| A mission architecture environment that answers a request such as the design of a mission extension vehicle for a geostationary satellite | All of the mission design steps, and a method to keep every requirement traceable to a tool result |
| A language model of United States or European origin that meets the criteria on local hardware | Stated preference of the project; the models carried forward are recorded in [model selection](choosing_the_model.md) |

## Out of scope

AMARA is decision support in simulation. Command of a real spacecraft, use of real tracking data and any operational
deployment are outside the scope of the work reported here.
