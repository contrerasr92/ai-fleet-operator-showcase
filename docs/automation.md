# The tools and the automation

The operator side of the study is the part that flies the fleet. From the simulator it is given
tracking of each satellite and nothing else: no true state, no density factor, no seed. Seven
tools turn that tracking into the quantities an operator works with, and a fixed daily
procedure, the automation, uses them to keep each satellite inside its control box and at its
phasing slot. The operator side contains no language model. This page describes the tools and
the procedure, and how both were checked against the simulator's true values.

Previous: [The fleet simulator](simulator.md) | [Overview](../README.md) | Next: [Conjunction assessment and collision avoidance](conjunctions.md)

## Summary

| Question | Result |
|---|---|
| Does the automation hold the fleet on quiet days? | Over 90 days, of 540 satellite-days 0 are outside the control box and 0 outside the phasing tolerance, by the simulator's true values. The largest true SMA error of any satellite is 39.5 m against a half-width of 50 m; the largest true phasing error is 0.037 degrees against a tolerance of 0.5 degrees. |
| What does that cost? | Each satellite makes 33 to 39 maneuvers, one every 2.4 days on average, and uses 1.16 to 1.24 m/s of delta-v and 56 to 58 g of propellant. |
| How well does the operator side know where a satellite is? | Its estimate of the SMA error differs from the true value by 0.68 m root mean square, and 96.9 per cent of the true values lie within two of the standard deviations it states. |
| How well does it know the atmosphere? | Its estimate of the density factor differs from the true value by 2.1 per cent root mean square while the fleet is maneuvering, and by 1.8 per cent in a campaign with no maneuvers. |
| How far ahead can it forecast? | The forecast SMA error is off by 2.9 m root mean square one day ahead, 13 m three days ahead and 41 m seven days ahead. |
| Does it notice a thruster that delivers less than commanded? | With SAT-3 delivering 70 per cent of every commanded delta-v, that satellite is flagged and held on day 2. Maneuvers it had flown by then: 1. No other satellite is flagged. |
| What is not shown? | Anything but quiet days and one fault; any atmosphere that differs from the tools' model by more than one factor; tracking with correlated errors. See [Limitations](#limitations). |

## What the operator side is given

After each simulated day the simulator's true states pass through one function, tracking, and
only its output reaches the operator side.

| Given | Content | Error |
|---|---|---|
| Tracked states of each satellite | Position and velocity in the Geocentric Celestial Reference Frame every 60 s through the day | Independent on every sample and axis, standard deviation 10 m in position and 0.01 m/s in velocity |
| Reference trajectory | The point from which the phasing slots are counted, at the same times | None: the slots are a definition, not a measurement |
| Mission file and automation settings | Every given value with its unit, kind and source | |
| Propellant at the start | The propellant each satellite holds on day 0 | |

The tracking errors stand in for an orbit determination that is not simulated. Real tracking
errors are correlated along the orbit and from day to day, and these are not; see
[Limitations](#limitations).

A test reads the source of every module of the operator side and fails if one imports the
simulator, the density factor, the random streams, the execution of maneuvers or a results file.

## The model the tools share

The tools describe each satellite by two daily quantities, both defined on the
[simulator page](simulator.md#definitions): the SMA error `e`, which is the daily-mean
semi-major axis minus the target, and the phasing error `phi`, positive when the satellite is
ahead of its slot.

    de/dt   = -f R1          drag lowers the orbit
    dphi/dt = -kappa e       a satellite above the target falls behind its slot
    kappa   = 3 n / (2 a)    n: mean motion, a: target semi-major axis

`R1` is the decay in metres a day that the atmosphere model gives the satellite at a density
factor of one, computed from its own tracked states and its booked mass. `f` is the density
factor, which the operator side is not told and estimates from the decay it observes. A
maneuver is a step in `e`. What the automation decides follows from these lines.

## The tools

Each tool has a card that states what it calculates, its inputs and outputs with units, frame
and time scale, the source of its method, its range of validity and the tests that check it.

| Tool | What it answers | Method |
|---|---|---|
| Fleet state | Where is each satellite relative to its target and its slot? | Whole-revolution means of the osculating semi-major axis, and of the argument of latitude less that of the slot, from the tracked states. The stated uncertainty follows from the tracking errors and the number of samples |
| Drag estimate | By what factor is the atmosphere denser than the model? Does one satellite decay differently from the others? | The change of the SMA error from one day to the next, less the booked effect of maneuvers, over the model decay. The fleet value is the mean over the satellites, weighted by their stated uncertainty |
| Forecast | Where is each satellite in one to 7 days? | The model above with the last density factor held. The stated uncertainty of the decay is at least 25 per cent at the full horizon and less at a shorter one, in proportion to the square root of the horizon; the forecast's own past error takes its place where that is larger |
| Orbit maintenance planner | Which burns raise the orbit by a given amount? | Two equal in-track burns half a revolution apart; burn duration from the thrust and the booked mass; propellant from the rocket equation |
| Phasing planner | How high should a raise go, so that the phasing error is gone by the time the next raise is due? | Closed form from the model above |
| Propellant budget | How much delta-v is left above the disposal reserve? | Rocket equation on the booked propellant. The reserve of 67 m/s is not available to operations |
| Maneuver reconstruction | Did the last maneuver deliver what was commanded? | The step of the SMA error across the maneuver, with the decay that the other satellites' density factor explains put back, over the commanded step |

Four further tools, for the ephemeris, conjunction screening, collision avoidance and
re-phasing, are described on the [conjunctions page](conjunctions.md).

## The daily procedure

After each day, for each satellite:

1. The fleet state is computed from the day's tracking.
2. The density factor is estimated from the last two days.
3. A maneuver flown that day is reconstructed.
4. The forecasts made on earlier days are compared with what happened, and the uncertainty the
   forecast states is updated.
5. The SMA error and the phasing error are forecast for the days ahead with no maneuver.
6. If the forecast SMA error of the next day is closer to the lower edge of the control box
   than the control margin of 20 m, a raise is commanded for the start of the next day.
   Otherwise there is no maneuver.
7. The raise is checked against the largest raise the automation may command,
   150 m, and against the propellant budget.
8. Every value used and produced is written to the record, and the daily board is written
   from the record.

### The raise rule

The automation raises and never lowers: drag lowers every orbit at no cost in propellant. The
height of a raise is where the phasing is controlled. Just after a raise the SMA error is `x`.
It then falls at the rate `D = f R1` until it reaches the lower margin `-L`, where the next
raise is due. Over that time the model moves the phasing error by
`-kappa (x^2 - L^2) / (2 D)`. The target that brings a phasing error `phi` to zero by then is

    x^2 = L^2 + 2 D phi / kappa

A satellite ahead of its slot is raised higher and falls back. A satellite behind its slot is
raised less and gains on the slot while it is low. The target is limited so that the daily
mean stays inside the control box less the margin. With no phasing error the rule is the
ordinary one: raise from the lower margin to the upper.

### What the automation does not do

The automation holds a satellite and raises a flag, and takes no other action, when a
satellite has no tracking, when a raise would exceed the largest raise, when a raise would
cut into the disposal reserve, or when maneuver reconstruction shows a thruster delivering
less than commanded. It flags, without holding, a satellite found outside its control box or
phasing tolerance. What it does about conjunctions is on the
[conjunctions page](conjunctions.md). It does not move a satellite to another slot or decide
what to do about anything it flags. Those are the operator's.

## The record and the daily board

Every quantity the operator side uses or produces is an entry in the record: an identifier,
the day, the satellite, the tool that produced it, the name, the value, the unit, the stated
uncertainty and its kind (given, tracked, calculated, assumption or decision). The daily board
is the page an operator reads. It holds identifiers, not values, and its text is produced from
the board and the record alone, so every number on it can be traced to the entry it came from.

One daily board of the quiet campaign, as written by the run. The density factor reached its
highest value of the campaign two days earlier and is falling. Three satellites are raised at
the start of the next day. For those, the forecast of the next day includes the raise.

```
DAILY BOARD, day 58, starting 857044869.18 s after J2000, TT [Q-012608]
Fleet density factor 2.254 +/- 0.031 [Q-012699]

             SMA error    Phasing   SMA err. +1 d   Propell.  Above res.       Hold         Decision      Raise    Delta-v  Each burn   Propell.
                     m        deg               m         kg         m/s                                      m        m/s          s          g
SAT-1    +38.0 +/- 0.7    +0.0014    +3.8 +/- 3.9     9.2697     131.639         no      no maneuver          -          -          -          -
SAT-2     +9.4 +/- 0.7    -0.0161   -26.6 +/- 4.1     8.3395     112.477         no      no maneuver          -          -          -          -
SAT-3     -4.5 +/- 0.7    -0.0093   +11.1 +/- 4.0     7.4092      93.149         no            raise       50.2     0.0275       0.37       1.32
SAT-4     +3.6 +/- 0.7    -0.0167    -9.8 +/- 4.1     6.4775      73.625         no            raise       22.7     0.0124       0.17       0.59
SAT-5    +37.1 +/- 0.7    -0.0000    +2.1 +/- 4.0     5.5451      53.914         no      no maneuver          -          -          -          -
SAT-6     -7.3 +/- 0.7    -0.0017   +18.9 +/- 4.3     4.6149      34.079         no            raise       63.3     0.0346       0.46       1.62

Conjunctions: none

Flags: none

Identifiers of the numbers above, in the same places
SAT-1         Q-012610   Q-012611        Q-012730   Q-012633    Q-012637   Q-012772         Q-012771          -          -          -          -
SAT-2         Q-012614   Q-012615        Q-012737   Q-012639    Q-012643   Q-012774         Q-012773          -          -          -          -
SAT-3         Q-012618   Q-012619        Q-012788   Q-012645    Q-012649   Q-012795         Q-012794   Q-012780   Q-012781   Q-012784   Q-012785
SAT-4         Q-012622   Q-012623        Q-012809   Q-012651    Q-012655   Q-012816         Q-012815   Q-012801   Q-012802   Q-012805   Q-012806
SAT-5         Q-012626   Q-012627        Q-012758   Q-012657    Q-012661   Q-012818         Q-012817          -          -          -          -
SAT-6         Q-012630   Q-012631        Q-012832   Q-012663    Q-012667   Q-012839         Q-012838   Q-012824   Q-012825   Q-012828   Q-012829
```

The columns are the estimated SMA error and phasing error, the forecast SMA error of the next
day, the booked propellant, the delta-v above the disposal reserve, whether the satellite is
on hold, the decision and, for a raise, its size, its delta-v, the duration of each burn and
its propellant. The quiet campaign flies without other objects, so the board lists no
conjunction.

## Verification

The criteria and their limits were written before any of this code existed. A dated amendment,
made before any run of record, changed no limit. All eleven criteria are met. Five are judged
by tests. Six are judged on recorded campaigns by an independent check: a program by a
different author from the tools, which reads the files the two sides wrote, imports none of
the operator side and does its own arithmetic.

Three campaigns were recorded, all with the epoch, seed, starting propellant and gravity field
of the [uncontrolled campaign](simulator.md#the-uncontrolled-campaign) of the simulator page:

- the **quiet campaign**, flown by the automation with no events;
- the **observed campaign**, with no maneuvers, in which the operator side estimates and
  forecasts and commands nothing;
- the **under-delivery campaign**, the quiet campaign with one satellite delivering
  70 per cent of every commanded delta-v.

| No. | Criterion | Limit | Result |
|---|---|---|---|
| T1 | The operator side reaches the true state through tracking only | No module of the operator side imports the truth side | Test |
| T2 | Tracking has the errors the mission file states | Mean within 4 standard errors of zero; standard deviation within 5 per cent | Test |
| T3 | Fleet state against the true values, quiet campaign | Stated standard deviation of the SMA error at most 2 m; 90 to 99.5 per cent of the true SMA errors within two stated standard deviations; every phasing error within 0.001 degrees | 0.71 m; 96.9 per cent; 0.000007 degrees |
| T4 | Density factor of each pair of days against the mean of the two true factors | Root mean square relative error at most 5 per cent in the observed campaign and 10 per cent in the quiet one; at least 85 per cent within two stated standard deviations | 1.8 and 2.1 per cent; 94.4 and 94.4 per cent |
| T5 | Forecast SMA error 1, 3 and 7 days ahead against the true one, observed campaign | One day ahead, root mean square error at most 10 m. At each horizon, at least 85 per cent within two stated standard deviations, and a mean stated standard deviation at most 3 times the root mean square error | [Table below](#the-forecast) |
| T6 | Planner: a raise of 100 m against a hand calculation by a second route; the same raise flown in the simulator; a phasing correction of 0.2 degrees from the planner, flown in the simulator | 1 per cent; 2 m; 0.02 degrees | Test |
| T7 | Propellant booked by the operator side against propellant used in the simulator, at the end of the quiet campaign | 3 per cent | [Table below](#the-quiet-campaign) |
| T8 | Maneuver reconstruction: no under-delivery flag in the quiet campaign; in the under-delivery campaign a flag for that satellite and no other | A flag no later than the third maneuver of that satellite | Flag on day 2; maneuvers flown by then: 1 |
| T9 | Every satellite inside the control box and the phasing tolerance on every day of the quiet campaign, by the true values, and no flag | All 540 satellite-days; no flag | 0 outside the box; 0 outside the tolerance; flags in the record: 0 |
| T10 | Two runs write the same results file and record; the daily boards written again from the record alone are those written during the run | Identical byte for byte | Test on a campaign of 12 days; a second test writes the boards of the recorded quiet campaign again from its record |
| T11 | Every tool has a card | A card for each tool; every test a card names exists | Test |

These are software and numerical verification against the project's own simulator. Nothing
here is compared with flight data, so nothing here is physical validation.

What the met criteria do not show:

- T3, T4 and T5 compare several hundred values, but the six satellites share one atmosphere
  and one seed. The comparisons are worth about as many independent ones as there are days.
- T5 has no upper limit on coverage, and its limit on the stated standard deviation, three
  times the error made, is loose. The last column of the [forecast table](#the-forecast) is
  the closer measure: at each of the three horizons the stated standard deviation is within
  10 per cent of the error made.
- T7 has a second part, that the delta-v the operator side states agrees with the rocket
  equation for its booked mass. The check finds a difference of 0.0e+00 m/s. That shows the
  record is consistent, not that the booked mass is right.
- T8 tests one fault of one size. The satellite is flagged after one maneuver and held, so
  the average over several maneuvers that the flag allows for is never used on a faulty
  satellite, and nothing is shown about a smaller shortfall.

## The quiet campaign

Scenario `quiet_90d`: epoch 2027-01-01T00:00:00 UTC, 90 days, seed
20270101. The satellites start with different propellant loads, from full (SAT-1) to half
(SAT-6). The density factor of this seed averages 1.52 and reaches 3.23.

![True SMA error of each of the six satellites over the quiet campaign, in six panels, with the edges of the control box and of the box less the control margin](../figures/quiet_sma_error.png)

*True SMA error of each satellite, from the simulator. The outer lines are the control box. The
inner lines are the box less the control margin, which the automation applies to its forecast
of the next day; the true value may pass them.*

![True phasing error of the six satellites over the quiet campaign](../figures/quiet_phasing_error.png)

*True phasing error, from the simulator. The phasing tolerance of 0.5 degrees lies far outside
the range of the figure.*

The rule brings the phasing error to zero at the time a raise is due. Between raises a
satellite is first above its target and then below it, and by the model it is behind its slot
throughout, so the phasing error averages slightly below zero for every satellite.

| Satellite | Maneuvers | Delta-v commanded, m/s | Propellant used, g | Booked less used, per cent | Largest SMA error, m | Largest phasing error, degrees |
|---|---|---|---|---|---|---|
| SAT-1 | 35 | 1.160 | 56.7 | -0.35 | 39.5 | 0.037 |
| SAT-2 | 39 | 1.189 | 57.5 | -0.02 | 30.8 | 0.035 |
| SAT-3 | 33 | 1.165 | 55.7 | +0.21 | 32.9 | 0.033 |
| SAT-4 | 39 | 1.203 | 57.3 | -0.14 | 31.3 | 0.031 |
| SAT-5 | 35 | 1.184 | 55.7 | +0.09 | 37.3 | 0.033 |
| SAT-6 | 37 | 1.236 | 57.8 | -0.16 | 33.8 | 0.033 |

The delta-v is what the automation commanded for raises that were flown. The propellant used
and the largest errors are the simulator's. A maneuver is one raise, two burns. Between one
maneuver of a satellite and its next lie 1 to 4 days. The booked propellant differs from
the propellant used because the operator side books what it commands and each burn delivers
its command with an execution error.

The largest SMA error of the campaign is above the target and comes just after the peak of
the density factor: a raise is sized for the decay forecast, and when the density then falls
the satellite is left higher than intended. The control margin is what absorbs this.

### The density factor

![Upper panel: the true density factor of each pair of days and the operator side's estimate of it over the quiet campaign. Lower panel: the estimate less the true value, with a band of two stated standard deviations](../figures/density_factor_estimate.png)

*The operator side's estimate of the density factor against the true one, quiet campaign. The
true value is the mean of the simulator's factors of the two days an estimate covers.*

The ballistic ratio of a satellite is its own density factor over that of the other five. For
satellites whose drag areas are the same and whose masses the operator side books, it should
average one.

| Ballistic ratio, quiet campaign | SAT-1 | SAT-2 | SAT-3 | SAT-4 | SAT-5 | SAT-6 |
|---|---|---|---|---|---|---|
| Mean | 0.996 | 1.003 | 1.004 | 1.001 | 1.002 | 0.997 |
| Standard deviation | 0.052 | 0.045 | 0.042 | 0.047 | 0.064 | 0.052 |

### The forecast

Judged in the observed campaign, where no maneuver hides a forecast error. A forecast is made
every day for every satellite and compared with the true SMA error of the day it was made for.

| Days ahead | Forecasts compared | Error, root mean square | Within two stated standard deviations | Mean stated standard deviation over the error |
|---|---|---|---|---|
| 1 | 534 | 2.9 m | 97.2 per cent | 0.94 |
| 3 | 522 | 13.1 m | 96.2 per cent | 0.94 |
| 7 | 498 | 41.0 m | 97.0 per cent | 1.06 |

![Forecast SMA error less the true one in the observed campaign, in three panels for forecasts one, three and seven days ahead, with a band of two stated standard deviations](../figures/forecast_error.png)

*Error of the forecast SMA error in the observed campaign, by the day the forecast was made
for. The band is two stated standard deviations.*

The forecast holds the last estimated density factor, so its error is the change of the
atmosphere over the days ahead. Seven days ahead its error is comparable with the half-width
of the control box. The automation decides on the forecast of the next day only.

The observed campaign is the uncontrolled campaign of the simulator page with the operator
side watching. The daily-mean semi-major axis, the phasing error and the density factor of
the two recorded runs differ by 0.0 m, 0.0 degrees and 0.0 at most: observing changes nothing that
is flown.

### A thruster that delivers less than commanded

In the under-delivery campaign every burn of SAT-3 reaches the simulator at 70 per cent
of its commanded delta-v. The operator side is not told. After the first maneuver of that
satellite, maneuver reconstruction finds 0.702 of the commanded step in the tracked semi-major
axis, with a stated standard deviation of 0.015, against a flag limit of 0.875. The simulator's
record of the same maneuver gives 0.700. The automation flags the satellite and holds it.

It does nothing further. The held satellite decays with the atmosphere and is outside its
control box from day 5, flagged each day. What to do with it is the operator's decision,
and is the subject of the next phase.

## Limitations

- **The simulator's atmosphere is the tools' atmosphere times one factor.** The drag estimate
  and the forecast are checked against a truth that has exactly the form they assume. A real
  atmosphere differs from any model in its dependence on altitude, latitude and local time,
  and the errors found here are smaller than a real fleet would see.
- **Tracking errors are independent from sample to sample.** A daily mean of independent
  samples taken every 60 s is far more exact than a real orbit determination. The stated
  uncertainty of the fleet state follows from that assumption and is checked only against it.
- **The forecast holds the last density factor.** It carries no knowledge of solar or
  geomagnetic activity.
- **One faulty satellite moves the fleet's density factor.** The fleet value is a mean over
  all six satellites. A maneuver that delivers less than commanded looks, in that satellite's
  own factor, like a denser atmosphere, and a sixth of it reaches the fleet value until the
  satellite is held. While it lasts, the decay forecast for the healthy satellites is too
  large.
- **The phase rate is the two-body one.** `kappa` leaves out the effect of the Earth's
  oblateness on the mean motion. Inside the control box the difference is far below the
  phasing tolerance; for a satellite kilometres from its target it is not.
- **The first day has no density estimate.** The automation assumes a factor of one until it
  has two days of tracking.
- **Burns are impulsive in the simulator.** The planner states a burn duration, which the
  simulator does not use.
- **One campaign of each kind, one seed.** The control margin was chosen from a study of the
  raise rule on the two-quantity model above over many other sequences of density factors,
  not from flights in the simulator. The margin left in this campaign is 50 m less the
  largest SMA error in the table above.
- **Quiet days and one fault.** What the automation does when something happens that it was
  not written for is the subject of the next phase.

## Provenance

| Item | Value |
|---|---|
| Commit of the project that flew the three campaigns and ran the check | `9837daffa9ac94c58d818bbaf3cf0eb6dbb5864d` |
| Python, NumPy | 3.10.22, 1.25.2 |
| Fingerprint of the mission file (SHA-256) | `a6b439d078e5bbd24068d827f73d6e47353c9f20df0e12f394a6f6e81fe7c327` |

The check's results file lists the fingerprint of every file it read. Every number on this
page except the limits of the criteria and the daily board is filled in from the results files
of the recorded runs when the page is built; a test compares the daily board with the file the
run wrote.
