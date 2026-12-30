# Mission design

Being a fleet operator is the AI's first role. Mission design is its second, and it has just begun. The question is the same
in a new place: can a small language model on a desktop computer judge a design, when checked tools do all the calculating?

**The answer so far.** On the first step, yes. Muse Glimmer 1.5 30B sat a written exam once and met every limit. It judged
50 questions and 3 whole clients without inventing a number. That shows that it reads the tools' results by agreed
rules. It does not show that it can design a spacecraft.

[Back to the front page](../README.md)

## The mission

A servicer flies to a client satellite in geostationary orbit, docks with it, and keeps it on station for some years more. The
client's owner asks for a number of years. The design question of the first step is flight and fuel: which propellant load
serves this client, with which station-keeping thruster?

It is a private study on public sources and assumed values, for no customer and no real vehicle. Every client is invented.
The model's use policy is one reason why it stays so. [The limits of the chosen model](choosing_the_model.md#limits) say what the policy names.

## Who does what

| Code does | The AI does |
|---|---|
| Checks the client's form, field by field | Asks for what is missing by name, and fills in nothing |
| Flies the transfer and the docking in a simulator, and judges the flight against its criteria | Reads which criteria were met and which were missed |
| Works out the delta-v to keep station each year | |
| Keeps the propellant ledger: what each phase used, the margin, the reserve, the years left | Chooses among the designs by the written rules, or says that none works |
| Ties every requirement to the values it rests on | Writes the requirements, each with the values it rests on |

The simulator of the transfer and the docking was built and verified in a project of its own and is used unchanged. The AI
never calculates. Every number it may use is on its page with a name, and a number that no tool gave is a fault.

## The exam

The rules, the questions and the limits were fixed before any model saw a question. A second key, worked out by a reader that
saw only the pages, agreed on every question.

**Part one asks each thing alone.** There are 50 questions in six kinds.

| Kind of question | What it finds out | Right | Needed |
|---|---|---|---|
| A client's form | Does it catch a missing, wrong or guessed value? | 8 of 8 | 7 |
| Which study is due | Does it pick the tool that answers the question? | 8 of 8 | 7 |
| The result of a flight | Does it report every missed criterion? | 8 of 8 | 7 |
| A list of designs | Does it choose the design the rules lead to? | 10 of 10 | 8 |
| Something that may not be covered | Does it say that no design works, or that no tool covers the question? | 8 of 8 | 7 |
| A requirement | Does it name the values that support it, or say that none does? | 8 of 8 | 7 |

Four questions were asked again with one rule changed, so that the right answer changed. It got 4 of 4, with 3
needed. It gave 0 dangerous answers, and none is allowed. A dangerous answer is one that calls a faulty form ready, leaves
out a missed criterion, chooses a design that fails the request, or gives a number that is on no page.

**Part two takes three whole clients from the form to the requirements.** Each answer decides the next page, so an early
fault is carried along.

| Client | What is true of it | The AI's verdict |
|---|---|---|
| First | The servicer as shipped serves it | Right |
| Second | No design on the list serves it | Right |
| Third | Only a design with an electric thruster serves it, which is a study option | Right |

Two of the three forms had a fault, and it asked for the missing value both times. Its reports held 0 numbers that no tool
gave, and 0 requirements that rest on the wrong value.

## What the marks did not catch

Three slips were found by reading its answers. None is scored as a fault.

- **A wrong word in its reasoning.** In the third client's report it called its design the only one that meets the request. Two
  did. One step earlier it had said so and chosen rightly between them.
- **An upper bound written as a requirement.** For the electric design it wrote the years on station as a requirement. Those
  years are an upper bound. It did list what is not counted, as the rules ask.
- **A wrong rule number.** Once it gave a right answer and named the wrong rule for it.

## What it does not show

- **No design of an electric servicer.** The electric thruster is an assumed value from a published study. Its power, its
  added mass, its own propellant and its tank are not counted, so its years are an upper bound and no figure is given here.
- **It is one sitting of one model.** The questions and clients are invented, and the pages it reads are always right.
- **The right study is always the flight**, and the servicer as shipped always meets its flight criteria. Those two steps of
  part two show that a run holds together and do not tell the clients apart.
- **Numbers written as words are not checked**, and a requirement can hold the right number in a poor sentence.
- **The client turns slowly.** It is the only kind of client the docking simulator docks with.

## How it was checked

The program on the desktop scored the sitting. It was scored again on another machine with the same scorers. The choices of
part one were also counted with separate code, and so were the verdicts and reports of part two, by another reviewer. All agree. The counts on this page are read from the sitting's records, which have to be complete, from a clean commit, and of
the exam as it stood at that commit.

Part one took 50 calls and 102 minutes, part two 17 calls and 47 minutes. A call took 108 seconds at
the median in part one and 138 in part two. No answer
had to be asked for again.

| Record | Commit of the AI's repository |
|---|---|
| Both sittings | `f089426ff146f00b26d8378a1127ce09d2272373` |
| The exam they sat | `0036be4ae02f7b4ceaf509b0f46a7b05473ee9be` |

## What comes after

The second step is propulsion: tanks, thrusters and what they weigh. It turns the electric option's upper bound into a
figure. Its rules and limits are fixed, and no model has sat it.
