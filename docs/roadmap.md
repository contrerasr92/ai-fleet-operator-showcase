# Roadmap

Previous: [System architecture](architecture.md) | [Overview](../README.md) | Next: [Glossary](glossary.md)

## Purpose

This document separates what AMARA has implemented and evaluated from what is in progress and what is an objective. An
entry under "Implemented" has recorded results in this repository. An entry under "In progress" has software or criteria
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
| AI fleet operator in a breakup, and in a failure combined with a breakup (Muse Glimmer 1.5 30B) | [The AI operator](ai_operator.md#a-breakup-near-the-fleet) | Eight short campaigns on selected seeds, with written procedures for both events |
| SDA operator and fleet operator together in a breakup (Muse Glimmer 1.5 30B in both roles) | [The AI operator](ai_operator.md#the-two-operator-scenario) | Four 14-day campaigns on selected seeds; orbit files follow a stated schedule |
| Mission design, step 1: flight and propellant for a geostationary servicing mission | [Mission design](mission_design.md) | One sitting of one model on invented clients |

## In progress

| Work | State |
|---|---|
| Two-operator breakup scenario, one role at a time | The model in one role with the scripted reference operator in the other. No result is shown |
| Mission design, step 2: propulsion | Rules and acceptance criteria are fixed. No model has been evaluated |

## Envisioned

These items are objectives. None is implemented.

| Objective | Dependence |
|---|---|
| An AI operator that meets every acceptance criterion over the 90-day campaigns | A model and procedures that eliminate the restriction violations recorded so far |
| A single daily board for 50 satellites | The practice campaigns presented each plane of 25 separately |
| Screening of the fleet's own satellites, including a failed satellite | A new flight dynamics tool; see [the failed satellite](fleet_of_50.md#the-failed-satellite) |
| Orbit files produced by orbit determination on simulated observations | Replaces the stated schedule of the two-operator scenario |
| Mission design steps 3 to 6: power, attitude control, communications and the complete vehicle | Each step requires verified tools, written rules and a benchmark with criteria fixed in advance |
| A mission architecture environment that answers a request such as the design of a mission extension vehicle for a geostationary satellite | All of the mission design steps, and a method to keep every requirement traceable to a tool result |
| A language model of United States or European origin that meets the criteria on local hardware | Stated preference of the project; the models carried forward are recorded in [model selection](choosing_the_model.md) |

## Out of scope

AMARA is decision support in simulation. Command of a real spacecraft, use of real tracking data and any operational
deployment are outside the scope of the work reported here.
