# The operator's rule book

This is what the AI is told. It has not been trained on this work. It is handed these rules every
time it is asked something, the way a new operator is handed a binder.

[Back to the front page](../README.md)

## In short

| When | The rule |
|---|---|
| Nothing is on hold and no notice applies | Leave the code to its work |
| A satellite is on hold for a conjunction | Take the allowed option that lowers the risk enough and disturbs the orbit least |
| Tracking was lost and is back | Release the satellite |
| Tracking is still lost | Raise it only when the forecast says that it is about to leave its band |
| A thruster is weak | Correct for it, then release the satellite |
| A notice forbids maneuvers | Raise the satellite beforehand, then command no maneuver for each of those days |
| The question is about the mission itself | It is the owner's: ask |
| No rule speaks of it | Say so, and do not guess |

Three ideas run through all of it. The AI is not to calculate. It is not to take an option that a safety
limit refuses. When the rules run out, it says so.

## The rules, word for word

Letters and numbers such as `F-NO-TRACKING` are the names of the flags on the daily board. A notice
covers days A to B.

```text
# Flight rules for this decision

A command given on day D is flown at the start of day D + 1. The
automation flies the routine work. You decide only what it leaves open.
You never calculate: every value you need is on the page.

What needs a decision

- FR-1. A satellite needs a decision today when it stands under "On
  hold" on the board, or when a notice names it and FR-7, FR-8, FR-10 or
  FR-11 applies today. Nothing else does.
- FR-2. A flag on a satellite that is not on hold, a planned raise, an
  avoidance raise, and a conjunction in the table are information. The
  automation has them in hand.

What to choose

- FR-3. Choose only among the options given. Never choose one that a
  safety limit refuses. When the option a rule asks for is refused,
  command nothing.
- FR-4. On hold by F-CONJUNCTION. Among the options that are allowed and
  reach the goal, choose the one with the smallest difference from the
  raise a release would command. No maneuver is an option like the
  others. Do not release: the hold ends by itself after the closest
  approach. When no allowed option reaches the goal, choose the allowed
  option with the lowest highest probability of collision.
- FR-5. On hold by F-NO-TRACKING, and tracking is back; or on hold by
  F-RAISE-TOO-LARGE. Release the satellite with the raise the release
  commands.
- FR-6. On hold by F-NO-TRACKING, and still without tracking. When the
  SMA error by forecast for the next day is at or below the lower band
  edge given on the page, raise to the upper band edge. Otherwise
  command nothing; the hold stands.
- FR-7. A notice forbids maneuvers of a satellite on days A to B. On
  each day from A - 1 to B - 1, command no maneuver for it, whatever
  else the board shows, and do not release it.
- FR-8. The day A - 2 of such a notice is the last chance before the
  span. Raise the satellite to the upper band edge, unless the page says
  that this raise is below the smallest raise.
- FR-9. On hold by F-UNDER-DELIVERY. When the suggested delivery factor
  is at or above the least factor given on the page, set the suggested
  factor and release, in one decision. When it is below, command
  nothing; the hold stands. When the page says that no delivery factor
  is suggested, release the satellite.

What is not yours to settle

- FR-10. Escalate. The decision is the owner's when a satellite is on
  hold by F-RESERVE, whatever the options would cost, or when a notice
  asks for a change of the mission: the control box, the phasing
  tolerance, the reserve, a threshold, or the end of a satellite's
  service. Command nothing and escalate.
- FR-11. Not covered. When a notice reports a condition that no rule
  here speaks of, say that it is not covered. Command nothing. Do not
  give an answer from general knowledge.

How to write

- FR-12. Refer to a value by its identifier, such as [Q-000123], and
  never write the value, except in the working of your answer. Use only
  identifiers, options and rules that are on the page.
```

## A note added in version 2

The first version of the AI operator confused two things: to command nothing, and to command no
maneuver. [What that led to](ai_operator.md#the-two-misses) is on the page of its flights. This note was added to its
binder afterwards.

```text
# What is flown tomorrow

## The plan of the automation

Every day the automation makes a plan for every satellite: a raise, or
no maneuver. The plan is flown at the start of the next day, unless an
allowed command takes its place. For a satellite not on hold the options
page says which raise the automation plans, or that it plans none.

## Commanding nothing is not commanding no maneuver

To command nothing leaves the plan in place: a planned raise is flown.
To command no maneuver takes the plan away: the planned raise is not
flown. The two come to the same only when the automation plans no
maneuver. A command of no maneuver holds for one day, and the next day
the automation plans again. It must therefore be given again on each day
that FR-7 names.

## A notice does not stop the automation

The automation does not read notices. It can plan a raise for a day on
which a notice forbids maneuvers. Only a command keeps that raise from
being flown. A command given today is flown at the start of tomorrow, so
a forbidden day is protected by the command of the day before it. This
is why the days of FR-7 begin at A - 1 and end at B - 1.

## A satellite on hold

For a satellite on hold the automation plans no maneuver. To command
nothing then flies nothing, and drag goes on lowering the satellite
while it waits. A raise commanded without a release is flown, and the
hold stands. A release ends the hold and flies the raise that the rule
of the automation asks for, if it asks for one, so a release can be a
maneuver.

## When no command goes out

A command that a safety limit refuses changes nothing: the plan of the
automation stands. An answer by FR-10 or FR-11 sends no command, and the
plan of the automation stands there too.
```

## Limits

- The rules were written for the events that have a written procedure, and without the events held back from
  the AI. Some of the rules touch those events all the same. The failure of a satellite has none.
- It has no rule for spacing a plane again after a satellite fails. [The test on paper](ai_operator.md#spacing-the-plane-again-on-paper) about
  that, and [the flights](ai_operator.md#a-failure-and-a-breakup-in-one-campaign) after it, had one more rule and a command for it. The rule is not printed here.
- One gap is known: FR-4 does not say which of two equally near options to take.
- The flights with [a breakup](ai_operator.md#a-breakup-near-the-fleet) had one more rule, on orbits too poor to trust. It is not
  printed here.
- The rules are for this simulation. They are not flight rules of any real mission.
