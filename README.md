# What Is SkyMatrix?

**Physics-based simulation and synthetic data for autonomous flight**

SkyMatrix is a simulation platform we’re building for engineers and researchers who develop flight algorithms for drones and electric vertical takeoff and landing (eVTOL) aircraft. We want teams to be able to give two versions of an algorithm the same difficult flight and compare how they respond.

## What works today

Our pre-release prototype can load a 3D scene, schedule a flight task, simulate the flight and export data from the run. This repository contains experiment designs. The simulator and SDK are not available for download here.

## Flight Lab 01 / A bridge inspection in a crosswind

Imagine a drone inspecting a bridge. A gust pushes it sideways. After a controller update, the drone stays closer to its route. Did the controller improve, or was the second gust weaker?

Here’s a proposed test. Keep the aircraft, starting state, route, target speed and inspection corridor fixed. Trigger the same gust at the same point along the route in both windy runs.

| Controller | Calm air | Matched gust |
| --- | --- | --- |
| Original | A1 / Baseline | A2 / Wind response |
| Revised | B1 / Check for regressions | B2 / Compare with A2 |

Compare peak lateral deviation and total time outside the corridor over the same segment. Flag any incomplete run separately. The table describes a test plan. It contains no measured results.

[View the experiment card and blank results sheet](experiments/01-bridge-crosswind.md)

## What we’re building next

We’re working on multi-agent training and calibration against real flight data. Flight replay and comparison reports are on our roadmap. Longer term, we want to study how a decision by one aircraft affects others sharing the same airspace.

## Propose a scenario

What flight condition do you struggle to repeat? Go to **Issues → New issue → Flight scenario proposal**. Describe the task, the condition you would change and the metric you would trust. Please leave out precise locations, customer names and private logs.

Maintained by Superstring Leap Limited, Hong Kong.
