# APEX — Evolutionary Racing

## Idea
Evolve autonomous cars that learn to follow a racetrack without a manually coded steering policy.

## First playable goal
Watch successive generations improve lap performance on a 2D course.

**Likely tools:** Python, Pygame, neat-python (optional) (not installed or required by this scaffold).

## Build sequence
1. 2D track and vehicle dynamics
2. Range sensors and collision detection
3. Neural-network steering and throttle
4. Selection, mutation and training
5. Replay of best driver

## What to observe
Compare success rates across seeds and test on an unseen track.

## Model boundary
Use simplified vehicle dynamics; virtual learning success does not establish real-world driving safety.

**Status:** planned; no runnable code yet.
