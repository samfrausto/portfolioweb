# A warehouse with people and an ML-guided forklift

**Given** — CAD models and the opportunity to visit an operating warehouse. People and an ML-guided forklift share the space. **Unknown** — which CAD, the desired decision, which part uses ML, access to software and logs, acceptable error, and what the site can authorize. Visiting a site alone does not give us those answers.

## The first minute

> “What decision should the twin help you make? If you want to see whether a new dispatch rule improves throughput without making pedestrian interactions worse, I'd start with one blind intersection and the route feeding it. I'd also want to know what the forklift's ML actually controls. A perception model, a route planner and a full driving policy need different tests. I'll assume there's a controller we can connect, then show how I'd adapt if we only get logs.”

Sketch three parallel sources feeding two experiments.

```
Design + site measurements   →  as-built geometry + verified asset identities
Controller + vehicle tests   →  sensor, steering, braking and load response
Shift records + observations →  arrivals, jobs, dispatch rules and worker paths
                                    ↓
    Local interaction test in Isaac Sim ↔ production software if accessible
                       ↓ measured time distributions, failure cases
    Shift model of jobs, queues and resources → policy comparison
                       ↓
    Compare to a held-out shift and site measurements → revise or expand
```

## What to bring back from the site

| Evidence | Collection plan | What it changes |
| --- | --- | --- |
| Installed geometry | Ask for CAD revisions and assembly units. Survey stable anchors, rack corners, stop lines, slopes, overhangs and sightlines. Withhold independent checks. | Detect changes, establish scale and decide where high-resolution capture matters. |
| Appearance | Calibrated views at the forklift sensor height, under representative lighting, with time and mounting information. | Reconstruct only what affects the camera or lidar task. A dispatch-only question may need no splats. |
| Vehicle | Get dimensions including the forks and loads, steering limits, mass, mast, sensor placement, action interface, latency and approved recorded stopping tests for loaded and unloaded states. | Distinguish a visual forklift model from a vehicle whose response can be tested. |
| People | Collect authorized, de-identified crossing counts, routes, variability, waits, visibility and shift patterns. Use scripted variations for rare hazards in simulation. | Separate repeatable stress scenarios from observed behavior frequencies. |
| Operations | Request timestamped jobs, origin and destination, pickup and drop, dispatch, shift schedule, dock capacity, charging and disruptions. | A 3D animation cannot predict throughput without work demand and service rules. |

## Building and testing each part

1. **Establish the baseline.** Record today's dispatch rule, task arrival patterns, route times, queues and observed interactions. Pick a held-out shift before tuning. Agree on clearance, timing, operational and safety-related acceptance criteria with the people responsible. No universal thresholds.
2. **Use the CAD first.** Test a representative assembly with usd-convert-cad. Inspect tessellation, hierarchy, units, missing links and materials. Register a targeted survey to stable structures. Review deviations against independent measurements. Keep design, measured placement, visual detail, overrides and experiments in distinct OpenUSD layers. Reuse referenced rack assets.
3. **Model physical interactions.** Build static colliders for floors and racks, movable bodies for pallets and a steerable articulated vehicle with a mast when relevant. Check wheelbase, steering radius, clearance under forks, stopping curves and contacts. A single convex hull around shelving can close a real opening. Test a low-speed pass, a contact and a fork insertion before adding a policy.
4. **Decide how the forklift is controlled.** With an existing system, feed it equivalent observations through its supported interface. ROS 2 is one option. Advance physics, sample time-stamped observations, run inference and planning, apply steering and speed or actuator commands, then observe the changed state. Assign one clock and one authority per state. Model inference and actuation delays. Keep simulator ground truth in the evaluator. If only logs exist, replay and measure agreement with the recording. Use a clearly labeled substitute for exploratory tests. If training is the assignment, separately consider Isaac Lab and a held-out policy evaluation.
5. **Represent workers.** Start with a scripted crossing at a measured location. Vary arrival time, walking pace, line of sight and hesitation. Use Isaac Sim actor tooling when its behavior model fits. Check that visibility, collision and event detection behave as expected. Add a reactive pedestrian model only if the decision depends on mutual response. Never infer field event frequency from hand-picked stress tests.
6. **Connect operations.** A discrete-event model can assign jobs and enforce resource capacity with a shift clock. Use measured journey and service distributions conditioned on route, load and congestion. For selected contested segments a synchronized simulator can return realized trip times and outcomes. Count each travel duration once. Start with offline exchange before attempting live co-simulation.
7. **Compare and challenge.** Hold layout, job arrivals and random seeds fixed while changing one policy. Report completed jobs, unfinished demand, queue percentiles and blocked time alongside minimum separation, time to collision where defined, missed stops, contacts and nuisance stops. Split by load, congestion, shift and occlusion. Compare with reference measurements and traces that were not fitted. A simulation is one source of engineering evidence, never sole authorization to operate around people.
8. **Maintain the twin.** Define rack and asset IDs, timestamps, change detection, update owner and evidence expiry. A stable asset that disappeared from view is unobserved until confirmed removed. Track capture hours, compute, hand corrections, import failures, data access and time to repeat on a second aisle.

## Try to break the plan

| Change | What changes in the workflow |
| --- | --- |
| Only CAD and no site visit | Make a design study, mark as-built dimensions and behavior unverified. |
| Only 30 minutes on site | Prioritize independent anchors, blind corner, sensor mount, turn envelope and existing logs. Skip a facility-wide scan. |
| Only video of pedestrians | Build replay or a bounded scripted test. Do not claim interactive response or real incident rates. |
| No access to the controller | Run a surrogate with explicit assumptions. Keep production policy evaluation blocked. |
| No current shift data | Analyze sensitivities across proposed demand ranges. No site-specific throughput forecast. |
| The forklift passes through a rack | Inspect active collision shapes, masks, units, transforms and commanded motion versus teleportation. Reproduce with one rigid body. |
| The question is only shift throughput | Start with process and travel times. Add detailed physics where waiting, contact or perception changes those times. |

**Why this is grounded**
NVIDIA's [industrial reference architecture](https://docs.omniverse.nvidia.com/arch-diagrams/latest/ref-arch-diagrams/factory-dt-diagram.html) separates geometry, simulation data and live operations. The [Halos example](https://docs.nvidia.com/halos/outside-in-safety/testing/sil/overview) runs a distinct outside-in sensing and decision system with simulated workers and forklifts. It is an architectural precedent. Your installed control software still needs its own interface. See [ROS 2 time](https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_series/tutorial_ros2_clock.html), [actor generation](https://docs.isaacsim.omniverse.nvidia.com/latest/action_and_event_data_generation/index.html), [physics setup](https://docs.isaacsim.omniverse.nvidia.com/latest/physics/simulation_fundamentals.html), [SimReady runtime evaluation](https://nvidia.github.io/simready-foundation/latest/guides/evaluate/overview.html) and [SimPy resource queues](https://simpy.readthedocs.io/en/stable/topical_guides/resources.html).

## Rehearse the closing

> “My first demonstration would cover one pickup, one blind crossing and one drop. I'd show the forklift stopping and the resulting delay reaching the job queue. Then I'd change one assumption, like controller access or visibility, and explain which conclusions still hold. Before scaling, I'd compare the movement against independent vehicle traces and the operating model against a shift I kept out of calibration.”

This describes a proposed experiment. No forklift simulation, policy evaluation or field measurement has been run in this project.
