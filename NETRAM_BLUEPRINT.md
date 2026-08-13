# NETRAM
### Security System Audit & Simulation Platform — Technical Blueprint

**Version:** 1.0 (Design Reference)
**Project Type:** Engineering Design & Innovation (EDI), Semester 3, AI & Data Science
**Scope Class:** Second-year, one-semester, software-first, no hardware dependency

---

## Table of Contents

1. Abstract
2. Problem Statement
3. Design Philosophy & Constraints
4. System Architecture Overview
5. Facility / Blueprint Layer
6. Security Infrastructure Layer — Shared Sensor Model
7. Camera Model
8. Radar Model
9. Additional Sensor Models
10. Security Guard Model
11. Threat Entity Model
12. Threat Scenario Definition
13. Simulation Engine
14. Simulation Output (Event Log & Time-Series)
15. Simulation Animation / Playback Layer
16. Security Audit Engine & Metrics
17. Security / Risk Score
18. Recommendation Engine
19. Security Audit Report
20. MVP Scope
21. Stretch Goals & Future Extensions
22. Explicit Non-Goals
23. Data Schema Appendix
24. Glossary

---

## 1. Abstract

NETRAM is a simulation-driven audit platform for evaluating the effectiveness of physical security infrastructure at protected facilities. It allows an engineer to construct a simplified two-dimensional digital twin of a facility, place security assets on it (cameras, radar, additional sensors, guards), define an intrusion scenario, run a deterministic discrete-time simulation, and receive a data-backed audit report identifying coverage gaps, blind spots, sensor redundancy, response delay, and concrete engineering recommendations for improving the layout.

The system does not attempt to simulate reality with high fidelity. It intentionally uses simplified, explainable geometric and rule-based models — the goal is decision support, not a research-grade physics or optics simulator. The primary threat used to validate the system is an unauthorized aerial drone, but the architecture generalizes to a broader "Threat Entity" concept, allowing future extension to ground-based or multi-actor intrusions without redesigning the core engine.

The final product of NETRAM is not the simulation itself. It is the **audit report** — a structured document that turns raw simulation data into actionable, explainable security engineering recommendations.

---

## 2. Problem Statement

Facility security infrastructure — CCTV, radar, motion sensors, guards, fencing — is typically designed and expanded incrementally, based on assumption, precedent, or vendor recommendation rather than measured evaluation. A facility can accumulate a large number of security assets while still containing:

- Uncovered regions with no effective detection
- Excessive overlap, where multiple sensors redundantly cover the same area while another area is left unmonitored
- Delayed detection due to poor placement, narrow field of view, or infrequent sensor refresh
- Weak or slow guard response paths relative to the facility's actual threat surface
- Vulnerable, unconsidered entry routes

The conventional way to discover these weaknesses is either (a) wait for a real incident to expose them, or (b) commission a live intrusion test. Both are undesirable: the first is reactive and costly in the worst case, the second is expensive, disruptive, sometimes hazardous, and in many jurisdictions legally constrained (e.g., unauthorized drone test flights near sensitive infrastructure).

NETRAM addresses this by providing a controlled, repeatable, virtual environment in which a proposed or existing security configuration can be stress-tested against defined threat scenarios, and the resulting weaknesses quantified rather than guessed at.

**Reframed engineering question:**
> How can the effectiveness of a facility's security infrastructure be evaluated, measured, and improved before a real intrusion occurs — without live testing?

---

## 3. Design Philosophy & Constraints

NETRAM is governed by five explicit principles. Every design decision in this document is expected to be checked against them.

| Principle | Meaning |
|---|---|
| **Simple** | Every model must be implementable and defensible by a second-year engineering team within one semester. If a model requires domain expertise beyond undergraduate physics/geometry, it is out of scope. |
| **Explainable** | Every audit result and recommendation must be traceable back to a specific, inspectable calculation. No opaque outputs. |
| **Measurable** | Every claim the report makes ("Camera 3 is redundant," "this zone is a blind spot") must correspond to a defined, computable metric. |
| **Simulation-driven** | Conclusions come from running scenarios through the engine, not from static heuristics applied to the blueprint alone. |
| **Decision-oriented** | The system exists to help a human decide what to change about their security layout — not to be a visually impressive demo. |

**Hard scope constraints, stated explicitly so they aren't silently violated later:**
- The facility model is strictly 2D (top-down plane in meters). No 3D rendering, no full 3D physics.
- Sensor detection uses geometry and visibility, never optics simulation, computer vision, or image processing.
- The engine is a discrete-time state simulator, not a real-time physics/rendering engine.
- Recommendations in the MVP are rule-based and deterministic. Machine learning is explicitly excluded from the MVP (see Section 22).
- Human and guard behavior is modeled as a simplified patrol/pursuit state machine, not a behavioral simulation.

---

## 4. System Architecture Overview

NETRAM's data flow is strictly linear and one-directional through the core pipeline, with a single fork at the simulation stage between the animation layer (for humans) and the audit engine (for the report).

```
┌──────────────────────┐
│  FACILITY BLUEPRINT   │   Walls, restricted zones, entry points, paths
└──────────┬────────────┘
           ▼
┌──────────────────────┐
│ SECURITY INFRASTRUCTURE│  Cameras, radar, additional sensors, guards
└──────────┬────────────┘
           ▼
┌──────────────────────┐
│   THREAT SCENARIO      │  Entry point, path, speed, altitude, mission
└──────────┬────────────┘
           ▼
┌──────────────────────┐
│  SIMULATION ENGINE     │  Discrete-time detection + response computation
└──────────┬────────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
┌─────────┐ ┌──────────────────┐
│ANIMATION│ │ EVENT LOG +       │
│PLAYBACK │ │ POSITION TIME-SERIES│
└─────────┘ └─────────┬─────────┘
                       ▼
             ┌──────────────────┐
             │ SECURITY AUDIT    │  Coverage, blind spots, detection time,
             │ ENGINE             │  sensor utilization, overlap, response delay
             └─────────┬─────────┘
                       ▼
             ┌──────────────────┐
             │ RECOMMENDATION    │  Rule-based, explainable suggestions
             │ ENGINE             │
             └─────────┬─────────┘
                       ▼
             ┌──────────────────┐
             │ SECURITY AUDIT    │  Final deliverable
             │ REPORT             │
             └──────────────────┘
```

**Critical architectural decision:** the simulation engine's output is *data* (a position time-series plus a timestamped event log), never a video or a rendered frame sequence. Both the animation layer and the audit engine consume this same data independently. This decoupling is what keeps the project tractable — detection logic is implemented and validated exactly once, and both "show me what happened" (animation) and "tell me what it means" (report) are pure downstream consumers of it.

---

## 5. Facility / Blueprint Layer

The blueprint is the foundational digital twin that every other layer is built on top of.

### 5.1 Coordinate System

A flat 2D plane measured in meters, with a defined origin (typically the facility's primary gate or a corner of the plot). All positions in the system — walls, sensors, zones, entry points, the threat — are expressed as `(x, y)` pairs in this plane.

### 5.2 Facility Elements

**Walls / Obstacles**
Represented as line segments `(x1, y1) → (x2, y2)`. Walls are the single most important structural element in the blueprint because they determine line-of-sight, which in turn determines whether cameras and guards can actually detect a target that is otherwise within range and angle. Without a wall layer, "detection" degenerates into a trivial radius/angle check with no engineering credibility.

**Restricted Zones**
Represented as polygons (an ordered list of vertices), each with:
- Name
- Boundary (the polygon)
- Sensitivity level — a small ordinal scale, e.g. `Public`, `Restricted`, `Critical`

Zone sensitivity feeds directly into the risk scoring model in Section 17 — an undetected threat reaching a `Critical` zone is weighted far more heavily than one reaching a `Public` zone.

**Entry Points**
Discrete labeled points along the facility perimeter representing where a threat scenario may originate — a gate, a section of fence, an open boundary, or (for a drone) an approach direction into the airspace above the facility.

**Roads / Patrol Paths**
Line-based paths used primarily for guard movement. Optional for the MVP; becomes more relevant if ground-based or vehicle threats are added later.

### 5.3 Blueprint Construction

Two construction modes are considered:

| Mode | Description | Scope |
|---|---|---|
| **In-app 2D editor** | User draws walls, zones, and entry points directly on a blank grid canvas, with snapping to a defined real-world scale (e.g. 1 grid square = 2 meters). | **MVP** |
| **Upload & trace** | User uploads an existing floor plan or satellite image, calibrates scale by marking two points of known real-world distance, then traces facility elements over the image. | Stretch feature |

The in-app editor alone is sufficient to demonstrate the full system end-to-end and should not be blocked on the upload/trace feature.

### 5.4 Why Occlusion Is Foundational

Every downstream detection model (camera, guard, in some configurations radar) depends on a single reusable geometric primitive: **given two points, does any wall segment intersect the line between them?** This is the classic line-segment intersection problem, solvable via the standard parametric cross-product method — well within second-year scope, and not something to defer or approximate away, since it is the single feature that distinguishes this tool from "circles drawn on a map."

---

## 6. Security Infrastructure Layer — Shared Sensor Model

Before detailing individual sensor types, NETRAM defines one shared conceptual model that every sensor type implements. This avoids re-deriving detection logic per sensor and keeps the simulation engine's sensor-handling code uniform.

Every sensor, regardless of type, exposes:

- **Position** `(x, y)`
- **A detection test function** — given a target position and a simulated timestamp, returns detected / not detected
- **A detection delay behavior** — either instantaneous (continuous sensors like cameras) or interval-based (scanning sensors like radar)
- **An environmental modifier** — describes how the sensor's effectiveness changes under weather/lighting conditions (this is what makes different sensor types meaningfully different from one another, rather than just different numbers on the same shape)
- **A detection event log** — every successful detection is recorded with a timestamp, feeding the event log described in Section 14

This shared abstraction is what allows the report's "Sensor Utilization" and "Coverage Overlap" metrics (Section 16) to treat all sensor types uniformly, regardless of their individual geometry.

---

## 7. Camera Model

Covers both static CCTV and rotating PTZ cameras.

### 7.1 Parameters

| Parameter | Description |
|---|---|
| Position `(x, y)` | Camera location on the blueprint |
| Heading `θ` | Horizontal direction the camera is pointed |
| Field of View `α` | Horizontal angular width of the detection cone |
| Max Range `R` | Maximum detection distance |
| Max Detection Altitude | Flat cutoff altitude above which the camera cannot detect a target (a simplified stand-in for a true 3D vertical cone — deliberately kept as a single number rather than full vertical FOV trigonometry, since the added realism of a true 3D cone is not required by anything the report claims) |

**PTZ variant:** adds a rotation sweep — `θ` changes over simulated time, oscillating between two defined limits at a fixed angular speed, rather than remaining fixed.

### 7.2 Detection Logic

A target is detected by the camera at simulated time `t` if and only if **all** of the following hold:

1. **Range check:**
 `distance = √((x_t − x_c)² + (y_t − y_c)²) ≤ R`

2. **Field of view check:**
 `θ_target = atan2(y_t − y_c, x_t − x_c)`
 `Δθ = normalize(θ_target − θ_cam)` (wrapped to `[−180°, 180°]`)
 `|Δθ| ≤ α / 2`

3. **Line-of-sight check:**
 No wall segment in the blueprint intersects the line from `(x_c, y_c)` to `(x_t, y_t)`. This uses the same intersection primitive introduced in Section 5.4.

4. **Altitude check:**
 `altitude_t ≤ max_detection_altitude`

If all four hold, a detection event is logged at time `t`. If PTZ, `θ_cam` used in step 2 is the camera's current heading at that simulated instant, not a fixed value.

### 7.3 Explicit Scope Simplifications

- No optics, no image simulation, no computer vision — pure geometry and visibility.
- No true 3D vertical cone; altitude handling is a single scalar cutoff.
- Wall occlusion is treated as infinite-height (a wall blocks line of sight regardless of a drone's altitude relative to the wall's real height). This is a deliberate, disclosed simplification — a more accurate model would compare wall height to the line-of-sight elevation angle, but this is not required for the audit conclusions NETRAM makes and is documented here as a known limitation rather than silently ignored.
- Optional future refinement (not MVP): detection probability that decays with distance rather than a hard boolean cutoff at `R`.

---

## 8. Radar Model

### 8.1 Parameters

| Parameter | Description |
|---|---|
| Position `(x, y)` | Radar location |
| Max Range | Outer detection radius |
| Blind Zone Radius | Inner radius within which the radar cannot detect (a "cone of silence" directly above/around the unit — a genuine, well-documented radar engineering property) |
| Refresh Interval | Time between successive scans |
| Sector Angle (optional) | If modeling a directional rather than omnidirectional radar |

### 8.2 Detection Logic

A target is detected if:

1. `blind_zone_radius ≤ distance(radar, target) ≤ max_range`
2. The current simulated time coincides with a scan tick (`t mod refresh_interval == 0`, within simulation step tolerance) — this is what produces realistic delayed-detection timeline entries such as "Radar detected after 4.1 s," since the radar samples the target's position only at fixed intervals rather than continuously.
3. (If sector-limited) the target falls within the sector angle, using the same angular check as the camera model.

### 8.3 Occlusion — An Explicit Design Decision

Unlike the camera model, radar's relationship to walls is **not assumed** — it must be deliberately chosen and documented, because real radar behavior toward occlusion depends heavily on deployment context:

- For a **ground-based threat**, radar can reasonably be modeled as occluded by walls, similar to a camera.
- For an **airborne threat** (the drone case), radar is frequently mounted or angled to see over low perimeter obstacles, so it is reasonable to model it as unaffected by wall occlusion below a certain height.

NETRAM's MVP should pick one behavior per scenario type and state the assumption explicitly in the report's methodology notes, rather than silently reusing the camera's occlusion logic.

---

## 9. Additional Sensor Models

The MVP should include two or three of the following, not all — the value of the audit report comes from meaningful differentiation between sensor types, not from exhaustively modeling every possible sensor.

### 9.1 Motion Detector
A short-range, ground-focused detection model — same range/angle logic as a camera, but limited to low altitudes. Most useful once non-drone (ground) threats are introduced as a future extension.

### 9.2 Thermal Camera
Uses the identical geometric detection model as a standard camera (Section 7), but its **environmental modifier** is what makes it distinct:
- Largely unaffected by darkness (a standard camera's effective range/reliability should degrade at night; thermal should not)
- Degraded under fog or heavy rain

This inversion is what gives the coverage-overlap analysis something genuinely interesting to report — e.g., "daytime coverage is adequate, but nighttime coverage relies entirely on two thermal units near Gate B."

### 9.3 Acoustic Sensor
Modeled as an omnidirectional radius detector (similar shape to radar, without the scan-interval behavior — treated as continuous). Distinct properties:
- No line-of-sight requirement (sound propagates around some obstacles, unlike light)
- Effective range reduced by wind speed and ambient noise level, modeled as a simple multiplicative range reduction factor

---

## 10. Security Guard Model

### 10.1 Parameters

| Parameter | Description |
|---|---|
| Starting Position | Initial location |
| Patrol Route | Ordered list of waypoints the guard loops through |
| Walking Speed | Normal patrol movement speed |
| Detection Range / FOV | A short-range, wide-angle detection cone (guards are modeled as a limited-range sensor themselves) |
| Reaction Delay | Time between detecting a threat and beginning active response |
| Pursuit Speed | Movement speed once responding (may exceed patrol speed) |
| Interception Distance | Distance at which the guard is considered to have intercepted the threat |

### 10.2 Behavior State Machine

- **Patrolling:** guard moves along its patrol route at walking speed, looping indefinitely.
- **Alerted:** triggered either by the guard's own detection check succeeding, or by an external alert from another sensor (a configurable design choice — does a camera detection notify nearby guards, or must the guard detect independently? This should be explicitly decided and documented).
- **Responding:** after the reaction delay elapses, the guard moves toward the last known threat position at pursuit speed.
- **Interception:** the threat is marked intercepted when the guard's distance to the threat falls within the interception distance.

This is intentionally a simplified patrol/pursuit state machine, not a full human-behavior or pathfinding simulation — guards move in straight lines toward waypoints/targets rather than navigating around obstacles with a pathfinding algorithm, which is a reasonable and disclosed simplification for this scope.

---

## 11. Threat Entity Model

The threat system is intentionally generalized so that the architecture can later support non-drone intrusions without a redesign, even though the MVP validates only the drone case.

### 11.1 Parameters

| Parameter | Description |
|---|---|
| Entry Point | Origin, drawn from the blueprint's entry-point layer |
| Path | A straight line to a target, or an ordered list of waypoints (supports different "flight styles," e.g. direct approach vs. an evasive route) |
| Speed | Movement speed along the path |
| Altitude | Constant or path-varying height (relevant to camera/radar altitude checks) |
| Mission | The threat's objective — see below |

### 11.2 Mission Types

- Reach a specific target coordinate
- Enter a defined restricted/critical zone
- Overfly the facility (pass through without stopping)
- Loiter within a region for a defined duration

Mission type determines what counts as "success" for the Threat Success Probability metric (Section 16).

---

## 12. Threat Scenario Definition

A scenario is the concrete, simulatable input constructed by the user from the entity models above, plus environmental conditions:

- Threat type (drone, in the MVP)
- Entry point
- Target / mission
- Path or path-generation style
- Speed, altitude
- Time of day
- Weather condition (affects sensor environmental modifiers per Sections 7–9)

The scenario is the unit of input to the simulation engine — every simulation run corresponds to exactly one fully specified scenario.

---

## 13. Simulation Engine

The simulation engine is the computational core of NETRAM. It is explicitly **not** a rendering or physics engine — it is a discrete-time state evaluator.

### 13.1 Execution Loop

```
initialize simulated_time = 0
initialize threat position at entry point
initialize all guards at their starting patrol positions

while simulated_time < max_scenario_time:
    advance simulated_time by fixed step (e.g. 0.5s)
    update threat position along its path
    for each sensor in facility:
        run sensor's detection test against current threat position
        if detected: log detection event
    for each guard:
        update patrol or pursuit position per current state
        check for interception
    check termination conditions:
        - threat reached its mission target → log mission success
        - threat intercepted → log interception, end
        - max_scenario_time exceeded → log timeout
```

### 13.2 Why Discrete Time, Not Continuous Physics

Fixed time-step evaluation avoids the substantially harder problem of continuous collision/detection physics, while still producing realistic, timestamped detection and response sequences. A step size of roughly 0.5 simulated seconds is fine-grained enough for meaningful detection-time metrics without materially increasing computational cost.

### 13.3 Determinism

Given identical inputs (blueprint, sensor configuration, scenario), the simulation should produce identical output. This determinism is what makes the "Before vs. After Comparison" report section (Section 19) valid — differences between two report runs must be attributable only to configuration changes, not simulation randomness. Any intentional randomness (e.g., for the repeated-run Threat Success Probability metric) should vary only the specified scenario parameters (entry point/speed jitter), not the underlying detection logic.

---

## 14. Simulation Output (Event Log & Time-Series)

The engine's output is data, consumed independently by the animation layer and the audit engine.

### 14.1 Threat Position Time-Series
A record of the threat's `(x, y, altitude)` at every simulation step, indexed by simulated timestamp.

### 14.2 Event Log
A chronological list of discrete events, each with a timestamp and type. Representative event types:

- `SENSOR_DETECTED` (sensor ID, target position)
- `GUARD_ALERTED` (guard ID)
- `GUARD_RESPONSE_STARTED` (guard ID)
- `THREAT_ENTERED_ZONE` (zone ID)
- `THREAT_INTERCEPTED` (guard ID, timestamp)
- `THREAT_REACHED_TARGET`
- `SCENARIO_TIMEOUT`

This log is the single source of truth for every downstream metric — no metric in the audit engine reads raw simulation state directly; all of them derive from this log plus the position time-series.

---

## 15. Simulation Animation / Playback Layer

The animation is a visual replay of the recorded time-series and event log — it is generated after the simulation completes, not rendered live during computation.

**Purpose:** demonstration, debugging, and transparency/trust — allowing a viewer to visually confirm that a reported event (e.g., "Camera C4 detected after 6.8 s") corresponds to an observable moment where the threat marker visibly enters Camera C4's rendered detection cone on the blueprint.

**Explicitly not the product.** The animation exists to support trust in the report, not as a standalone deliverable. This distinction should be stated plainly in any presentation of the system, since it is easy for viewers to mistake the animation for the main output.

---

## 16. Security Audit Engine & Metrics

The audit engine is a pure data-analysis stage — it reads the event log and time-series (Section 14) and computes the following metrics, each with an explicit, inspectable formula.

### 16.1 Coverage Percentage
The facility is divided into a uniform grid of cells. A cell is "covered" if at least one sensor's detection test would succeed for a representative target placed at the cell's center (at a reference altitude).

```
Coverage % = (Covered Cells / Total Relevant Cells) × 100
```

### 16.2 Blind Spot Analysis
The direct complement of the coverage grid — uncovered cells, rendered as a heatmap overlay on the blueprint, annotated with size, location, and which restricted zone (if any) they overlap.

### 16.3 Average Detection Time
Mean of `(detection_timestamp − threat_entry_timestamp)` across sensors and/or across repeated scenario runs.

### 16.4 First Detection Source
The sensor whose `SENSOR_DETECTED` event has the earliest timestamp in a given run.

### 16.5 Sensor Utilization
For each sensor, whether it produced at least one `SENSOR_DETECTED` event across the tested scenario set. A sensor with zero contributing detections across a reasonably representative scenario set is flagged as low-value or poorly placed.

### 16.6 Coverage Overlap
Grid cells covered by more than one sensor (from the same coverage grid computed in 16.1). High overlap concentrated in one region, paired with low coverage elsewhere, is a directly reportable finding.

### 16.7 Response Delay
```
Response Delay = timestamp(THREAT_INTERCEPTED) − timestamp(earliest SENSOR_DETECTED)
```
If no interception event occurs before mission success or timeout, this is recorded as "no interception."

### 16.8 Threat Success Probability
Computed by running the same base scenario multiple times with small, defined variations (entry point offset, speed jitter). The fraction of runs in which the threat reaches its mission objective before being intercepted defines this probability.

```
Threat Success Probability = (Runs where threat succeeded) / (Total runs)
```

---

## 17. Security / Risk Score

A single composite score summarizing overall layout effectiveness, deliberately built as a disclosed weighted formula rather than an opaque output — this transparency requirement is treated as non-negotiable, since an unexplained score has no engineering credibility.

```
Risk Score = w1 × (1 − Coverage %) 
           + w2 × Normalized(Average Detection Time)
           + w3 × Normalized(Response Delay)
           + w4 × Threat Success Probability
           + w5 × Zone Sensitivity Weighting
```

Where:
- `w1..w5` are weights that sum to 1, chosen and documented explicitly (not tuned by any hidden process)
- `Normalized(...)` scales a raw time value to a `[0,1]` range using a defined reference scale (e.g. relative to the scenario's max allowed time)
- `Zone Sensitivity Weighting` increases the score if the threat's mission target was a `Critical` zone (Section 5.2)

The report must show this formula and the individual weighted terms alongside the final score, so a reviewer can verify the number rather than take it on faith.

---

## 18. Recommendation Engine

The MVP recommendation engine is entirely rule-based and deterministic — no machine learning. Every recommendation is generated by an explicit if-then rule applied to the metrics in Section 16, and every recommendation must cite the specific measurement that triggered it.

Representative rules:

| Condition | Recommendation |
|---|---|
| Contiguous uncovered region exceeds a defined area threshold, near a `Critical` or `Restricted` zone | Add or reposition a sensor near the region's centroid |
| A camera's FOV edge lies within a small angular margin of covering an adjacent uncovered cell | Suggest a small rotation of that camera (specific degree estimate, derived from the angular gap) |
| Two or more sensors' covered-cell sets overlap beyond a defined overlap threshold | Flag redundant coverage; suggest reviewing whether one asset could be reallocated |
| A sensor logs zero detections across the full tested scenario set | Flag the sensor as low-utilization; suggest repositioning or reconsidering its placement |
| Response delay for a given zone exceeds an acceptable threshold relative to zone sensitivity | Suggest adjusting a guard's patrol route or adding a closer guard waypoint |

**Design note on future extension:** an automated configuration-search feature — iteratively adjusting camera angles/positions and re-running the coverage computation to converge on an improved layout — is a legitimate stretch goal (Section 21), since it requires only repeated invocation of the existing coverage-grid function, not a trained model. True machine learning remains excluded from both the MVP and this stretch goal; see Section 22.

---

## 19. Security Audit Report

The report is the primary deliverable of NETRAM. It is generated entirely from the event log, time-series, computed metrics, and recommendation engine output — nothing in it is computed live or asserted without a traceable source.

### 19.1 Report Structure

1. **Facility Summary** — facility metadata, security configuration inventory (sensor counts/types, guard count, protected zones)
2. **Threat Summary** — scenario parameters used for the audit run(s)
3. **Detection Timeline** — chronological event list, e.g.:
   - `00:04.2 — Radar detected threat`
   - `00:07.8 — Camera C4 detected threat`
   - `00:10.1 — Guard G2 alerted`
   - `00:24.7 — Threat intercepted`
4. **Coverage Analysis** — coverage %, uncovered area breakdown, coverage distribution
5. **Blind Spot Heatmap** — visual overlay of vulnerable regions
6. **Sensor Performance** — first-detection frequency, utilization, overlap, per sensor
7. **Risk Assessment** — threat success probability, detection/response delay, zone sensitivity weighting
8. **Improvement Recommendations** — output of Section 18, each tied to its triggering metric
9. **Before vs. After Comparison** — side-by-side comparison of the original configuration's metrics against a modified configuration, once recommendations are applied

---

## 20. MVP Scope

The semester deliverable should contain, and only contain, the following:

- 2D facility editor (walls, restricted zones, entry points)
- CCTV camera model (Section 7)
- Radar model (Section 8)
- One or two additional sensor types (Section 9)
- Guard model (Section 10)
- Single drone threat entity (Section 11), single scenario at a time
- Discrete-time simulation engine (Section 13)
- Event logging and position time-series output (Section 14)
- Simulation playback/animation (Section 15)
- Coverage, blind-spot, detection-time, utilization, overlap, response-delay metrics (Section 16)
- Transparent, formula-based security/risk score (Section 17)
- Rule-based recommendation engine (Section 18)
- Automatically generated audit report (Section 19)

---

## 21. Stretch Goals & Future Extensions

Attempted only after the MVP above is stable and fully working end-to-end:

- Multiple simultaneous threats / multiple drones
- Blueprint upload-and-trace from an existing floor plan or satellite image
- Additional non-drone threat types (ground intruder, vehicle)
- Full weather-dependent simulation across all sensor environmental modifiers
- Automated configuration-search optimization (iterative sensor repositioning to improve coverage — see Section 18's design note)
- "What-if" scenario comparison tooling
- Larger-scale, multi-building digital twins

---

## 22. Explicit Non-Goals

Stated explicitly so scope creep can be checked against a written boundary throughout the semester. NETRAM is **not**:

- A military-grade counter-drone system
- A physically accurate radar simulator
- A real-time drone controller or flight system
- A computer-vision-based surveillance system
- A full human-behavior or crowd simulation
- A replacement for professional security certification or audit
- A machine-learning system adopted for its own sake

Machine learning is deliberately excluded from both the MVP and the near-term stretch goals. The recommendation engine's credibility depends on every output being traceable to an explicit rule and measurement; introducing a trained model would undermine that explainability requirement without solving a problem the rule-based engine cannot already solve at this project's scope.

---

## 23. Data Schema Appendix

High-level entity/field summary for implementation reference.

**Wall:** `{ id, x1, y1, x2, y2 }`

**Zone:** `{ id, name, vertices[], sensitivity }`

**EntryPoint:** `{ id, name, x, y }`

**Camera:** `{ id, x, y, heading, fov_angle, max_range, max_detection_altitude, is_ptz, ptz_sweep_limits? }`

**Radar:** `{ id, x, y, max_range, blind_zone_radius, refresh_interval, sector_angle? }`

**MotionDetector / ThermalCamera / AcousticSensor:** each extends the shared sensor fields (Section 6) with type-specific range/angle/environmental-modifier parameters as defined in Section 9.

**Guard:** `{ id, start_x, start_y, patrol_route[], walking_speed, detection_range, fov_angle, reaction_delay, pursuit_speed, interception_distance }`

**Threat:** `{ id, entry_point_id, path[], speed, altitude, mission_type, mission_target }`

**Scenario:** `{ id, threat, time_of_day, weather_condition, max_scenario_time }`

**SimulationEvent:** `{ timestamp, type, source_id, target_position? }`

**SimulationRun:** `{ scenario_id, position_time_series[], event_log[] }`

---

## 24. Glossary

| Term | Definition |
|---|---|
| **Blueprint** | The 2D digital twin of the facility: walls, zones, entry points, paths |
| **Detection Event** | A logged instance of a sensor successfully detecting the threat at a given timestamp |
| **Coverage Grid** | The uniform grid used to compute coverage %, blind spots, and overlap |
| **Occlusion** | Blocking of line-of-sight between a sensor and a target by a wall segment |
| **Discrete-Time Simulation** | A simulation that advances in fixed time steps rather than continuous physics |
| **Event Log** | The chronological, timestamped record of all simulation events for a run |
| **Risk Score** | The single composite, formula-based summary metric for a security configuration |
| **Rule-Based Recommendation** | A deterministic, explainable suggestion generated by an explicit condition-action rule, as opposed to a machine-learned output |

---

*End of Blueprint. This document defines the design scope for NETRAM's semester MVP and should be treated as the authoritative reference against which implementation decisions are checked.*
