# Reuse the reasoning on two other briefs

## Hivemind · traffic on an I-110 merge

**Ask first.** Are we showing a traffic run, estimating how changing a controller affects everyone at the merge, or testing camera perception? Each calls for different evidence. The prior project includes recorded SUMO motion replayed in OpenUSD and Isaac. The controlled comparisons below are proposals. They do not assert a completed policy-share campaign, a calibrated real corridor or personal ownership of policy training.

| Decision | Smallest useful route | Evidence to check |
| --- | --- | --- |
| Can someone inspect one merge? | Put the SUMO network and scene in the same local coordinate frame. Map vehicle IDs to assets, convert headings and time samples, interpolate for presentation and play recorded transforms. | Match lane placement, identity, timestamp and position at several checkpoints. Stop if an offset makes a car cross a barrier visually. |
| Does a changed controller alter traffic outcomes? | Freeze network, arrival schedule, control interval and seeds. Run matched trials in SUMO. Use TraCI if an external controller needs observations and command authority. Log actual applied actions, fallback, collisions and unfinished demand. | Compare the complete requested cohort, including departures still waiting, active, removed and completed vehicles. Report mainline and ramp burdens separately. Validate geometry and demand before making claims about Los Angeles. |
| Does appearance affect the controller? | Add a synchronized rendering path only if sensor images enter the decision loop. Timestamp sensor samples, enforce inference delays and ensure one simulator owns each actor's motion. | Test that changing an observation changes a subsequent action. Compare observed sensor conditions and timing. A visual replay cannot establish that effect. |

**Drill.** If a detector is replaced and the cars still follow identical saved trajectories, what did the experiment measure? Perception outputs can be compared against labels, but changing the detector never influenced the recorded motion. To test downstream effects, connect outputs to decisions inside the stepping loop.

[SUMO trajectories](https://sumo.dlr.de/docs/Simulation/Output/FCDOutput.html) · [TraCI control](https://eclipse.dev/sumo/docs/TraCI/index.html) · [TripInfo](https://eclipse.dev/sumo/docs/Simulation/Output/TripInfo.html) · [OpenUSD composition](https://openusd.org/release/intro.html)

## Immersive engineering review · hypothetical future use

**Ask first.** Do reviewers need a sense of scale, a verified access clearance, or an interactive procedure? Use a public sample assembly and a fictional facility. No employer data, approved software stack or mission requirements are assumed.

1. For a scale review, preserve CAD revisions and assembly tree, convert one supported part, verify a known length and compose a local stage.
2. For clearance, obtain measured clearance and tolerance references, include tools and body envelope, and check several poses. A headset demonstration alone cannot certify a clearance.
3. For a procedure, model joints, limits and state transitions. Compare with a trusted sequence and have a domain expert review deviations.
4. For delivery, evaluate a local viewer and an OpenXR path only if the target device is supported. Check scale, origin, frame time, legibility, packaging and data restrictions. A saved desktop walkthrough is the fallback when no headset is available.

**Reusable project fields** include question owner, evidence owner, input revision and date, permitted storage, device access, baseline, next experiment, pass criteria, reviewer and update triggers. Every proposed output lists which decision it can support.

[USD Exchange](https://github.com/NVIDIA-Omniverse/usd-exchange) · [OpenXR integration](https://github.com/NVIDIA-Omniverse/ovxr) · [Kit templates](https://github.com/NVIDIA-Omniverse/kit-app-template)
