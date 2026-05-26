# Vermillion-Puck - SkyWatch

Real-Time ADS-B Aircraft Surveillance and Collision Detection System

SkyWatch is a miniature air-traffic-control demo. Two Xiao-nRF52840
boards (Zephyr RTOS) split the work between them: one acts as a
**controller** that fuses real ADS-B traffic (off an SDR + dump1090)
with a BLE-driven **simulated aircraft** the operator flies via WASD;
the other is the sim mobile node that broadcasts its position over a
custom GATT service. The controller runs a 4-D Kalman per aircraft,
a 5 Hz pairwise closest-approach collision detector, a pure-pursuit
missile sandbox, and a geometry-based diversion picker that sends
warnings back to the sim over BLE. Two PC GUIs sit on top — a PyQt6
ATC view on the controller side (map, history dashboard, MQTT +
InfluxDB sidecars), and a tkinter "pilot's view" on the sim side
with a full-screen TV-static **LOST CONNECTION** overlay on CRASH.

## Contents

- [[1.0 Project Topic]]
- [[2.0 Goals]]
- [[3.0 System Design]]
- [[4.0 Specific Features]]
- [[5.0 Implementation]]
- [[6.0 Referencing]]
