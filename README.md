# Speed-Dependent Grip Envelope in F1 26 — A Telemetry Study

A small research project modelling how much lateral/longitudinal acceleration an F1 26 car can actually use as a function of speed, from the game's own UDP telemetry.

**Author:** Hayate Kobayashi — School of Interdisciplinary Mathematical Sciences, Meiji University, Japan

## Question

Aerodynamic downforce grows with speed, so the usable acceleration limit should not be constant. How well does a simple two-parameter model describe the envelope a driver actually reaches?

## Method

- Recorded 17 laps of F1 26 UDP telemetry at 60 Hz (speed, throttle/brake, steering, accelerations, ERS state).
- Extracted the per-speed acceleration envelope from the recorded samples.
- Fitted the model **a_max(v) = a0 + c · v²**, where a0 captures the mechanical-grip limit and c · v² the downforce contribution.

## Preliminary results (11 clean laps)

- a_max ≈ **21.9 m/s² at 100 km/h**
- a_max ≈ **31.9 m/s² at 200 km/h**
- Lap-time loss on straights is largely explained by **per-lap ERS deployment differences**, not by the grip envelope itself — the model separates "the car can't" from "the battery didn't".

## Why it matters

The same pipeline powers [RaceTele](https://github.com/kyujian0101-star/racetele), a telemetry analysis app for F1 25/26 and Assetto Corsa: record → envelope fit → where did the lap time go?

## Status

Research in progress (university paper in preparation). This repository is a project showcase — data and code are not distributed here.
