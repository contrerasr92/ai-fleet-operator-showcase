# AMARA

**Autonomous Mission Architecture and Reasoning Agents.** AMARA is an AI system for aerospace missions. It runs on one desktop
computer, with no cloud service. Its first role is fleet operator, and most of this page is about that role. Its second, mission
design, has begun.

"Autonomous" means that it acts alone in simulation only. It supports a person's decision, and it commands no real satellite.

Code can fly six satellites, and the same code can fly 50. What it cannot do is read an
instruction, or deal with an event it was not written for. That part goes to an operator, and it
grows with the fleet.

This study asks one question. Can an AI take that seat? The AI is a language model small enough to run on a
desktop computer, with no cloud service.

**The answer so far.** In part. The chosen model passed two short, hard tests: a breakup near the fleet, and a lost satellite
with a breakup. Over twelve campaigns of 90 days a quicker model did well and did not pass: twice it let a satellite burn on a
day when that was forbidden. The chosen model has not flown those twelve.

The page follows the study in order: the problem, the seat, the AI, its tests, a second role, and what comes after. Each part links to a
page with the detail.

## A fleet grows, and so does the operator's load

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

More: [a fleet of 50 on two orbital planes](docs/fleet_of_50.md).

## The operator's seat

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

Everything else is done by code, at 6 satellites or at 50. It:

- works out each orbit from tracking, and the drag from how fast the orbits decay;
- forecasts 7 days ahead;
- sizes and flies the raises that hold altitude and spacing;
- screens for conjunctions with other objects, and changes a raise to avoid one;
- keeps the propellant budget, with a reserve for disposal;
- checks what each maneuver delivered;
- refuses any command that breaks one of seven safety limits, whoever gives it.

Code stops at the edge of what it was written for. It then holds the satellite, raises a flag and
waits. It does not read notices at all, so it burns on days when it was told not to.

More: [the tools and the automation](docs/automation.md), and [the events that code cannot handle](docs/events.md).

## The AI takes the seat

The AI gets the same board, the same commands and the same safety limits as a person would. It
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
commands no real satellite.

More: [the rule book](docs/rule_book.md), which is what the AI is told, word for word.

## Choosing the AI

Nine language models were tried, all small enough to run on one desktop. Each first sat the practice questions of
a written exam on reading the board and following the rules, and four sat the exam itself. Seven went on to fly.

- **Those that fit the graphics card fall short.** They miss satellites or pick a dangerous option.
- **Those that judge well do not fit it.** They run partly from ordinary memory, which is slower.
- **Muse Glimmer 1.5 30B is chosen.** It is slow, and it is the only one whose two test flights missed nothing
  but the spacing of the plane after a failure, which no model had a command for.
- **Qwen 4 35B is kept as the quick one.** It flew the first test below.

More: [the exam](docs/exam.md) with a practice question and the pass marks, and [choosing the model](docs/choosing_the_model.md)
with every model, its result, its maker and its licence.

## The tests

Each test is flown in simulation with six satellites, and judged against limits fixed beforehand.

### Test 1: twelve campaigns of 90 days

![Two rows of six flights; in the campaign with written rules the first seed has a forbidden burn on day 36, in the campaign of events held back the sixth has one on day 40, and the other ten have none](figures/operator_flights.png)

*Twelve flights of six satellites, 90 days each, flown once. The model is Qwen 4 35B on a desktop
computer.*

- **It let no conjunction through.** On all twelve flights none passed at or above the mitigation
  threshold.
- **It matched careful answers.** On five of the six flights with written rules it scored the same as the written
  answers on every mark.
- **It let a satellite burn on a forbidden day twice.** The limit is none, so **it did not pass**. Once it gave the right reason
  and took the wrong option, which is a habit and not an accident. Once it counted a day wrong.
- **A second version has not passed either.** On paper it did little better.

More: [the flights and both mistakes](docs/ai_operator.md).

### Test 2: a breakup near the fleet

![Four flights of twelve days: after the breakup on day 5 the AI asks for tracking on days 6 and 7, on day 6 only in the last flight, and raises a satellite on day 8 or 9 in three of the four; every other day is empty](figures/operator_breakup.png)

*What Muse Glimmer commanded on each day of four flights of twelve days.*

Pieces of a broken-up rocket body cross the plane. At first two of the orbits are too poor to say how close they pass. The AI held still
and asked for more tracking on every day that needed it. When other pieces came on good orbits, it moved the satellite in their way. **It
passed on all four flights.** It is a short case, one story told four times, with a written rule for it.

More: [the breakup, and what it does not show](docs/ai_operator.md#a-breakup-near-the-fleet).

### Test 3: a lost satellite and a breakup in one campaign

![Four flights of 60 days: the plan to space the plane again is chosen on the day the satellite is lost, day 8 or day 13; tracking is asked for on three or four days soon after the breakup and once more later; a satellite is moved out of the way three times in each flight; two or three spans in which maneuvers are forbidden](figures/operator_campaign_l.png)

*What Muse Glimmer decided in four flights of 60 days. The moves that code sends are left out.*

One satellite is lost, the others move to close the gap, and a rocket body breaks up. The AI saw the loss on the first day and chose to space the plane
again. It asked for tracking of a piece that looked harmless, found that it was dangerous, and moved the satellite away. It
kept every instruction not to maneuver. **It passed on all four flights.**

The seeds were picked because they show the case, and it had written rules for both events. It also made one slip that
no mark catches.

More: [the marks and the limits of this test](docs/ai_operator.md#a-failure-and-a-breakup-in-one-campaign).

### Practice: 50 satellites

Both models have flown the 50 once, for practice: two planes of 25, flown one after the other. Muse Glimmer met every limit, with the same
results as the written answers. Qwen 4 let one satellite burn on a forbidden day and met the rest. The largest board held 25 satellites, not
50.

More: [the AI at 50](docs/fleet_of_50.md#the-ai-at-50).

## A second role: mission design

AMARA has begun a second job: judging the design of a servicing mission, with checked tools doing every calculation. On
the first step, flight and fuel, it sat a written exam once and met every limit. It judged 50 questions and 3 whole clients
without inventing a number. That is a first step, not a designed spacecraft.

More: [mission design](docs/mission_design.md).

## What comes after: two seats

In the tests above the AI was handed the list of pieces after a breakup. In a real breakup somebody has to make that list, and
it gets better by the hour. So the test that follows is a breakup told as a timeline, with two operators.

| Seat | What it does |
|---|---|
| Space domain awareness operator | Sees the breakup. Publishes an orbit file of the pieces every 6 hours, and says how uncertain each orbit is. Decides which pieces get more tracking |
| Fleet operator | Reads each file. Runs the conjunction assessment with the project's own tool, asks for tracking, and commands avoidance maneuvers |

The same AI is to sit in both seats, with no shared memory. The two never talk: an orbit file goes one way, and a request for
tracking comes back. The case is 14 days with six satellites and 20 large pieces, some aimed to pass within 20 m.

- **What exists.** The pieces, the orbit files and the fleet's side are built, and have flown without an AI on trial flights.
  With careful written answers every pass that can be judged in time is avoided. Some passes cannot be judged in time by anyone.
- **What does not.** The AI's pages for either seat. No AI has flown it, and no result is shown.
- **The order.** The AI takes the fleet operator's seat first, then the other seat, then both. A test on paper comes before each
  flight.
- **What it does not examine.** No sensor is simulated. How many pieces are counted and how good their orbits are follow a
  stated schedule. The objects are invented, in a private simulation.

Also in hand: one board of 50, where the AI reads both planes on one page. No model has read such a board so far.

As everywhere in this study, the AI supports a decision and commands no real satellite.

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

## The detail

| Page | What is in it |
|---|---|
| [The AI operator](docs/ai_operator.md) | Every test the AI has flown, with its marks, its mistakes and its limits |
| [Choosing the model](docs/choosing_the_model.md) | Nine models compared: practice, exam and test flights |
| [The exam](docs/exam.md) | What is asked, one practice question, the pass marks |
| [The operator's rule book](docs/rule_book.md) | What the AI is told, word for word |
| [Mission design](docs/mission_design.md) | The AI's second role: the first exam, what it showed and what it did not |
| [A fleet of 50 on two orbital planes](docs/fleet_of_50.md) | What code absorbs and what reaches the operator at 50 satellites, and the AI on two planes of 25 |
| [Events, operators and the scoreboard](docs/events.md) | The events that code cannot handle, the commands and safety limits, the scoreboard and the pass marks |
| [Conjunction assessment and collision avoidance](docs/conjunctions.md) | The catalogue of other objects, the probability of collision, and how a raise is changed to avoid one |
| [The tools and the automation](docs/automation.md) | Tracking, the seven tools, the daily procedure and the daily board |
| [The fleet simulator](docs/simulator.md) | The six-satellite mission in numbers, the force model and its verification |
| [Notice](NOTICE.md) | What this repository contains, rights, references |
