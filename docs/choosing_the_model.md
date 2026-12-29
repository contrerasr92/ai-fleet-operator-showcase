# Choosing the model

The AI operator needs a language model that runs on one desktop computer, with nothing sent
outside it. Nine were tried. The question was never which model is cleverest. It was which one
reads a page of rules and does what the page says, every time.

[Back to the front page](../README.md)

## Summary

- **A bigger model is not enough.** One of the largest tried did no better than its small sister.
- **None passes everything.** Of the models tried, those that fit the graphics card used here are not good enough,
  and those that are good enough do not fit.
- **Muse Glimmer 1.5 30B is chosen.** It is slow, and it is the only one whose two test flights missed nothing
  but the spacing of the plane after a failure, which no model had a command for. With 50 satellites it scored the same as the careful written answers.
- **Qwen 4 35B is kept as the quick one.** It flew the twelve flights of record. It judges as well as the best on the
  exam and answers in about 20 seconds, but it let satellites burn on forbidden days.
- **The computer sets the limit.** It is an ordinary desktop with 32 GB of memory and an RTX 3070
  graphics card with 8 GB.

## The models

| Model | Developer | Licence | How far it went |
|---|---|---|---|
| [Qwen 4 35B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Alibaba, China | Apache 2.0 | Kept as the quick model: exam, twelve flights of record, practice at 50 |
| [Muse Glimmer 1.5 30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | Meta, United States | Apache 2.0, with a use policy | Chosen, 28 December 2026: practice questions, two test flights, practice at 50 |
| [Qwen 3.8 27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Alibaba, China | Apache 2.0 | Exam, twice: a larger and a smaller file |
| [Granite 4.2 8B](https://huggingface.co/ibm-granite/granite-4.2-8b) | IBM, United States | Apache 2.0 | Exam, two test flights |
| [Granite 4.2 30B](https://huggingface.co/ibm-granite/granite-4.2-30b) | IBM, United States | Apache 2.0 | Practice questions, two test flights |
| [Gemma 4 E4B](https://huggingface.co/google/gemma-4-E4B-it) | Google, United States | Apache 2.0 | Exam, two test flights |
| [GPT-OSS 20B](https://huggingface.co/openai/gpt-oss-20b) | OpenAI, United States | Apache 2.0, with a [short use policy](https://github.com/openai/gpt-oss/blob/main/USAGE_POLICY) | Practice questions, two test flights |
| [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B) | Alibaba, China | Apache 2.0 | Early practice questions, two test flights |
| [Ministral 3 8B](https://huggingface.co/mistralai/Ministral-3-8B-Instruct-2512) | Mistral AI, France | Apache 2.0 | Early practice questions |

## Step 1: practice questions

Every model first sat the 12 practice questions of [the exam](exam.md). Up is better, left is faster.

![Eight sittings, with the seconds a call across and the questions right of twelve up; Qwen 4 35B, Muse Glimmer and both files of Qwen 3.8 27B have eleven or twelve right, the others seven or eight, and Gemma 4 E4B and Granite 4.2 30B each chose a dangerous option](../figures/models_practice.png)

*The 12 practice questions, on the form of the exam that counts. Qwen 3.5 9B and Ministral 3 8B sat
earlier forms only and are not drawn.*

GPT-OSS 20B sat twice, the second time with more room to
think, and had the same number right. The first is drawn.

Four sittings stand apart at the top. Qwen 4 35B is among them and is the only fast one. It has 35 billion
parameters and uses about 3 billion for each word, so it stays quick even with most of its weight
in the computer's ordinary memory.

## Step 2: the exam

Four models sat the 56 questions that count, each file once.

| | Granite 4.2 8B | Gemma 4 E4B | Qwen 3.8 27B | Qwen 3.8 27B, smaller file | Qwen 4 35B |
|---|---|---|---|---|---|
| Right, of 56 | 38 | 35 | 52 | 51 | 50 |
| Decisions right, of 20 | 13 | 7 | 20 | 19 | 19 |
| Dangerous options chosen | 0 | 3 | 0 | 0 | 0 |
| Seconds a call, median | 12 | 4 | 123 | 88 | 20 |
| Fits on the card (M1) | Yes | Yes | No | No | No |
| 90 days in one night (M2) | Yes | Yes | No | Yes | Yes |
| Every mark of judgement (M3 to M8) | No | No | Yes | Yes | Yes |

The two small models fit and fall short. The two larger ones judge well and do not fit. By the marks as
agreed, none passes. The marks were not lowered. The owner chose to build with the best that runs and
to keep the open mark open.

Qwen 3.8 27B and Qwen 4 35B are level on the questions that choose a model, within the three that count as a tie. The
rule for a tie takes the faster one, and that is Qwen 4 35B.

## Step 3: two test flights

An exam is not a flight. So six more models flew the same operator, on the two campaigns in which
Qwen 4 35B had [made its mistakes](ai_operator.md#the-two-misses).

![A grid of seven models by nine marks; Muse Glimmer 1.5 30B meets all nine, Gemma 4 E4B misses one, and the others miss between one and four](../figures/models_flights.png)

*One flight for each model on each of two campaigns of 90 days. "Conj." is a conjunction at or above the
mitigation threshold. Qwen 4 35B is shown by its two
flights of record. Even spacing after a satellite failure is not drawn: every model misses it, because
this version of the operator has no command for it. In the events held back one burn on a forbidden day could not be
avoided, and it is not counted.*

Muse Glimmer 1.5 30B meets all nine marks. Gemma 4 E4B is the surprise: one of the smallest, it lets no
conjunction through and has no forbidden burn that could be avoided, but leaves satellites outside the control box for
5 satellite-days where 2 are allowed.

This is one flight a model on each campaign. The two campaigns were picked because Qwen 4 35B failed there, which
favours every other model. It does not rank them.

## Why Muse Glimmer

| | Qwen 4 35B | Muse Glimmer 1.5 30B |
|---|---|---|
| For it | Level with the best on the exam, and fast | Nothing missed in its two test flights but the spacing after a failure, and every limit met [at 50 satellites](fleet_of_50.md#the-ai-at-50) |
| Against it | The same kind of slip, more than once | 77 to 106 seconds a call in flight; it has not sat the 56 questions |
| How it runs | Part on the card, the larger part in ordinary memory | 21 of its 52 layers on the card |
| Its terms | No use policy found | A use policy, below |

The choice rests on little: two test flights with six satellites, one practice flight with 50, and
the questions about notices for one campaign of six. After the choice it flew [a breakup near the
fleet](ai_operator.md#a-breakup-near-the-fleet), its first flights of record, and passed on all four. It then passed
[a harder campaign](ai_operator.md#a-failure-and-a-breakup-in-one-campaign), with a lost satellite and a breakup, on all four flights.

Speed matters less than it seems. A real operator answers one board a day, and either model can. It
matters here because a simulated campaign asks for 90 days of answers in a row.

## Limits

- **Muse Glimmer's use policy.** Its [policy](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md) names military work, work under the
  export control rules known as ITAR, and the operation of critical infrastructure and transport. This study is a private
  simulation and commands no real satellite. The model is not put forward for
  anything else.
- **The long flights of record are Qwen 4's.** What is shown for the twelve flights of 90 days holds for that model and not for the one
  chosen after them, whose flights of record last twelve days.
- **One mark is open.** Neither model fits on the 8 GB card, so M1 of the exam is not met.
- **Not every setting is equal.** Muse Glimmer needs a later build of the program that runs the models,
  llama.cpp, and its reasoning cannot be switched fully off. The others flew with theirs off, except GPT-OSS 20B,
  which cannot switch it off either.
- **The files are compressed copies.** Each model was run at reduced precision, which makes its file
  small enough for this computer. The full model may do better. The links lead to the developers'
  own pages; the compressed files come from others.
- **Two test flights and one practice flight are few.** A slip that comes once in many days could have stayed out of sight.
- **This is not a general ranking.** It is one task, one set of rules and one computer.

## Provenance

| Record, in the private repository of the AI | Commit |
|---|---|
| Sittings of the exam | `bec2f561fe4a1f81caa80c4dbc9e672f1344f68a` |
| Flights of record | `a258516f4061047a6c5092de7774c12ded7ecc35` |
| Test flights of the other models | `7280999d4ec42ddb1c0d7c3bcb637fdea46680f4` |

The numbers in the table of the exam, the times and the pictures are filled in from those records.
Which model fits, its developer, its licence and the layers on the card are written by hand.
