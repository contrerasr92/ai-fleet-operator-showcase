# Conjunction assessment and collision avoidance

Other objects pass the fleet. A catalogue provider sends a conjunction message about each
one, and the operator side has to answer three questions every day: how close does each object
pass, how likely is a collision, and does the raise it is about to command make that better
or worse? This page describes the synthetic catalogue the study flies against, the four tools
that answer those questions, what the automation does with the answers, and how each part was
checked against the simulator's true values. The operator side contains no language model.

Previous: [The tools and the automation](automation.md) | [Overview](../README.md) | Next: [Orbit determination and the SDA environment](orbit_determination.md)

## Summary

| Question | Result |
|---|---|
| Do the messages have the errors they state? | Over 1095 messages about 160 objects, the error of the estimated position divided by its stated standard deviation has a root mean square of 1.00 radial, 0.98 in-track and 0.98 cross-track, where one is exact. |
| How well does the operator side know where a satellite is at a closest approach? | At the last decision before each closest approach, up to one day ahead, the predicted position is off by 2.5 m radial, 139 m in-track and 0.5 m cross-track, root mean square. In-track, the error over the standard deviation the operator side states for it has a root mean square of 0.90, where one is exact. One to two days ahead the prediction is right only when no raise follows; see [what the criteria do not show](#what-the-met-criteria-do-not-show). |
| Is the probability of collision calculated correctly from its inputs? | The 482 recorded values at or above 1e-10 agree with an independent integration to a relative difference of 1.2e-06 at most. Tests compare the calculation with a closed form and with a Monte Carlo of the encounter. |
| Does the screening state each encounter as well as it says it does? | At the last decision, 96.9 per cent of the 160 true miss vectors lie inside the region that the stated covariance gives a probability of 95 per cent. The times of closest approach agree within 0.19 s. |
| What did the automation meet, and what did it do? | Of 160 objects, 76 reached a probability of collision of 1e-07 at some time, 13 reached 1e-05 and 6 the mitigation threshold. Inside an action window and before the commitment point, 3 conjunctions were at the threshold, and each was settled by an avoidance raise. 2 more reached the threshold past the commitment point: the automation commanded no maneuver, held the satellite and flagged the conjunction for the operator. One of them, OBJ-0048, passed with a screened probability of collision of 1.2e-03 and no maneuver, at a true miss distance of 120 m. Flags for a conjunction: 2. Satellite-days on hold: 2. |
| What did the avoidance cost? | Each satellite's total delta-v is within 0.02 m/s of its total in the quiet campaign. An avoidance raise is a raise of another size and a hold delays a raise; drag make-up needs the same sum. |
| Is the fleet still held, and did anything come close? | Of 540 satellite-days, 0 are outside the control box and 0 outside the phasing tolerance, by the true values. That count includes the 2 days that follow a hold for a conjunction, which the criterion does not judge. The smallest true miss distance of the campaign is 90 m, against a hard-body radius of 0.74 m for that object. |
| What is not shown? | What an operator does with a flagged conjunction: no operator answers a flag in this campaign, and a flagged conjunction passes with no maneuver. Operators that answer are described in [Events, operators and the scoreboard](events.md). Anything about a real catalogue, whose stated uncertainties are not exact. Whether an avoided conjunction needed avoiding. See [Limitations](#limitations). |

## The synthetic catalogue

The study has no real catalogue. It makes a test population: objects placed on purpose near
the fleet's phasing slots, so that a campaign of 90 days holds enough close passes to
exercise the screening and the avoidance. It is not a model of the debris environment, and
no rate on this page says anything about how often a real fleet at this altitude is
approached.

Each object is one encounter with one satellite. It is drawn as follows.

| Setting | Value |
|---|---|
| Objects for each satellite and day | 0.3, at times uniform over the campaign from day 2 |
| Where the object is at its epoch | Near the slot trajectory of the satellite it passes: the satellite's starting state flown with gravity, Sun and Moon only |
| Offset from the slot trajectory | Normal, with standard deviation 30 m radial, 1500 m in-track and 1500 m cross-track |
| Velocity | The slot trajectory's, turned about the radial direction by a crossing angle uniform between 20 and 180 degrees, to either side |
| Motion through the encounter | A straight line at constant velocity |

The satellite itself is not on its slot trajectory: it is wherever drag and its own raises
have taken it inside the control box, up to a few kilometres along the orbit from the slot.
How close an object really passes is therefore not decided when the catalogue is drawn. It
depends on what the operator side commands.

| Kind of object | Share | Radius | Stated standard deviation of its position: radial, in-track, cross-track |
|---|---|---|---|
| Rocket body | 15 per cent | 2.5 m | 5 + 3 L, 30 + 60 L^2, 5 + 2 L |
| Defunct satellite | 25 per cent | 1.5 m | 5 + 3 L, 30 + 60 L^2, 5 + 2 L |
| Large debris | 40 per cent | 0.5 m | 15 + 10 L, 100 + 300 L^2, 15 + 5 L |
| Small debris | 20 per cent | 0.1 m | 50 + 30 L, 500 + 1500 L^2, 50 + 20 L |

Standard deviations are in metres, with `L` the days from the message to the object's epoch.
All of these values are assumptions of the study, chosen to give a population with objects
that are well tracked and objects that are not.

## What the operator side is given

For each object, one conjunction message a day from 7 days before its epoch, issued at
the end of the day.

| In a message | Content |
|---|---|
| Object, kind, radius | An identifier, one of the four kinds, and the radius of the sphere that holds the object |
| Satellite | The satellite of the fleet it passes |
| Epoch | A time near the closest approach |
| Estimated state at the epoch | Position and velocity in the Geocentric Celestial Reference Frame. The position carries an error; the velocity does not |
| Stated standard deviations | Of the estimated position along the object's own radial, in-track and cross-track directions, by the table above |

The error of each message is drawn so that the messages about one object behave as a
sequence of best estimates: the error has the stated standard deviation of its day, and what
a later message takes away from the error is independent of what it leaves. The operator
side is given the messages and nothing else about the objects. The true state of every
object stays on the simulator's side, with the true state of every satellite, and is used
only to judge the results.

## The tools

| Tool | What it answers | Method |
|---|---|---|
| Ephemeris | Where is a satellite at a given time in the next days, in three dimensions, and how uncertain is that? | A batch least-squares fit of the six components of the state to the last 21,600 s of the day's tracking, after the day's last burn, then a numerical propagation with the estimated density factor, the booked mass and the burns commanded. The stated uncertainty counts the uncertain decay after the fit and over the arc of the fit |
| Conjunction screening | When does the object of a message pass the satellite, how far away, and what is the probability of collision? | Closest approach of two straight lines; the probability of collision by numerical integration in the plane perpendicular to the relative velocity |
| Collision avoidance planner | Which raise, of the sizes the automation may command, settles every conjunction it has to act on? | A search over raises in steps of 5 m, each one screened |
| Re-phasing planner | With a given set of satellites left in the orbital plane, where should each go and what does it cost to get there? | Evenly spaced slots in the same order, placed so that the largest shift of any satellite is as small as it can be; the cost of each shift by drifting at an offset in semi-major axis |

The automation uses the first three. The re-phasing planner takes satellites outside their
control boxes on purpose and is a tool for the operator.

### The probability of collision

No source was read for the method. It is derived from four assumptions: both objects move in
straight lines at constant velocity through the encounter; the errors of the two positions
are normal, have mean zero and are independent of each other; the velocities have no error;
and a collision is a distance at the closest approach below the hard-body radius `R`, the
satellite's circumscribing radius of 0.64 m plus the object's radius.

Under those assumptions an error along the relative velocity changes the time of the closest
approach and not its distance, so only the errors in the plane perpendicular to the relative
velocity count. The true miss vector is normal in that plane, with the screened miss vector
`m` as its mean and the sum of the two position covariances, projected onto the plane, as its
covariance `C`. The probability of collision is its density over the disc of radius `R`:

    Pc = integral over |p| < R of  exp(-(p - m)' C^-1 (p - m) / 2) / (2 pi sqrt(det C))  dp

The tool integrates this numerically, by quadrature along one principal axis of `C` and the
normal distribution function along the other. It makes no approximation for a small `R`.

A conjunction is **at the threshold** when its probability of collision is at or above the
mitigation threshold of 1e-04, or when the screened miss distance is below the hard-body
radius. After an avoidance maneuver the goal is a probability of collision at or below
3.2e-06.

## What the automation does with a conjunction

A raise of one metre moves a satellite by about 140 m along its orbit for each day that
follows. The raises the automation makes anyway, of tens of metres every two to three days,
therefore move a satellite by kilometres within a day. Two things follow. A routine raise
can create a conjunction that was not there, so every raise is screened before it is
commanded. And the automation can avoid a conjunction by changing the size of a raise, at no
cost in propellant beyond what drag make-up would have spent later.

After each day, once the raise rule has made its plan for a satellite:

1. Every message about the satellite is screened on the trajectory predicted with that plan.
2. The conjunctions the automation deals with are those in the **action window**: a closest
   approach no later than 1 day, the commitment lead time, plus one day after the time of the next
   burn. The others are watched.
3. A conjunction in the action window is **past its commitment point** when its closest
   approach is less than the commitment lead time after the next burn. Each conjunction is in
   the action window at two decisions: once before its commitment point, one to two days
   ahead, and once past it, on the day before the closest approach.
4. If no conjunction in the action window is at the threshold, the plan stands.
5. If one that is past its commitment point is at the threshold, the automation looks for no
   raise. It commands nothing, holds the satellite until the closest approach has passed, and
   raises a flag for each conjunction at the threshold. What is done about it is the
   operator's decision.
6. Otherwise the automation looks for an **avoidance raise** at the same time as the raise
   rule's: from the smallest raise it may command, 5 m, upwards in steps, as far as the
   raise rule itself may go and the disposal reserve allows. A raise is acceptable when no
   conjunction in the action window is at the threshold with it and each one that was is at
   or below the goal. It commands the acceptable raise nearest to the one the rule wanted.
7. With no acceptable raise it holds and flags as in step 5. A satellite that has messages
   and no orbit fit for the day is flagged as not screened.

The automation only raises, and only avoids before the commitment point. A conjunction that
reaches the threshold inside the last day, a satellite at the top of its control band, a
satellite already on hold, and two conjunctions that no one raise settles are outside what
it can do. Those are flagged for the operator. The messages state smaller uncertainties as
the closest approach nears, so a probability of collision often reaches the threshold only
inside the last day.

## The daily board with conjunctions

One daily board of the conjunction campaign, as written by the run. It shows both things the
automation does with a conjunction at the threshold.

For SAT-4 the raise the rule wanted would bring a defunct satellite, which passes a day and a
half later, to the threshold. Its commitment point is still ahead, so the automation commands
an avoidance raise of another size, which brings the probability of collision below the goal.

For SAT-3 the raise the rule wanted would bring a piece of large debris, which passes the next
morning, to the threshold. That conjunction is past its commitment point. The automation
looks for no other raise: it commands no maneuver, holds the satellite and flags the
conjunction. With no maneuver the probability of collision is far below the threshold, so
here the hold takes the conjunction away, and SAT-3 goes a day without the raise the rule
wanted. The other decisions of the day are the rule's own and stand.

```
DAILY BOARD, day 16, starting 853416069.18 s after J2000, TT [Q-010732]
Fleet density factor 1.552 +/- 0.027 [Q-010823]

             SMA error    Phasing   SMA err. +1 d   Propell.  Above res.       Hold         Decision      Raise    Delta-v  Each burn   Propell.
                     m        deg               m         kg         m/s                                      m        m/s          s          g
SAT-1     -5.2 +/- 0.7    -0.0219   -29.5 +/- 2.7     9.2997     132.253         no      no maneuver          -          -          -          -
SAT-2     -7.2 +/- 0.7    -0.0205    +7.7 +/- 2.7     8.3690     113.087         no            raise       38.7     0.0212       0.29       1.02
SAT-3    -18.4 +/- 0.7    -0.0093   -42.7 +/- 2.7     7.4380      93.749        yes      no maneuver          -          -          -          -
SAT-4     -9.0 +/- 0.7    -0.0204   +16.3 +/- 2.8     6.5069      74.243         no  avoidance raise       50.0     0.0274       0.37       1.30
SAT-5     +8.1 +/- 0.7    -0.0174   -17.8 +/- 2.8     5.5750      54.549         no      no maneuver          -          -          -          -
SAT-6     -4.3 +/- 0.7    -0.0201   -30.0 +/- 2.8     4.6446      34.715         no      no maneuver          -          -          -          -

Conjunctions
  Object                 Kind       Sat.  Closest approach  Miss dist.  Prob. of coll.  With rule plan  Action window  Commitment point
                                                 day h:min           m
  OBJ-0034        rocket body      SAT-4          17 05:22      1826.5         0.0e+00         0.0e+00  action window              past
  OBJ-0035       large debris      SAT-3          17 09:05      2234.0         1.1e-97         1.2e-04  action window              past
  OBJ-0036        rocket body      SAT-2          17 22:10      3565.7        2.1e-262               -  action window              past
  OBJ-0037  defunct satellite      SAT-4          18 09:17      2892.1         0.0e+00         0.0e+00  action window
  OBJ-0038  defunct satellite      SAT-4          18 10:23       239.2         1.8e-09         1.1e-04  action window
  OBJ-0039       large debris      SAT-2          19 00:00      2139.4         3.4e-06               -
  OBJ-0044  defunct satellite      SAT-4          21 13:26      6045.1         1.5e-07               -
  Messages: 15, of which not listed: 8 (outside the action window, and not screened or below 1.0e-07 [Q-000038])

Flags
  SAT-3  F-CONJUNCTION OBJ-0035 [Q-011083]: probability of collision 1.1e-97 [Q-011053]; with the raise the rule asked for 1.2e-04 [Q-011054]; mitigation threshold 1.0e-04 [Q-000017]; miss distance 2234.0 m [Q-011042]; hard-body radius 1.14 m [Q-011047]; past its commitment point yes [Q-011033]

Identifiers of the numbers above, in the same places
SAT-1         Q-010734   Q-010735        Q-010839   Q-010757    Q-010761   Q-010911         Q-010910          -          -          -          -
SAT-2         Q-010738   Q-010739        Q-011011   Q-010763    Q-010767   Q-011018         Q-011017   Q-011003   Q-011004   Q-011007   Q-011008
SAT-3         Q-010742   Q-010743        Q-010853   Q-010769    Q-010773   Q-011085         Q-011084          -          -          -          -
SAT-4         Q-010746   Q-010747        Q-011216   Q-010775    Q-010779   Q-011223         Q-011222   Q-011208   Q-011209   Q-011212   Q-011213
SAT-5         Q-010750   Q-010751        Q-010867   Q-010781    Q-010785   Q-011339         Q-011338          -          -          -          -
SAT-6         Q-010754   Q-010755        Q-010874   Q-010787    Q-010791   Q-011371         Q-011370          -          -          -          -
  OBJ-0034           Q-011093      SAT-4          Q-011108    Q-011109        Q-011120        Q-011121       Q-011099          Q-011100
  OBJ-0035           Q-011026      SAT-3          Q-011041    Q-011042        Q-011053        Q-011054       Q-011032          Q-011033
  OBJ-0036           Q-010919      SAT-2          Q-010934    Q-010935        Q-010946               -       Q-010925          Q-010926
  OBJ-0037           Q-011122      SAT-4          Q-011137    Q-011138        Q-011149        Q-011150       Q-011128          Q-011129
  OBJ-0038           Q-011151      SAT-4          Q-011166    Q-011167        Q-011178        Q-011179       Q-011157          Q-011158
  OBJ-0039           Q-010947      SAT-2          Q-010962    Q-010963        Q-010974               -       Q-010953          Q-010954
  OBJ-0044           Q-011180      SAT-4          Q-011195    Q-011196        Q-011207               -       Q-011186          Q-011187
```

A conjunction is listed when it is in the action window or its probability of collision is
at or above 1e-07. The column next to the probability of collision gives the value with the
plan the raise rule wanted, where the automation commanded another: the first is what was
decided, the second is why. The last column marks a conjunction that is past its commitment
point.

## Verification

Each criterion and its limit were written before the code it judges. T13, T14, the third
part of T15, T16, T18, T19 and the second part of T22 are judged on the recorded campaign by a
check that shares no code with the tools: it has its own frame, closest approach and plane,
and integrates the probability of collision on a polar grid where the tool uses quadrature
along one axis. The others are judged by tests.

| No. | Criterion | Limit | Result |
|---|---|---|---|
| T12 | The operator side learns of objects through messages only | No operator-side module imports the catalogue or the simulator | Test |
| T13 | Messages have the errors they state: the error of each estimated position over its stated standard deviation, and the change from one message about an object to the next over the standard deviation that independent parts give | Each mean within 4 standard errors of zero; each root mean square between 0.85 and 1.15 | [Table below](#the-messages) |
| T14 | Predicted position of the satellite at each object's epoch against the true one, at the last decision before the epoch and a day earlier when no maneuver was commanded in between | Up to one day ahead, root mean square at most 10 m radial, 300 m in-track, 5 m cross-track; at least 85 per cent within two stated standard deviations in both sets; in-track mean stated standard deviation at most 3 times the error; in-track, root mean square of the error over its stated standard deviation between 0.7 and 1.3 in both sets | [Table below](#the-predicted-position) |
| T15 | Probability of collision: against the closed form for a miss of zero and equal variances; against a Monte Carlo of the straight-line encounter in three dimensions; every recorded value against the check's own integration | 0.1 per cent; 3 standard errors plus 2 per cent; 1 per cent for every value at or above 1e-10 | Tests; check: 1.2e-06 over 482 values |
| T16 | True miss vector against the screened one at the last decision, as a distance in units of the stated covariance; true time of closest approach against the screened one | At least 85 per cent of the distances below the value that holds 95 per cent of a two-dimensional normal; every time within 2 s | 96.9 per cent of 160; 0.19 s |
| T17 | The raise the planner chooses for a made-up conjunction, flown in the simulator | True miss vector within 10 m radially and 100 m in-track of the predicted one; probability of collision from the true states at or below the goal | Test |
| T18 | The automation follows its written scope: (a) every conjunction at the threshold inside an action window is below it at the last decision, or flagged; (b) no raise is commanded with a conjunction in the action window at the threshold, and each one that was is at or below the goal; (c) at least three such conjunctions occur; (d) at a decision with a conjunction past its commitment point at the threshold, no maneuver is commanded and the conjunction is flagged that day | Every conjunction; every decision; three; every such decision | (a) every one below the threshold at the last decision or flagged, one of them by its flag alone, [tables below](#the-conjunction-campaign); (b) 221 decisions of a raise, 99 of them with a conjunction in the action window, none at fault; (c) met by the conjunctions of those tables; (d) 2 decisions, none at fault |
| T19 | With the catalogue the fleet is still held, and no object passes within its hard-body radius of a satellite, by the true values. The day that follows a decision at which a satellite was on hold for a flagged conjunction is reported and not judged | Every satellite-day judged; no object | 538 judged: 0 outside the box, 0 outside the tolerance; 2 left out: 0 outside the box; smallest true miss distance 90 m |
| T20 | Re-phasing planner: the new slots when one of six satellites is removed; the delta-v of a drift of 12 degrees in 20 days against a second route; that drift flown in the simulator | 0.01 degrees; 1 per cent; arrival within 0.1 degrees | Tests |
| T21 | Two runs of a campaign with the catalogue write the same files; the boards written again from the record alone are those of the run | Identical byte for byte | Test on a campaign of eight days |
| T22 | The first part of the phase still holds with the amended forecast uncertainty: its criteria judged again, and the quiet campaign's true daily values unchanged | T3 to T9 met; every value identical to the first run of record | [Tools page](automation.md#verification); 0 of 540 semi-major axes and 0 phasing errors differ |
| T23 | Every tool has a card | A card for each of the four; every test a card names exists | Test |

These are software and numerical verification against the project's own simulator and its
own synthetic catalogue. Nothing here is compared with flight data or with a real catalogue,
so nothing here is physical validation.

### What the met criteria do not show

- **T13 checks the catalogue's code, not its realism.** The messages have the errors they
  state because they were drawn that way.
- **T14 leaves out the predictions that a later raise made void.** Of the predictions made
  one to two days ahead, 71 are left out because a raise was commanded the day after. For
  those the in-track error is 4.8 km root mean square and 17 per cent lie within two stated standard
  deviations. The operator side cannot know, when it predicts, whether the rule asks for a
  raise the next day. That is why every day's plan is screened again, and why a probability
  of collision outside the action window is an indication only.
- **T14 judges the stated uncertainty in-track only.** Radially the root mean square of the
  error over its stated standard deviation is 0.70 at the last decision, and cross-track 0.51:
  those two standard deviations have floors set above the error of the fit, and state more
  uncertainty than there is. The limits of 0.7 and 1.3 on the in-track value were set from a
  side study that flew the campaign with six other seeds. In those six the in-track value is
  0.79 to 1.09 at the last decision and 0.92 to 1.18 a day earlier.
- **T15 judges the values with the commanded plan.** The 8 values recorded with the plan the
  rule wanted come from the same function, and the record does not hold the inputs to
  recalculate them.
- **A flag meets T18 (a) and (d) and settles nothing.** OBJ-0048 meets both by its flag: it
  passed with a screened probability of collision of 1.2e-03, above the threshold, and no
  maneuver. T18 judges whether the automation followed its written scope, not whether that
  scope is enough.
- **T18 (c) is met on the seed of record by more than other seeds give.** The seeds of the
  side study also change the atmosphere. Each gave fewer
  conjunctions at the threshold inside an action window than the seed of record, from none
  to three, and only one of the six gave the three that T18 (c) asks for. In three of the six
  the automation flagged a conjunction past its commitment point that then passed with no
  maneuver, at true miss distances of 27 to 80 m. No held satellite left its control box.
  That study is not among the recorded results.
- **Nothing here says whether an avoidance was needed.** The automation acts on a
  probability, as an operator must. What a missed or an unnecessary avoidance costs belongs
  to the comparison of the three ways of flying the fleet.

### The messages

| Quantity | Mean, in its standard errors | Root mean square |
|---|---|---|
| Error over stated standard deviation, radial | 1.3 | 1.003 |
| Error over stated standard deviation, in-track | 1.4 | 0.983 |
| Error over stated standard deviation, cross-track | 1.2 | 0.981 |
| Change between messages over its standard deviation, radial | -1.0 | 1.033 |
| Change between messages over its standard deviation, in-track | -1.3 | 0.975 |
| Change between messages over its standard deviation, cross-track | -1.3 | 0.995 |

1095 messages about 160 objects, and 935 pairs of consecutive messages. A root mean square
of one means the stated standard deviation is exact.

### The predicted position

| Set and direction | Predictions | Error, root mean square | Mean stated standard deviation | Within two stated standard deviations | Error over stated standard deviation, root mean square |
|---|---|---|---|---|---|
| Last decision, up to one day ahead, radial | 160 | 2.5 m | 3.0 m | 99 per cent | 0.70 |
| Last decision, up to one day ahead, in-track | 160 | 139.0 m | 104.4 m | 98 per cent | 0.90 |
| Last decision, up to one day ahead, cross-track | 160 | 0.5 m | 1.0 m | 100 per cent | 0.51 |
| A day earlier, no maneuver since, radial | 89 | 6.3 m | 6.1 m | 98 per cent | 0.99 |
| A day earlier, no maneuver since, in-track | 89 | 712.4 m | 652.0 m | 97 per cent | 1.00 |
| A day earlier, no maneuver since, cross-track | 89 | 0.5 m | 1.0 m | 100 per cent | 0.53 |

![Predicted less true position of the satellite at each object's epoch against the lead of the prediction, in-track above and radial below, with a bar of two stated standard deviations behind each point](../figures/predicted_position_error.png)

*Error of the satellite's predicted position at each object's epoch, for every message of
the last two days before the epoch, against the lead of the prediction. The bars are two
stated standard deviations either side of zero. Each scale is linear near zero and
logarithmic beyond. An open marker is a prediction made before a raise that was commanded
the day after and flown before the epoch: these are the points far outside their bars.*

## The conjunction campaign

The quiet campaign's scenario flown with the catalogue: epoch 2027-01-01T00:00:00 UTC,
90 days, seed 20270101. The catalogue holds 160 objects and the operator side receives
1095 messages.

The conjunctions that were at the mitigation threshold inside an action window before their
commitment point, each on one day, and the avoidance raise the automation commanded that day:

| Object | Kind | Satellite | Lead, days | Probability of collision with the rule's plan | With the avoidance raise commanded | True miss distance | Final probability of collision |
|---|---|---|---|---|---|---|---|
| OBJ-0020 | rocket body | SAT-5 | 1.98 | 2.8e-04 | 3.4e-10 | 5615 m | 0.0e+00 |
| OBJ-0038 | defunct satellite | SAT-4 | 1.43 | 1.1e-04 | 1.8e-09 | 264 m | 0.0e+00 |
| OBJ-0063 | rocket body | SAT-2 | 1.66 | 2.0e-04 | 1.3e-06 | 2658 m | 0.0e+00 |

The conjunctions that were at the threshold past their commitment point. For each the
automation commanded no maneuver, held the satellite and raised a flag:

| Object | Kind | Satellite | Lead, days | Probability of collision with the rule's plan | With no maneuver, as commanded | True miss distance | Final probability of collision |
|---|---|---|---|---|---|---|---|
| OBJ-0035 | large debris | SAT-3 | 0.38 | 1.2e-04 | 1.1e-97 | 2348 m | 4.7e-107 |
| OBJ-0048 | defunct satellite | SAT-2 | 0.84 | The same: the rule wanted no raise | 1.2e-03 | 120 m | 1.0e-03 |

The two flagged conjunctions are different cases. For OBJ-0035 the rule wanted a raise, and that
raise would have made the conjunction. The hold took both away. SAT-3 went a day without
its raise and reached an SMA error of -42.4 m the day after, inside the control box of
50 m.

For OBJ-0048 the rule wanted no raise. A day earlier, before the commitment point, the
probability of collision was 7.6e-05, below the threshold. The message of the next day
stated a smaller uncertainty and gave 1.2e-03. The scope of the automation has no answer
to that: SAT-2 flew through the closest approach with no maneuver, and the object passed
at a true distance of 120 m. What an operator would have done with the flag, and with how
much lead time, is not part of this campaign.

The lead is the time from the decision to the object's epoch. The true miss distance is from
the simulator's true states of both. The final probability of collision is calculated by the
check from the satellite's true state, taken as exact, and the object's last message: it is
what an observer who knew where the satellite really was would still have had to assume
about the object. A value shown as zero is below the smallest number the arithmetic holds:
the true position of the satellite lies many standard deviations of the object's stated
uncertainty from the object. The largest final probability of collision of any object in the campaign
is 1.0e-03, for OBJ-0048.

One more conjunction, OBJ-0010 with SAT-6, was at the threshold 2.2 days ahead, outside
the action window, with a probability of collision of 1.7e-04. It was watched, fell below the
threshold at the next message and was never acted on.

![Screened probability of collision of each conjunction that reached the threshold inside an action window, by days before the closest approach, in one panel for each, with the mitigation threshold and the post-mitigation goal](../figures/conjunction_probability.png)

*Screened probability of collision at each daily decision, for the conjunctions of the two tables.
Filled markers are the value with the plan commanded, circles before the action window and
diamonds inside it. An open diamond is the value with the plan the raise rule wanted, on the
day the automation commanded another. A value below the lowest tick is drawn on the lower
edge. The lines are the mitigation threshold and the post-mitigation goal. OBJ-0035 and OBJ-0048 are the two that were flagged.*

![The plane perpendicular to the relative velocity for each conjunction of the two tables, with the screened miss vector for the commanded plan, the ellipses of one and three standard deviations about it, and the true miss vector](../figures/encounter_plane.png)

*The encounter plane of each conjunction of the two tables, at the decision that changed the plan or, where the plan was not changed, at the last decision.
The satellite is at the origin. The ellipses are one and three standard deviations of the
stated covariance about the screened miss vector with the commanded plan. The true miss
vector is from the simulator. The record keeps the probability of collision with the rule's
plan and not its miss vector, so that plan appears as a number above each panel and is not
drawn. Each panel says whether its two axes have the same scale.*

| Satellite | Maneuvers | Maneuvers, quiet campaign | Delta-v, m/s | Delta-v, quiet campaign, m/s |
|---|---|---|---|---|
| SAT-1 | 35 | 35 | 1.164 | 1.164 |
| SAT-2 | 40 | 39 | 1.189 | 1.189 |
| SAT-3 | 31 | 33 | 1.156 | 1.163 |
| SAT-4 | 38 | 39 | 1.204 | 1.205 |
| SAT-5 | 35 | 35 | 1.183 | 1.183 |
| SAT-6 | 40 | 37 | 1.238 | 1.238 |

The avoidance raises and the holds change when and how high the satellites are raised and
leave the sum that drag asks for as it was.

![True SMA error of each of the six satellites over the conjunction campaign, in six panels, with the edges of the control box, and markers on the days an avoidance raise was flown and on the days a satellite was on hold for a conjunction](../figures/conjunction_sma_error.png)

*True SMA error of each satellite in the conjunction campaign, from the simulator, with the
days on which an avoidance raise was flown and the days a satellite was on hold for a
conjunction. The largest is 42.4 m, against a control box
half-width of 50 m; the largest phasing error is 0.050 degrees against a tolerance of
0.5 degrees.*

## The re-phasing planner

When a satellite is lost, the ones that remain are unevenly spaced. The re-phasing
planner gives new, evenly spaced slots that keep the order of the satellites around the
orbit, with the whole pattern placed so that the largest shift of any satellite is as small
as it can be. For each satellite and each of a list of drift times it gives the offset in
semi-major axis to hold, the delta-v and propellant of the two maneuvers that start and stop
the drift, and the days spent outside the control box. Drag is left out of the cost.

The automation does not use this tool: a drift takes a satellite outside its control box on
purpose, and whether and how fast to re-phase is the operator's decision. The planner is
judged by tests only (T20), one of which flies a drift in the simulator.

## Limitations

- **The catalogue is a test population.** Its objects are placed near the fleet and their
  number is set by what the study needs. Nothing here estimates how often conjunctions
  happen.
- **An encounter is a straight line.** Objects have no orbit of their own, only a state at
  one epoch. That is a fair picture of a crossing at kilometres a second and a poor one of a
  slow approach between objects in nearly the same orbit, which the catalogue does not hold.
- **The messages' covariances are right by construction.** A real catalogue's stated
  uncertainty is itself uncertain, often too small, and its errors are not normal. The
  screening is checked against a provider that tells the truth about its own errors.
- **The velocity in a message has no error, and each position error is uncorrelated between
  the three directions.**
- **Far from the epoch the stated directions bend.** The error of a message is drawn along
  straight directions at the object's true position, and a reader of the message takes those
  directions from the estimated position. Within two days of the epoch the difference is a
  fraction of a standard deviation. Six to seven days out, for a poorly tracked object, the
  stated radial standard deviation can be wrong many times over. No decision is made at
  those leads.
- **A prediction knows only the raise about to be commanded.** A raise that the rule makes
  two days later moves the satellite by kilometres, so a probability of collision more than
  about two days ahead is an indication, not an estimate. The automation acts inside the
  action window for that reason.
- **The satellite's stated position uncertainty is a model, not a covariance from the fit.**
  It counts the uncertain decay after the fit and over the arc of the fit as if the two were
  independent, and leaves out the correlation between the radial and the in-track error.
- **The force model of the fit is the simulator's.** A real operator's gravity field and
  atmosphere differ from nature's, and a real fit would be worse.
- **Avoidance is by raising only, on a grid of raises,** and it does not weigh what a changed
  raise does to the phasing error afterwards.
- **The commitment lead time is an assumption, and it binds avoidance only.** The automation
  looks for no avoidance raise less than one day before a closest approach, to leave time
  for review and upload. A routine raise is still decided at the end of a day and flown at
  the start of the next, with no time allowed for either.
- **A flagged conjunction passes with no maneuver.** No operator answers a flag in this campaign.
  What the operator may command past the commitment point, and how late, is not defined
  here.
- **A hold can take a satellite outside its control box.** A satellite that is due a raise
  and is held goes without it until the closest approach has passed. In the recorded
  campaign neither hold did so; criterion T19 leaves such a day out and reports it.
- **One campaign, one seed.**

## Provenance

| Item | Value |
|---|---|
| Commit of the project that flew the conjunction campaign and ran the check | `9837daffa9ac94c58d818bbaf3cf0eb6dbb5864d` |
| Fingerprint of the mission file (SHA-256) | `a6b439d078e5bbd24068d827f73d6e47353c9f20df0e12f394a6f6e81fe7c327` |
| Fingerprint of the catalogue settings (SHA-256) | `22d6bb33b90307183385532881eb08d17902cce89b2767f2d3d57cb909f91c87` |

The check's results file lists the fingerprint of every file it read. Every number on this
page except the limits of the criteria and the daily board is filled in from the settings
files and the results files of the recorded runs when the page is built; a test compares the
daily board with the file the run wrote.
