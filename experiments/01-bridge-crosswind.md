# Flight Lab 01 / Bridge inspection in a crosswind

**Status**  Proposed simulation experiment. Use this worksheet to plan the comparison and record your own observations.

## Question

Does a revised controller reduce sideways drift under a matched gust without making calm-air tracking worse?

## Before the runs

- Define the inspection segment, its centreline and the allowed lateral distance on each side. Set the corridor width before comparing controllers.
- Fix the simulated aircraft, initial state, reference path, target speed, environment, logging interval and any random seed. Record both controller versions.
- Define the wind direction, peak speed, rise time and duration. Trigger the gust at one fixed route marker. Use the same wind profile for both windy runs.
- Define what counts as a completed inspection. Keep partial runs visible and record why they stopped.

## Blank run sheet

| Run | Controller | Wind | Completed? | Peak lateral error (m) | Time outside (s) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| A1 | Original | Calm | | | | |
| B1 | Revised | Calm | | | | |
| A2 | Original | Gust | | | | |
| B2 | Revised | Gust | | | | |

## How to read the sheet

Measure the largest absolute horizontal cross-track error within the segment. Add up the time intervals when the aircraft is outside either lateral boundary. Record the timestamp convention, sampling interval and how you handle crossings between samples. Mark missing measurements as unavailable, never zero.

Compare A2 with B2 for the wind response and A1 with B1 for calm-air regressions. If one metric improves while the other worsens, explain which matters more for this task. Check completion before ranking the runs. Treat these four runs as an initial comparison. Use matched pairs with different gust strengths or onset points to test whether the result holds.

[Back to the project overview](../README.md)
