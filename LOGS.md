# Simulation Logs: PassengerLog vs QueueLog

All three models (`existing-system.cfg`, `proposed-system-1.cfg`, `proposed-system-2.cfg`) have two loggers. When the simulation runs, JaamSim writes two files next to the `.cfg` file:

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

## Example output (2-hour test run)

| Hour 2 | Existing | Proposed 1 | Proposed 2 |
|---|---:|---:|---:|
| Economy check-in queue (QueueLog) | 360 | 0 | 0 |
| Passengers finished (`NumberAdded`) | 108 | 556 | 556 |

In the Existing System, the economy check-in queue keeps growing: 1 desk cannot keep up with arrivals averaging one every 12 seconds. In PassengerLog, this shows up as a `WaitCounter` value that keeps climbing.

## Notes

- If `Simulation RunDuration` is not set, JaamSim uses the default of **8760 h (1 year)**. That gives about 2.6 million PassengerLog rows (a file of hundreds of MB). For a short experiment, set `Simulation RunDuration { 4  h }` or similar.
- `.log` files are not committed (see `.gitignore`), because they are run outputs and can be very large.
- The files are tab-separated, so they can be opened directly in Excel / pandas (`pd.read_csv(path, sep='\t', skiprows=13)`).
