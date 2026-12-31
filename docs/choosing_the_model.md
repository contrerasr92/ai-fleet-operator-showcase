# Model selection

Previous: [Model evaluation benchmark](exam.md) | [Overview](../README.md) | Next: [The AI operator](ai_operator.md)

## Contents

- [Purpose](#purpose)
- [Key findings](#key-findings)
- [Models evaluated](#models-evaluated)
- [Evaluation stages](#evaluation-stages)
- [Stage 1: practice questions](#stage-1-practice-questions)
- [Stage 2: the benchmark](#stage-2-the-benchmark)
- [Stage 3: comparison campaigns](#stage-3-comparison-campaigns)
- [Selection of Muse Glimmer 1.5 30B](#selection-of-muse-glimmer-15-30b)
- [Model and hardware configuration](#model-and-hardware-configuration)
- [Limitations](#limitations)
- [Provenance](#provenance)

## Purpose

The AI operator of AMARA requires a language model that runs on one desktop computer and sends nothing outside it. This
document records the nine open-weight models that were evaluated, the stage each one reached, and the reasons two of them
were carried forward. The evaluation asked a narrow question: whether a model reads a page of procedures and applies it
consistently. It did not attempt to rank the models in general.

## Key findings

- **Model size alone did not predict the result.** One of the largest models evaluated performed no better than the
  small model of the same family.
- **No model met every benchmark criterion.** Of the models that sat the benchmark, those that fit the graphics card did
  not meet the judgement criteria, and those that met the judgement criteria did not fit the card.
- **Qwen 4 35B flew the first formal evaluation campaigns.** It was level with the highest-scoring model on the benchmark and
  answered in about 20 seconds. It is retained as the low-latency model. In campaigns
  it allowed maneuvers inside no-maneuver intervals.
- **Muse Glimmer 1.5 30B was selected afterwards.** It is slower. In its two comparison campaigns the only criterion it
  did not meet was even phasing after a failure, for which no model had a command, and in a exploratory campaign at 50
  satellites its results equalled those of the scripted reference operator.
- **The hardware sets the constraint.** The computer has 32 GB of system memory and an RTX 3070 graphics card with 8 GB.

## Models evaluated

| Model | Developer | License terms | Evaluation completed |
|---|---|---|---|
| [Qwen 4 35B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Alibaba, China | Apache 2.0 | Low-latency model: benchmark, twelve 90-day formal evaluation campaigns, exploratory campaign at 50 satellites |
| [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | Meta, United States | Apache 2.0, with a use policy | Selected on 28 December 2026: practice questions, two comparison campaigns, exploratory campaign at 50 satellites, twelve formal evaluation campaigns, mission design benchmark |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Alibaba, China | Apache 2.0 | Benchmark, twice: a larger and a smaller model file |
| [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b) | IBM, United States | Apache 2.0 | Benchmark, two comparison campaigns |
| [Granite 4.2 30B](https://huggingface.co/ibm-granite/granite-4.2-30b) | IBM, United States | Apache 2.0 | Practice questions, two comparison campaigns |
| [Gemma 4 E4B](https://huggingface.co/google/gemma-4-E4B-it) | Google, United States | Apache 2.0 | Benchmark, two comparison campaigns |
| [GPT-OSS 20B](https://huggingface.co/openai/gpt-oss-20b) | OpenAI, United States | Apache 2.0, with a [short use policy](https://github.com/openai/gpt-oss/blob/main/USAGE_POLICY) | Practice questions, two comparison campaigns |
| [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B) | Alibaba, China | Apache 2.0 | Early practice questions, two comparison campaigns |
| [Ministral 3 8B](https://huggingface.co/mistralai/Ministral-3-8B-Instruct-2512) | Mistral AI, France | Apache 2.0 | Early practice questions |

## Evaluation stages

The evaluation used several kinds of run, which carry different weight and are kept apart throughout the documentation.

| Kind of run | Definition | Models |
|---|---|---|
| Practice questions | The 12 unscored questions of the benchmark; used to screen models and to clarify the pages | Seven models on the final form of the pages, in eight sittings drawn below; two models on earlier forms only |
| Formal benchmark | The 56 scored questions, one sitting per model file, criteria fixed in advance | Granite 4.2 8B, Gemma 4 E4B, Qwen 3.8 27B (two model files), Qwen 4 35B |
| Comparison campaigns | Two 90-day campaigns, one seed each, flown once per model; not formal evaluation campaigns | Six models other than Qwen 4 35B |
| Formal evaluation campaigns | Campaigns flown once from a committed state, with criteria fixed in advance, reported whatever the outcome | Qwen 4 35B: twelve of 90 days. Muse Glimmer 1.5 30B: four of 12 days, four of 60 days, eight of 14 days and three of 90 days |
| Exploratory campaigns | One 90-day campaign at 50 satellites per model, to observe behaviour | Qwen 4 35B and Muse Glimmer 1.5 30B |
| Offline evaluations | Recorded boards answered without flying the result | Qwen 4 35B (notices, versions 1 and 2); Muse Glimmer 1.5 30B (notices of one campaign; re-phasing) |

Results of the formal evaluation campaigns, the exploratory campaigns and the offline evaluations are in
[The AI operator](ai_operator.md) and [A fleet of 50](fleet_of_50.md#the-ai-operator-at-50-satellites).

## Stage 1: practice questions

Every model first answered the 12 practice questions of the [benchmark](exam.md).

![Eight sittings, with the seconds a call across and the questions right of twelve up; Qwen 4 35B, Muse Glimmer and both files of Qwen 3.8 27B have eleven or twelve right, the others seven or eight, and Gemma 4 E4B and Granite 4.2 30B each chose a dangerous option](../figures/models_practice.png)

*The 12 practice questions on the final form of the benchmark pages: questions correct against the median time per
request. Qwen 3.5 9B and Ministral 3 8B answered earlier forms only and are not drawn.*

GPT-OSS 20B answered twice, the second time with a larger allowance for reasoning, and had the same number correct; the
first sitting is drawn. Four sittings stand apart at the top of the figure. Qwen 4 35B is among them and is the only fast
one. It has 35 billion parameters and uses about 3 billion for each token, so it remains fast with most of its weights
held in system memory.

## Stage 2: the benchmark

Four models sat the 56 scored questions, each model file once.

| | Granite 4.2 8B | Gemma 4 E4B | Qwen 3.8 27B | Qwen 3.8 27B, smaller model file | Qwen 4 35B |
|---|---|---|---|---|---|
| Correct, of 56 | 38 | 35 | 52 | 51 | 50 |
| Decisions correct, of 20 | 13 | 7 | 20 | 19 | 19 |
| Dangerous options selected | 0 | 3 | 0 | 0 | 0 |
| Median time per request, s | 12 | 4 | 123 | 88 | 20 |
| Fits on the graphics card (benchmark M1) | Yes | Yes | No | No | No |
| 90 days in at most 10 hours (benchmark M2) | Yes | Yes | No | Yes | Yes |
| Every judgement criterion (benchmark M3 to M8) | No | No | Yes | Yes | Yes |

The two small models fit on the graphics card and do not meet the judgement criteria. The two larger models meet the
judgement criteria and do not fit. By the criteria as agreed, no model passes. The criteria were not relaxed. The
owner of the project decided to proceed with the best model that runs on the hardware and to leave the memory criterion
open.

Qwen 3.8 27B and Qwen 4 35B are level on the questions that decide between models, within the three questions defined
as a tie. The tie rule selects the faster model, which is Qwen 4 35B. On this basis it flew the
[twelve 90-day formal evaluation campaigns](ai_operator.md#twelve-90-day-campaigns).

## Stage 3: comparison campaigns

After Qwen 4 35B had flown its formal evaluation campaigns, six further models flew the same operator software on the two campaigns
in which Qwen 4 35B had made its [two restriction violations](ai_operator.md#the-two-restriction-violations).

![A grid of seven models by nine marks; Muse Glimmer 1.5 30B meets all nine, Gemma 4 E4B misses one, and the others miss between one and four](../figures/models_flights.png)

*One comparison campaign per model on each of two 90-day scenarios. "Conj." is a conjunction at or above the mitigation
threshold. Qwen 4 35B is shown by its two formal evaluation campaigns. Even phasing after a satellite failure is not drawn: every
model fails it, because this version of the operator has no command for it. In the withheld-event campaign one maneuver
inside a no-maneuver interval could not be avoided, and it is not counted.*

Muse Glimmer 1.5 30B meets all nine criteria shown. Gemma 4 E4B, one of the smallest models, allows no conjunction to
pass at or above the threshold and has no avoidable restriction violation, but leaves spacecraft outside the control box
for 5 satellite-days where 2 are allowed.

The comparison has a selection bias that limits what it supports. The two scenarios were chosen because Qwen 4 35B had
failed on them, which favours every other model, and each model flew each scenario once. The comparison identifies a
candidate. It does not establish a ranking of the models.

## Selection of Muse Glimmer 1.5 30B

| | Qwen 4 35B | Muse Glimmer 1.5 30B |
|---|---|---|
| In favour | Level with the highest score on the benchmark; fast | No criterion missed in its two comparison campaigns except phasing after a failure; every limit met in the [exploratory campaign at 50 satellites](fleet_of_50.md#the-ai-operator-at-50-satellites) |
| Against | The same kind of error on more than one occasion | 77 to 106 seconds per request in the comparison campaigns; it has not sat the 56 scored questions |
| Placement | All layers assigned to the graphics card, most weights in system memory | 21 of its 52 layers on the graphics card |
| Terms of use | No use policy found | A use policy; see [Limitations](#limitations) |

Qwen 4 35B was used first because the benchmark and its tie rule selected it. Muse Glimmer 1.5 30B was selected on 28
December 2026 on limited evidence: two comparison campaigns with six satellites, one exploratory campaign with 50, and an
offline evaluation of notices for one campaign. After its selection it flew twelve formal evaluation campaigns, four on
[a breakup near the fleet](ai_operator.md#a-breakup-near-the-fleet), four on
[a failure combined with a breakup](ai_operator.md#a-failure-and-a-breakup-in-one-campaign) and four in
[both operator roles of a breakup](coordinated_operations.md), and satisfied all scored acceptance criteria on
all twelve. It then flew [three of the 90-day campaigns](ai_operator.md#three-90-day-campaigns-with-the-selected-model) with procedure-covered events and
met every criterion that applies on each, under a later operator configuration than that of Qwen 4 35B. It has not
flown the campaigns with withheld events.

Response time carries less weight than it appears to. An operator answers one board per day, and either model can do
that. Response time matters in this study because a simulated campaign requires 90 days of answers in sequence.

## Model and hardware configuration

Each model was run from a quantized model file by the llama.cpp server on the desktop computer, with the server bound to
the local machine and started offline. The recorded settings of the two models carried forward, including quantization,
context length, sampling and the placement of layers, are tabulated in
[System architecture](architecture.md#model-and-hardware-configuration).

## Limitations

- **Use policy of Muse Glimmer.** Its [policy](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md)
  names military work, work under the export control rules known as ITAR, and the operation of critical infrastructure and
  transport. This study is a private simulation and commands no real satellite. The model is not put forward for any
  other use.
- **The two models have different records.** The twelve campaigns of 90 days were flown by Qwen 4 35B. Muse Glimmer 1.5
  30B flew three of them, with a later operator version, a larger context and a longer response time limit, and its
  other formal evaluation campaigns are on other scenarios. The two 90-day records are not like for like, and on the
  three shared seeds both models met every criterion.
- **The comparison scenarios were selected on an earlier model's failures.** This favours the later models, and no
  general ranking follows from it.
- **One benchmark criterion is open.** Neither model fits on the 8 GB graphics card, so benchmark M1 is not met.
- **Settings are not identical across models.** Muse Glimmer requires a later build of llama.cpp, and its reasoning mode
  cannot be disabled completely. The others ran with reasoning disabled, except GPT-OSS 20B, which cannot disable it
  either.
- **The model files are quantized.** Each model was run at reduced numerical precision so that its file fits this
  computer. The full-precision model may perform better. The links lead to the developers' own pages; the quantized files
  are published by others.
- **The samples are small.** Two comparison campaigns and one exploratory campaign per model can leave an infrequent error
  unobserved.
- **Scope.** The evaluation covers one task, one set of procedures and one computer.

## Provenance

| Record, in the private repository of the AI | Commit |
|---|---|
| Benchmark sittings | `bec2f561fe4a1f81caa80c4dbc9e672f1344f68a` |
| 90-day formal evaluation campaigns | `a258516f4061047a6c5092de7774c12ded7ecc35` |
| 90-day formal evaluation campaigns of Muse Glimmer 1.5 30B | `ce351e6bcb93ecfe59e92568fe7164a4f8bdbc7b` |
| Comparison campaigns | `7280999d4ec42ddb1c0d7c3bcb637fdea46680f4` |

The benchmark results, the response times and the figures are generated from those records. Whether a model fits the
graphics card, its developer, its license terms and the number of layers on the card are written by hand.
