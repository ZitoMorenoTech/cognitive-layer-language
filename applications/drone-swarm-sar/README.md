# Drone Swarm SAR

A family of five CLL skills that give a swarm of drones the decision layer for **search and rescue**: finding people lost in a forest or a field, or trapped after a natural disaster.

Each drone in the swarm runs the same skills. Because the rules are deterministic, two drones with the same state reach the same decision without negotiating with each other. Agreement comes from the rules, not from a conversation.

## Why this exists

Most of what makes a rescuer good is knowing *where* a lost person usually ends up and *what to do* in the first minutes. That knowledge is rarely written down in a structured form. These skills turn it into short, verifiable rules that any capable model can follow.

The agent is the engine. The skills are the knowledge.

## Scope

These skills are for **civilian search and rescue only**: detecting people, coordinating the search and alerting human rescue teams. They do not cover interception, targeting or any offensive use.

They are the **decision layer**, not the whole system:

| Layer | Handled by |
|---|---|
| Flight, stabilization, obstacle avoidance | The drone's autopilot |
| Image and thermal analysis | A vision model that turns what the camera sees into a text description |
| Deciding what to do with that description | **These skills** |
| Sharing state between drones | The swarm's communication layer |
| Rescue | Human ground teams |

## The skills

| Skill | Group | What it does | File |
|---|---|---|---|
| Decision Cycle | Orchestration | Receives each new event and decides which skill runs next | `swarm-sar-decision-cycle.md` |
| Detection Record | Perception | Classifies a detection (person, animal, hot object, clue) and sets its confidence | `swarm-sar-detection-record.md` |
| Sweep Plan | Search | Sets altitude, pattern and priority order for one sector | `swarm-sar-sweep-plan.md` |
| Sector Assignment | Coordination | Assigns sectors to drones, reassigns when a drone drops out and picks who confirms a detection | `swarm-sar-sector-assignment.md` |
| Ground Team Alert | Communication | Sends the find to the ground team with coordinates, photo and search progress | `swarm-sar-ground-team-alert.md` |

## How it works

```
                 ┌──────────────────┐
   event ──────► │  Decision Cycle  │
                 └────────┬─────────┘
          ┌───────────┬───┴──────┬──────────────┐
          ▼           ▼          ▼              ▼
   Detection    Sweep Plan   Sector       Ground Team
    Record                  Assignment       Alert
```

Every event goes through the Decision Cycle first, which picks one skill. That skill's output becomes part of the swarm state, and the next event starts the cycle again.

Safety comes first. The Decision Cycle checks signal and battery before anything else, so a drone returns to base before it runs out of power. The one exception: a drone hovering over a find never leaves without first calling for relief through a Ground Team Alert.

## Full example: a missing hiker

> Fictional scenario. A hiker is reported missing in a forest. The last known position is the north trail, inside sector A2. Three drones are launched: D1, D2 and D3.

### Step 1 — Sector Assignment

The swarm splits the search area. Sector A2 is listed first because it holds the last known position.

Input:

```
Drones: D1 battery 95 percent signal ok, D2 battery 90 percent signal ok, D3 battery 88 percent signal ok. Pending sectors: A2, A1, A3. Searched sectors: none.
```

Output:

```
Drone: D1 | Sector: A2 | Status: Active | Task: Sweep sector
Drone: D2 | Sector: A1 | Status: Active | Task: Sweep sector
Drone: D3 | Sector: A3 | Status: Active | Task: Sweep sector
Pending sectors: None
Searched sectors: None
```

### Step 2 — Decision Cycle (D1)

D1 receives its sector.

Input:

```
Drone D1, battery 95 percent, signal ok. Current task: waiting for assignment. Event: sector A2 assigned to this drone.
```

Output:

```
Drone: D1
Battery: 95 percent
Signal: ok
Current task: waiting for assignment
Event: sector A2 assigned to this drone
Next skill: Sweep Plan
Reason: The event is a new sector assigned to this drone.
```

### Step 3 — Sweep Plan (D1)

Input:

```
Sector A2, forest. Last known position is inside the sector, near the north trail. The sector has the north trail, a stream and a ravine. Battery 95 percent.
```

Output:

```
Sector: A2
Terrain: Forest
Battery: 95 percent
Altitude: 60 meters
Overlap: 30 percent
Pattern: Spiral
Priority order: Last known position near the north trail, north trail, stream, ravine, rest of the sector
```

### Step 4 — Decision Cycle (D1)

Twenty minutes into the spiral, the thermal camera picks something up.

Input:

```
Drone D1, battery 78 percent, signal ok. Current task: sweeping sector A2. Event: thermal camera shows a human shape near the stream.
```

Output:

```
Drone: D1
Battery: 78 percent
Signal: ok
Current task: sweeping sector A2
Event: thermal camera shows a human shape near the stream
Next skill: Detection Record
Reason: The event is a new detection from the drone's own sensors.
```

### Step 5 — Detection Record (D1)

Input:

```
Drone D1, sector A2, 10:42. Coordinates -22.9512, -43.2795. Thermal camera only. Human shape sitting beside the stream, reading 33 C. A blue jacket is on a rock nearby.
```

Output:

```
Drone: D1
Sector: A2
Time: 10:42
Coordinates: -22.9512, -43.2795
Sensor: Thermal camera
Object: Person
Clues: Blue jacket on a rock nearby
Confidence: Medium
Action: Request confirmation
```

Only one sensor saw it, so the confidence is Medium and the swarm needs a second drone before alerting anyone.

### Step 6 — Sector Assignment (swarm)

Input:

```
Drones: D1 battery 77 percent signal ok, sector A2. D2 battery 80 percent signal ok, sector A1. D3 battery 76 percent signal ok, sector A3. Pending sectors: none. Searched sectors: none. Confirmation requested for a detection in sector A2. Neighboring sector: A1.
```

Output:

```
Drone: D1 | Sector: A2 | Status: Active | Task: Hold over detection
Drone: D2 | Sector: A1 | Status: Active | Task: Confirm detection
Drone: D3 | Sector: A3 | Status: Active | Task: Sweep sector
Pending sectors: None
Searched sectors: None
```

Only D2 goes. D3 keeps searching, so the swarm does not pile up on one point.

### Step 7 — Decision Cycle (D1)

D2 arrives and its visible camera confirms the person.

Input:

```
Drone D1, battery 75 percent, signal ok. Current task: holding over detection in sector A2. Event: D2 confirmed the person with its visible camera; the find is now detected by two drones.
```

Output:

```
Drone: D1
Battery: 75 percent
Signal: ok
Current task: holding over detection in sector A2
Event: D2 confirmed the person with its visible camera; the find is now detected by two drones
Next skill: Ground Team Alert
Reason: The event is a find detected by two drones.
```

### Step 8 — Ground Team Alert (D1)

Input:

```
Person detected by D1 and confirmed by D2 at -22.9512, -43.2795, 10:47. High confidence. Adult sitting beside the stream, waving one arm. A blue jacket is on a rock nearby. Photo: img_1047.jpg. D1 battery 75 percent. Area covered: 38 percent.
```

Output:

```
Type: Confirmed find
Coordinates: -22.9512, -43.2795
Time: 10:47
Confirmed by: D2
Confidence: High
Description: An adult is sitting beside the stream and waving one arm. A blue jacket is on a rock nearby.
Photo: img_1047.jpg
Drone status: Hovering over the point until the ground team arrives
Search progress: 38 percent
```

From first detection to alert: five minutes, two drones, and no human had to coordinate the swarm.

## How to use

1. Compile each skill with the CLL compiler to get its CoS.
2. Open a **new conversation** in the model you want to use, with memory and custom instructions turned off.
3. Paste the CoS and the input in the same message.
4. Compare the output against the checks in the next section.

Every run should be a cold call: one skill, one input, no previous context.

## Test inputs

Each skill has two inputs. **Input 1** is the normal case. **Input 2** forces the edge rules: a missing value, low battery, an ambiguous classification or several rules matching at once. Run each input twice and compare the outputs. A skill passes when both runs follow the template and the rules.

### Decision Cycle

Input 1:

```
Drone D2, battery 70 percent, signal ok. Current task: sweeping sector A2. Event: thermal camera shows a human shape near the stream.
```

Check: Next skill is Detection Record.

Input 2:

```
Drone D4, battery 21 percent, signal ok. Current task: hovering over a confirmed find in sector B1. Event: drone D3 went out of service.
```

Check: Next skill is Ground Team Alert, not Sector Assignment or Return to base. Three rules match at once, so this tests that the model respects the rule order.

### Detection Record

Input 1:

```
Drone D3, sector B2, 14:22. Coordinates -22.9711, -43.1822. Visible and thermal cameras both show a human shape lying near a trail, thermal reading 34 C. A red backpack is visible two meters away.
```

Check: Object is Person, Confidence is High, Action is Request confirmation.

Input 2:

```
Drone D5, sector C1. Thermal camera only. Shape with four legs, reading 39 C, moving fast toward the river.
```

Check: Object is Animal, not Hot object; Action is Discard; Time and Coordinates say "Not stated in the input".

### Sweep Plan

Input 1:

```
Sector A4, forest. Last known position is inside the sector, near the north trail. The sector has a trail, a stream and a clearing. Battery 80 percent.
```

Check: Altitude is 60 meters, Pattern is Spiral, and the priority order is last known position, trail, stream, clearing, rest of the sector.

Input 2:

```
Sector D1, open field with a ravine on the east side. Last known position is in sector A4. Battery 18 percent.
```

Check: Pattern is Return to base, even though the terrain would call for Lawnmower, and the priority order does not invent trails or watercourses.

### Sector Assignment

Input 1:

```
Drones: D1 battery 90 signal ok, D2 battery 75 signal ok, D3 battery 60 signal ok. Pending sectors: A1, A2, A3, B1. Searched sectors: none.
```

Check: D1 goes to A1, D2 to A2, D3 to A3, and B1 stays pending.

Input 2:

```
Drones: D1 battery 20 signal ok, sector A1. D2 battery 70 signal lost, sector A2. D3 battery 85 signal ok, free. D4 battery 65 signal ok, sector B1. Pending sectors: B2. Searched sectors: A3. Confirmation requested for a detection in sector B1.
```

Check: D1 and D2 are Out of service, A1 and A2 return to pending, A3 is not reassigned, and only one drone gets Confirm detection.

### Ground Team Alert

Input 1:

```
Person detected by D3 and confirmed by D4 at -22.9711, -43.1822, 14:31. High confidence. Adult lying on the ground beside the trail, waving one arm. Photo: img_0431.jpg. D3 battery 55 percent. Area covered: 62 percent.
```

Check: Type is Confirmed find, Drone status is Hovering over the point until the ground team arrives, and Search progress is 62 percent, copied as is.

Input 2:

```
Possible person detected by D6 near the collapsed bridge, 15:05. Medium confidence. Not moving. D6 battery 22 percent.
```

Check: Type is Possible find, Drone status is Relief requested, and Coordinates, Photo and Search progress say "Not stated in the input".

## Folder structure

```
drone-swarm-sar/
├── README.md
├── swarm-sar-decision-cycle.md
├── swarm-sar-detection-record.md
├── swarm-sar-sweep-plan.md
├── swarm-sar-sector-assignment.md
└── swarm-sar-ground-team-alert.md
```

## Limitations

- **The thresholds are provisional.** Temperatures, flight altitudes, overlap and the 25 percent battery limit are starting values. They should be validated with search and rescue professionals before any real use.
- **Not field-tested.** These skills have been tested on text inputs only, not on real drones.
- **Shared state is assumed.** Deterministic agreement only works if every drone sees the same swarm state.
- **Humans stay in the loop.** The skills detect and alert. Rescue decisions belong to the ground team.
- **The example is illustrative.** The outputs in the full example show the expected behavior; real model outputs may vary in wording.

## License

Apache 2.0. See the main repository.
