# Airport Simulation

## Existing System

### Passenger Flow

Arrival → Passenger Classification → Check-in → Security Screening → Boarding Gate → Exit

### Passenger Classification

- Economy: 70% (Standard check-in and regular security queue).
- Priority: 30% (Priority check-in and dedicated security queue).

### Given Parameters

| **Component** | **Configuration** |
|---|---|
| Passenger Arrival | Exponential (mean 12 seconds) |
| Economy Check-in | 1 desk, Triangular (1.5, 2.5, 4.5) minutes |
| Priority Check-in | 1 desk, Triangular (1.0, 1.5, 2.5) minutes |
| Economy Security | 2 lanes, Triangular (0.8, 1.2, 2.0) minutes |
| Priority Security | 2 lanes, Triangular (0.8, 1.2, 2.0) minutes |
| Boarding Gates | 2 gates, Exponential (mean 0.4 minutes) |

### Additional Parameters

Passenger walking time is modeled using `EntityConveyor`.

Assumed walking speed: **1.2 m/s**

| **Route** | **Distance** | **Travel Time** |
|---|---:|---:|
| Lobby → Check-in | 30 m | 25 seconds |
| Check-in → Security | 60 m | 50 seconds |
| Security → Boarding Gate | 150 m | 125 seconds |

### Implemented JaamSim Objects

- **Passenger Generation:** `Passenger`, `PassengerArrivalDist`, `PassengerGenerator`
- **Passenger Classification:** `PassengerClassDist`, `PassengerClassRouter`
- **Economy Process:** `EconomyCheckInQueue`, `EconomyCheckIn`, `EconomySecurityQueue`, `EconomySecurity`
- **Priority Process:** `PriorityCheckInQueue`, `PriorityCheckIn`, `PrioritySecurityQueue`, `PrioritySecurity`
- **Boarding:** `BoardingGateQueue`, `BoardingGates`, `PassengerExit`
- **Conveyors:** `EconomyToCheckIn`, `PriorityToCheckIn`, `EconomyToSecurity`, `PriorityToSecurity`, `EconomyToBoarding`, `PriorityToBoarding`

---

## Proposed System 1

### System Concept

Increase the number of service units while maintaining separate Economy and Priority processes. The service-time distributions and passenger classification remain unchanged from the Existing System.

### Passenger Flow

Arrival → Passenger Classification → Dedicated Check-in → Dedicated Security Screening → Shared Boarding Gates → Exit

### Proposed Capacity

| **Component** | **Existing System** | **Proposed System 1** |
|---|---:|---:|
| Economy Check-in | 1 desk | 12 units |
| Priority Check-in | 1 desk | 3 units |
| Economy Security | 2 lanes | 6 lanes |
| Priority Security | 2 lanes | 3 lanes |
| Boarding Gates | 2 gates | 3 units |
| **Total Service Units** | **8** | **27** |

### Service-Time Parameters

All service-time distributions remain unchanged from the Existing System.

| **Component** | **Service-Time Distribution** |
|---|---|
| Economy Check-in | Triangular (1.5, 2.5, 4.5) minutes |
| Priority Check-in | Triangular (1.0, 1.5, 2.5) minutes |
| Economy Security | Triangular (0.8, 1.2, 2.0) minutes |
| Priority Security | Triangular (0.8, 1.2, 2.0) minutes |
| Boarding Gates | Exponential (mean 0.4 minutes) |

### Implemented Changes

- Economy Check-in capacity increased from 1 to 12 using `EntityProcessor`.
- Priority Check-in capacity increased from 1 to 3 using `EntityProcessor`.
- Economy Security capacity increased from 2 to 6.
- Priority Security capacity increased from 2 to 3.
- Boarding Gates capacity increased from 2 to 3.

### Design Approach

- Maintain separate Economy and Priority check-in processes.
- Maintain separate Economy and Priority security queues.
- Merge both passenger classes into a shared boarding queue.
- Increase service capacity without changing service-time distributions.
- Retain the same passenger arrival, classification, and walking-time assumptions as the Existing System.
---

## Proposed System 2

Proposed System 2 introduces self-service check-in for Economy passengers while keeping the Priority fast-track unchanged. The final configuration uses **4 self check-in kiosks** so that the total number of service units remains **27**, the same as Proposed System 1. This makes the comparison between the two proposed systems fair: with the same total capacity, Proposed System 2 requires only **half the staffed Economy counters** (6 instead of 12).

### Final Capacity Configuration

| Component | Proposed System 1 | **Proposed System 2 ** |
|---|---:|---:|
| Staffed Economy check-in counters | 12 | **6** |
| Self check-in kiosks | – | **4** |
| Self bag drop units | – | **2** |
| Priority check-in counters | 3 | **3** |
| Economy security lanes | 6 | **6** |
| Priority security lanes | 3 | **3** |
| Boarding gates | 3 | **3** |
| **Total service units** | **27** | **27** |

### Passenger Flow

```text
Arrival
  → Passenger classification
  → Economy / Priority check-in
  → Economy / Priority security
  → Shared boarding gates
  → Exit
```

- **Priority passengers** always use the Priority check-in counter and Priority security lane. They are **not routed to the kiosk**.
- **Economy passengers** are split into three check-in modes:
  - **Mode 1** → staffed Economy counter → security
  - **Mode 2** → kiosk → self bag drop → security
  - **Mode 3** → kiosk only → security

### `CheckInModeDist` for Economy Passengers

```text
CheckInModeDist ValueList       { 1   2   3 }
CheckInModeDist ProbabilityList { 0.5 0.3 0.2 }
```

| Mode | Probability | Meaning | Flow |
|---:|---:|---|---|
| **1** | 50% | Staffed counter check-in | Economy counter → Security |
| **2** | 30% | Kiosk with checked baggage | Kiosk → Self bag drop → Security |
| **3** | 20% | Kiosk with cabin baggage only | Kiosk → Security |

`CheckInModeDist` applies **only to Economy passengers**. Priority passengers are always assigned `Mode = 1`:

```text
this.obj.Mode = this.obj.Class == 2 ? 1 : [CheckInModeDist].Value
```

Therefore, kiosk users are **50% of Economy passengers** (`0.3 + 0.2`). Among kiosk users, **60%** use bag drop (`0.3 / 0.5`) and **40%** go directly to security (`0.2 / 0.5`).

As a share of **all passengers** (Economy = 70%, Priority = 30%):

| Route | Calculation | Share of all passengers |
|---|---|---:|
| Staffed Economy counter | 0.7 × 0.5 | **35%** |
| Kiosk + self bag drop | 0.7 × 0.3 | **21%** |
| Kiosk only | 0.7 × 0.2 | **14%** |
| Priority counter | – | **30%** |

### Why 4 Kiosks?

The 4-kiosk configuration keeps the total at **27 units**, matching Proposed System 1. It also avoids creating a new bottleneck at self bag drop. A configuration with **7 Economy counters + 4 kiosks + only 1 bag drop** also totals 27 units, but bag drop becomes the new bottleneck: the queue grows to about 3 passengers on average and cycle time rises to about **8.9 minutes**.

### Performance (JaamSim, 30 replications)

The following comparison comes from the JaamSim models themselves: 30 replications × 4 hours, mean ± 95% confidence half-width. See [LOGS.md](LOGS.md#30-replications) for how the replications are run and stored.

| Metric | Proposed System 1 | **Proposed System 2 (final)** |
|---|---:|---:|
| Average cycle time | 8.34 ± 0.09 min | **8.50 ± 0.10 min** |
| Economy / Priority cycle time | 8.48 / 8.00 min | **8.71 / 8.00 min** |
| Average kiosk queue | – | **1.4 ± 0.3 passengers** |
| Maximum kiosk queue | – | **9.9 ± 1.4 passengers** |

The trade-off is small: cycle time increases by about **0.2 minutes** compared with Proposed System 1, while the kiosk queue remains short and does not grow until the end of the 4-hour peak. The system remains stable, and the number of staffed Economy counters is halved.



## Simulation Logs

The simulation generates three types of log files for each system. These are used to analyze passenger waiting times, queue behavior, and overall system stability.

| File Type | Location | Purpose |
|---|---|---|
| **PassengerLog** (`.log`) | `logs/` | Data for every passenger who finished (waiting times per stage, cycle time). |
| **QueueLog** (`.log`) | `logs/` | System snapshots every 1 minute (queue lengths, throughput). |
| **Replication Summary** (`.dat`) | `logs/replications/` | Final metrics for 30 independent runs (mean and 95% confidence intervals). |

### Log Locations and Replications

- **Individual Run (Rep 1):** The files in `logs/` (e.g., `existing-system-PassengerLog.log`) contain data from the first replication only. These are used for detailed one-run analysis or Excel imports.
- **Batch Runs (30 Reps):** The files in `logs/replications/` with the `-30rep.log` suffix contain all 30 replications in a single file, separated by `##### SCENARIO 1 - REPLICATION n #####` markers.
- **Summary Data:** Each system has a `.dat` file in `logs/replications/` containing 31 rows (30 for individual replications and 1 summary row for the Mean and 95% Confidence Interval half-width).

### Running the Simulation

The models are configured to run 30 replications of 4 hours each. To regenerate the logs in batch mode (fastest):

```powershell
# Example for Proposed System 2
& "path\to\JaamSim.exe" proposed-system-2.cfg -b -h
```

For a detailed explanation of columns, the difference between logs, and full performance tables, see **[LOGS.md](LOGS.md)**.

