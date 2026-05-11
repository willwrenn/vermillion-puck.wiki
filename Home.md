# 1.0 Project Topic

## 1.1 Proposal Topic and Team

- **Title:** SkyWatch — Real-Time ADS-B Aircraft Surveillance and Collision Detection
- **Topic:** ADS-B Transponder
- **Team Name:** Vermillion-Puck

## 1.2 Group Members

| Name | Student # | Email | Roles |
|------|-----------|-------|-------|
| Blaise Delforce | 48021191 | s4802119@student.uq.edu.au | Raspberry Pi Setup, Collision Detection/Kalman, JSON Packet Structure + GUI |
| William Wrenn | 48024437 | s4802443@student.uq.edu.au | Zephyr BLE Comms, Aircraft Board + Speaker, Flight Controller Inputs + GUI |

## 1.3 Project Scenario

A drone operator at a regional uncontrolled airfield outside Toowoomba needs to fly a survey UAV. The airspace is shared with crop dusters, general-aviation aircraft, and rescue helicopters — none of which she can see from her ground station. Her drone does not carry an ADS-B Out transponder.

She powers on the ground unit: the SDR pulls in ADS-B broadcasts from every transponder-equipped aircraft within range, and the BLE link receives her drone's own telemetry. Both feeds land in a single Aircraft DB on the Traffic Controller Board, where the Kalman filter smooths trajectories and the collision predictor evaluates pairwise conflicts.

When a Cessna puts itself on a 14-second conflict course with her drone, the speaker sounds, the dashboard flags the conflict, and the Flight Controller GUI displays a recommended divert vector. She climbs the drone 200 ft and the conflict clears. The event is logged to the web dashboard for later review.

## 1.4 Project Proposal

**Problem.** Small operators in uncontrolled airspace have no affordable ATC situational awareness. If the user's airframe is not ADS-B-equipped — true for most drones — there is no system that fuses real cooperative traffic with the user's own position to predict and warn against conflicts.

**Proposed Solution.** A low-cost ground unit that fuses two traffic feeds: real aircraft via 1090 MHz ADS-B over SDR, and the user's own drone via BLE telemetry. Both are normalised into a single aircraft database, processed through a Kalman filter and collision predictor, and surfaced through an ATC-style GUI, audible alarm, and web dashboard.

**What is Novel.** Existing systems handle either cooperative traffic display or proprietary drone telemetry — not the fusion of both at the conflict-prediction layer. This system lets a non-transponder aircraft participate in conflict resolution against the broader cooperative airspace.

**DIKW Alignment.**
- **Data** — 1090 MHz RF signals, BLE packets
- **Information** — Decoded aircraft positions in the Aircraft DB
- **Knowledge** — Predicted trajectories, time-to-conflict, conflict geometry via Kalman filter
- **Wisdom** — Alarms, divert recommendations, and historical operational insight via dashboard

**Deliverables.** A working prototype demonstrating sustained ADS-B reception, BLE telemetry from a controllable airframe, real-time conflict prediction, audible and visual warnings, and a web dashboard archiving operational history.