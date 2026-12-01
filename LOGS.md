# Simulation Logs: PassengerLog vs QueueLog

All three models (`existing-system.cfg`, `proposed-system-1.cfg`, `proposed-system-2.cfg`) have two loggers. When the simulation runs, JaamSim writes two files next to the `.cfg` file. The final logs from a 4-hour run (the peak window in the assignment brief, `Simulation RunDuration { 4  h }`) are stored in [`logs/`](logs/):

| File | JaamSim object | Written when | 1 row = |
|---|---|---|---|
| `<cfg-name>-PassengerLog.log` | `EntityLogger` | each time **one passenger** finishes boarding | 1 passenger |
| `<cfg-name>-QueueLog.log` | `ExpressionLogger` | **every 1 minute** of simulation time | 1 snapshot of the system state |

## The core difference

- **PassengerLog = the passenger's point of view.** It records how long each passenger spent in the system and where they waited. It answers "how long do passengers wait?"
- **QueueLog = the system's point of view.** It records how many people are queuing at each station at one moment. It answers "how long are the queues, and when do they build up?"

Example: say 100 people pass through check-in in an hour. PassengerLog shows each person's wait (e.g. 3 min, 5 min, ...). QueueLog shows the line length every minute (e.g. 0, 2, 7, 12, ...). Both are needed: average waiting time comes from PassengerLog, and the queue-length / congestion trend comes from QueueLog.

## PassengerLog: columns

A passenger is logged at the end of their flow: `BoardingGates → CycleTimeStats → PassengerLog → PassengerExit`. Passengers still inside the terminal when the simulation stops are **not** recorded.

| Column | Meaning | Unit |
|---|---|---|
| `this.SimTime` | time the passenger finished boarding | hours |
| `this.obj` | passenger ID (e.g. `PassengerGenerator_12`) | - |
| `this.obj.Class` | 1 = Economy, 2 = Priority | - |
| `this.obj.Mode` *(System 2 only)* | 1 = staffed counter, 2 = kiosk + self bag drop, 3 = kiosk only | - |
| `this.obj.TotalTime` | **cycle time**: from entering the terminal until boarding is done (including walking and service) | minutes |
| `StateTimes("WaitCounter")` | time waiting in the check-in counter queue | minutes |
| `StateTimes("WaitKiosk")` *(System 2)* | time waiting in the kiosk queue | minutes |
| `StateTimes("WaitBagDrop")` *(System 2)* | time waiting in the self bag drop queue | minutes |
| `StateTimes("WaitSecurity")` | time waiting in the security queue | minutes |
| `StateTimes("WaitBoarding")` | time waiting in the boarding gate queue | minutes |

How the waiting times work: each `Queue` has a `StateAssignment` (e.g. `EconomyCheckInQueue StateAssignment { WaitCounter }`), so while a passenger is in that queue their state is `WaitCounter`. Every server/processor sets the state to `Service`. `CycleTimeStats RecordEntityStateTimes { TRUE }` makes JaamSim add up the time spent in each state, and PassengerLog reads it through `StateTimes("...")`.

`TotalTime` minus the sum of all `Wait*` columns = service time + walking time.

**Use it for:** average / maximum / percentile waiting time per stage, cycle time, Economy vs Priority comparisons (filter by `Class`), and comparing check-in channels in System 2 (filter by `Mode`).

## QueueLog: columns

| Column | Meaning |
|---|---|
| `this.SimTime` | snapshot time (hours) |
| `[EconomyCheckInQueue].QueueLength` | number of people in the economy counter queue |
| `[KioskQueue].QueueLength` *(System 2)* | number of people in the kiosk queue |
| `[BagDropQueue].QueueLength` *(System 2)* | number of people in the self bag drop queue |
| `[PriorityCheckInQueue].QueueLength` | number of people in the priority counter queue |
| `[EconomySecurityQueue].QueueLength` | number of people in the economy security queue |
| `[PrioritySecurityQueue].QueueLength` | number of people in the priority security queue |
| `[BoardingGateQueue].QueueLength` | number of people in the boarding queue |
| `[PassengerExit].NumberAdded` | **cumulative** number of passengers who have finished (throughput) |

**Use it for:** queue-length-over-time charts, spotting bottlenecks (a queue that keeps growing = capacity is too small), maximum queue length, and throughput per hour (the difference in `NumberAdded` between two times).

## Quick summary

| | PassengerLog | QueueLog |
|---|---|---|
| Point of view | individual passenger | whole system |
| Trigger | passenger leaves the system | every 1 minute |
| Number of rows | = number of passengers who finish | = simulation duration in minutes |
| Main metric | waiting time & cycle time | queue length & throughput |
| Weakness | passengers still queuing at the end are not logged | does not know who is waiting or for how long |

## Results from the logs in `logs/` (4-hour run)

| Metric | Existing | Proposed 1 | Proposed 2 |
|---|---:|---:|---:|
| Passengers finished (PassengerLog rows) | 223 | 1188 | 1187 |
| Average cycle time (min) | 88.6 | 8.4 | 8.54 |
| Maximum cycle time (min) | 212.9 | 15.4 | 13.61 |
| Average check-in counter wait (min) | 81.4 | 0.61 | 0.66 |
| Max Economy check-in queue (QueueLog) | 764 | 8 | 8 |
| Max Priority check-in queue (QueueLog) | 230 | 10 | 10 |

In the Existing System, the check-in queue keeps growing until the end of the run: 1 desk cannot keep up with arrivals averaging one every 12 seconds. In PassengerLog, this shows up as a `WaitCounter` value that keeps climbing. Note that the Existing System's PassengerLog only covers the 223 passengers who finished; the ~990 still queuing at hour 4 are only visible in QueueLog.

The tables above are from **replication 1**. The six files in `logs/` are replication 1 of the 30-replication run below; their data is identical to the earlier single runs.

## 30 replications

Every `.cfg` runs 30 independent replications of 4 hours:

```text
Simulation NumberOfReplications { 30 }
Simulation RunOutputList { { [PassengerExit].NumberAdded }  { [CycleTimeStats].SampleAverage/1[min] }  ... }
```

`RunOutputList` is the set of numbers JaamSim records at the end of **each** replication. JaamSim gives each replication its own random streams, so the seeds in the `.cfg` do not need to change.

Run it in batch mode (fast, no window; `RealTime` is ignored):

```powershell
& "<path>\JaamSim2026-05.exe" proposed-system-2.cfg -b -h
```

Output, next to the `.cfg`:

| File | Content | Kept in |
|---|---|---|
| `<cfg-name>.dat` | 1 row per replication with every `RunOutputList` value; the last row is JaamSim's mean and 95% CI half-width | [`logs/replications/`](logs/replications/) |
| `<cfg-name>-PassengerLog.log`, `-QueueLog.log` | all 30 replications in one file, separated by `##### SCENARIO 1 - REPLICATION n #####` | [`logs/replications/`](logs/replications/) (`*-30rep.log`) |

## Replication Summary (.dat)

The `.dat` file provides the statistical summary of the 30 replications. 

- **Structure:** 31 data rows. Rows 1–30 are the results of individual replications. Row 31 contains the **Sample Mean** followed by the **95% Confidence Interval half-width** (calculated using a t-distribution with 29 degrees of freedom).
- **Column Differences:** The columns match the `Simulation RunOutputList` defined in the `.cfg`. Proposed System 2 includes extra columns for Kiosk and Bag Drop metrics which are absent in the other systems.

`RunOutputList` columns:

| Column | Meaning |
|---|---|
| `[PassengerExit].NumberAdded` | passengers finished |
| `[CycleTimeStats].SampleAverage` / `SampleMaximum` | average / maximum cycle time |
| `[CycleTimeStats].EntityTimeAverage("Wait...")` | average time in that wait state over **all** finished passengers (same definition as the PassengerLog averages above) |
| `[<Queue>].AverageQueueTime` | average wait of passengers who **left** that queue |
| `[<Queue>].QueueLengthAverage` / `QueueLengthMaximum` | time-weighted average / maximum queue length |

### Results (mean ± 95% CI half-width, n = 30)

| Metric | Existing | Proposed 1 | Proposed 2 |
|---|---:|---:|---:|
| Passengers finished | 223.7 ± 1.5 | 1166.2 ± 11.9 | 1164.9 ± 11.7 |
| Average cycle time (min) | 89.54 ± 0.92 | 8.34 ± 0.09 | 8.50 ± 0.10 |
| Maximum cycle time (min) | 215.06 ± 0.94 | 13.60 ± 0.54 | 14.62 ± 0.53 |
| Average check-in counter wait (min) | 82.39 ± 0.91 | 0.60 ± 0.08 | 0.61 ± 0.07 |
| Average kiosk wait (min) | – | – | 0.28 ± 0.06 |
| Average Economy check-in queue | 378.8 ± 5.5 | 1.29 ± 0.23 | 1.33 ± 0.23 |
| Max Economy check-in queue | 761.4 ± 10.8 | 12.0 ± 1.2 | 9.5 ± 0.9 |
| Max Priority check-in queue | 214.9 ± 6.3 | 10.5 ± 1.2 | 10.5 ± 1.2 |
| Average kiosk queue | – | – | 1.42 ± 0.30 |
| Max kiosk queue | – | – | 9.9 ± 1.4 |
| Max bag drop queue | – | – | 2.3 ± 0.2 |

Every replication, the mean, SD and CI are in [`simulation-logs.xlsx`](simulation-logs.xlsx) (`Replication Summary` and the three `... 30 Replications` sheets). The Excel half-width matches JaamSim's own `.dat` summary row to about 5 significant digits; JaamSim uses an approximate t value.

## Notes

- `Simulation RunDuration { 4  h }` is set in every `.cfg`. Without it, JaamSim defaults to 8760 h (1 year), which makes the logs hundreds of MB.
- A new run writes its logs and `.dat` next to the `.cfg` (ignored by `.gitignore`). To update the final documentation, move `.log` files to `logs/` and `.dat` / `*-30rep.log` files to `logs/replications/`.
- [`simulation-logs.xlsx`](simulation-logs.xlsx) holds the six replication-1 logs as sheets, plus a `Summary` sheet whose formulas recompute the replication-1 results table above for manual checking.
- The old Proposed System 2 QueueLog stopped at 3.983 h (the GUI run ended one snapshot early). The batch-run replication 1 has the full 241 snapshots up to 4.0 h.
- The files are tab-separated, so they can be opened directly in Excel / pandas (`pd.read_csv(path, sep='\t', skiprows=13)`).
