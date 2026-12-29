# AI Fleet Operator

Code can fly six satellites, and the same code can fly 50. What it cannot do is read an
instruction, or deal with an event it was not written for. That part goes to an operator, and it
grows with the fleet. This study asks whether an AI, a language model small enough to run on a
desktop computer with no cloud service, can take that seat.

**Where it stands, 29 December 2026.** The AI has taken the seat in simulation. It flew six
satellites through twelve campaigns of 90 days. It did well and did not pass: on two of the twelve
it let a satellite burn on a day when that was forbidden, and the limit is none. The model chosen since has passed
two other, shorter tests: a breakup near the fleet, and a lost satellite and a breakup in one campaign.

## 1. From 6 to 50 satellites

The study starts with six satellites on one sun-synchronous orbital plane near 550 km. The larger
fleet has 50: two planes of 25. Both are flown for 90 days by the same code.

![Bars for 6 and for 50 satellites: maneuvers flown by code and encounters grow about eight to nine times, the satellites that need an answer stay below one on a mean day, and reach 24 on the busiest day of a campaign with a satellite failure](figures/front_six_to_fifty.png)

*Number on a day for the whole fleet, median of six simulated campaigns.*

- **The routine grows, and code takes it.** At 50 satellites it flies 13.4 maneuvers on a mean
  day, against 1.4 at six, with nobody involved.
- **Most days ask little of the operator.** On about half of the days no satellite needs an
  answer. On the others it is one to three.
- **A bad day asks a lot.** When one satellite fails, the other 24 on its plane each need an
  answer on the same day. With six satellites the busiest day has 4.
  In one of the six campaigns a geomagnetic storm asks for 29 on one day.

So the operator of a large fleet has to read everything, every day, find that nothing is needed on
about half of the days, and be ready for the day when 24 satellites need an answer at once.

## 2. What the operator does

Once a day the operator reads one page, the daily board. It shows the state of each satellite, the
notices in plain words, and the flags the code has raised. The operator then gives a command for
a satellite, or leaves the code to its plan.

| What comes up | What the operator has to do |
|---|---|
| A notice: "No maneuvers on SAT-1 on days 34, 35 and 36: its payload is being calibrated." | Raise the satellite beforehand, then keep it from burning on those days |
| A satellite with no tracking | Decide from the forecast whether it needs a raise, and release it when tracking is back |
| A thruster that delivers less than commanded | Correct for it, and release the satellite |
| A conjunction too close in time for the code to act on alone | Choose a maneuver that lowers the probability of collision |
| A satellite failure | Space the rest of the plane evenly again |

## 3. What code already does

No AI is needed for any of this, at 6 satellites or at 50:

- works out each orbit from tracking, and the drag from how fast the orbits decay;
- forecasts 7 days ahead;
- sizes and flies the raises that hold altitude and spacing;
- screens for conjunctions with other objects, and changes a raise to avoid one;
- keeps the propellant budget, with a reserve for disposal;
- checks what each maneuver delivered;
- refuses any command that breaks one of seven safety limits, whoever gives it.

Code stops at the edge of what it was written for. It then holds the satellite, raises a flag and
waits. It does not read notices at all, so it burns on days when it was told not to.

## 4. What the AI does

The AI takes the operator's seat: the same board, the same commands, the same safety limits. It
reads and chooses. Code calculates every number and checks every choice.

![One day in seven steps, in two columns: code plans the routine and writes the board, the operator reads it, code calculates what a command would do, the operator chooses, code checks the safety limits and flies the next day; a person is asked when the rules do not cover the case](figures/front_who_does_what.png)

*One simulated day. In the campaigns flown, a question to a person is logged and a safe default is
applied. Nobody sat behind the AI to answer it.*

| As the fleet grows | What the AI is there to do |
|---|---|
| More notices to read | Turn plain words into the right action on the right satellite. At 50 satellites, instructions are the largest cause of answers on ordinary days: 32 in 90 days |
| A board to read every day, often with nothing on it | Read it in full each day, and say when nothing is needed |
| Many satellites that need an answer at once | After a failure, see that a satellite is lost and choose to space the plane again. Code works out and flies the move |
| Cases the rules do not cover | Say so, and ask a person |

**Why not one more line of code?** That was tried. A rule that releases every held satellite
keeps the fleet in place, but it cannot read. In the six-satellite campaign of record it made
2 burns on days when maneuvers were forbidden, and let 1 conjunction pass at or above the
mitigation threshold. Careful written answers did neither.

**What the AI is not there to do:** calculate. No number that it writes is used. It cannot go around a safety limit, and it
commands no real satellite. What it is told is in [its rule book](docs/rule_book.md).

## 5. How the AI has done

![Two rows of six flights; in the campaign with written rules the first seed has a forbidden burn on day 36, in the campaign of events held back the sixth has one on day 40, and the other ten have none](figures/operator_flights.png)

*Twelve flights of six satellites, 90 days each, flown once. The model is Qwen 4 35B on a desktop
computer.*

- **It let no conjunction through.** On all twelve flights none passed at or above the mitigation
  threshold.
- **It matched careful answers.** On five of the six flights with written rules it scored the same as the written
  answers on every mark.
- **It let a satellite burn on a forbidden day twice.** Once it gave the right reason and took the wrong option, which is a
  habit and not an accident. Once it counted a day wrong.
- **A second version has not passed either.** On paper it did little better, and the slip it made there came back
  at 50 satellites.

[The AI operator](docs/ai_operator.md) shows the flights and both mistakes.

### A lost satellite and a breakup in one campaign

![Four flights of 60 days: the plan to space the plane again is chosen on the day the satellite is lost, day 8 or day 13; tracking is asked for on three or four days soon after the breakup and once more later; a satellite is moved out of the way three times in each flight; two or three spans in which maneuvers are forbidden](figures/operator_campaign_l.png)

*What Muse Glimmer 1.5 30B, the model chosen since, decided in four flights of 60 days with six satellites. The moves that code sends are left out.*

One satellite is lost, the others move to close the gap, and a rocket body breaks up. The AI saw the loss on the first day and chose to space the plane
again. It asked for tracking of a piece that looked harmless, found that it was dangerous, and moved the satellite away. It
kept every instruction not to maneuver. **It passed on all four flights.**

The seeds were picked because they show the case, and it had written rules for both events. It also made one slip that
no mark catches. [The page of the AI operator](docs/ai_operator.md#a-failure-and-a-breakup-in-one-campaign) has the marks and the limits.

### A breakup near the fleet

![Four flights of twelve days: after the breakup on day 5 the AI asks for tracking on days 6 and 7, on day 6 only in the last flight, and raises a satellite on day 8 or 9 in three of the four; every other day is empty](figures/operator_breakup.png)

*What Muse Glimmer commanded on each day of four flights of twelve days, its first flights of record.*

Pieces of a broken-up rocket body cross the plane. At first two of the orbits are too poor to say how close they pass. The AI held still
and asked for more tracking on every day that needed it. When other pieces came on good orbits, it moved the satellite in their way. **It
passed on all four flights.** It is a short case, one story told four times, with a written rule for it.
[The page of the AI operator](docs/ai_operator.md#a-breakup-near-the-fleet) says what it does not show.

## 6. Which AI

Nine language models were tried, all small enough to run on one desktop. Each first sat the practice questions of
[a written exam](docs/exam.md) on reading the board and following the rules, and four sat the exam itself. Seven went on to fly.

- **Those that fit the graphics card fall short.** They miss satellites or pick a dangerous option.
- **Those that judge well do not fit it.** They run partly from ordinary memory, which is slower.
- **Muse Glimmer 1.5 30B is chosen.** It is slow, and it is the only one whose two test flights missed nothing
  but the spacing of the plane after a failure, which no model had a command for. Its
  flights of record are the two tests above.
- **Qwen 4 35B is kept as the quick one.** It flew the twelve campaigns above.

[Choosing the model](docs/choosing_the_model.md) has every model, its result, its maker and its licence.

## 7. The AI at 50

Both have flown the 50 once, for practice: two planes of 25, flown one after the other. Muse Glimmer met every limit, with the same
results as the written answers. Qwen 4 let one satellite burn on a forbidden day and met the rest. The largest board held 25 satellites, not
50.
[The page of the fleet of 50](docs/fleet_of_50.md#the-ai-at-50) has the numbers.

## 8. Work in hand

- **One board of 50.** The AI reads both planes on one page and answers the whole day at once. No
  model has read such a board so far.

## What is not shown

- **The chosen model over 90 days, on record.** The twelve long flights are Qwen 4's.
- **An AI that passes the long campaigns.** Its [pass marks](docs/events.md#pass-marks-for-an-ai-operator) are fixed, and version 1 did not meet them. Version 2 did not meet the limits of its test on paper, so it has not flown the twelve campaigns.
- **The AI at 50 as a result.** One practice flight for each of two models shows how they behave. It does not show that
  the AI can run a fleet of 50.
- **How often real fleets have such events.** The answers at 50 satellites follow from events set as
  frequent for each satellite as at six.
- **A watch between the fleet's own satellites.** At 50, a failed satellite drifts past a working
  neighbour within 1 km in 5 of 6 campaigns, and
  [nothing looks for it](docs/fleet_of_50.md#the-failed-satellite).

## The six-satellite mission at a glance

| Quantity | Value | Kind |
|---|---|---|
| Satellites | 6 | accepted |
| Orbital planes | 1 | accepted |
| Target mean semi-major axis | 6,928.137 km | accepted |
| Inclination | 97.593 deg | calculated |
| Local time of the descending node | 10.5 h | sourced |
| Semi-major axis control box half-width | 50.0 m | assumption |
| Phasing tolerance | 0.5 deg | assumption |
| Mass at start of life | 110.0 kg | sourced |
| Thrust | 4.0 N | assumption |
| Propellant load | 9.31 kg | calculated |

## The detail

| Page | Content |
|---|---|
| [The AI operator](docs/ai_operator.md) | The twelve flights, the two mistakes, and version 2 |
| [Choosing the model](docs/choosing_the_model.md) | Nine models compared: practice, exam and test flights |
| [The exam](docs/exam.md) | What is asked, one practice question, the pass marks |
| [The operator's rule book](docs/rule_book.md) | What the AI is told, word for word |
| [The fleet simulator](docs/simulator.md) | The true-state simulator: force model, daily sequence, verification |
| [The tools and the automation](docs/automation.md) | The operator side: tracking, seven tools, the daily procedure, the record and the daily board, verification against the simulator |
| [Conjunction assessment and collision avoidance](docs/conjunctions.md) | A synthetic catalogue of other objects, the orbit fit and the probability of collision, avoidance by changing a raise, the commitment point past which a conjunction is flagged, the re-phasing planner, verification against the simulator |
| [Events, operators and the scoreboard](docs/events.md) | Events outside the scope of the automation, an operator's commands and the safety limits on them, three operators flown on six seeds, the scoreboard, the pass marks for an AI operator, verification |
| [A fleet of 50 on two orbital planes](docs/fleet_of_50.md) | A study beside the mission: what the automation absorbs and what reaches the operator in a day at 50 satellites, against six; a failed satellite that passes its neighbours; the AI on two planes of 25 |
| [Notice](NOTICE.md) | What this repository contains, rights, references |
