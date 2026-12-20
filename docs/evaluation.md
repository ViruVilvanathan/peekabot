# Metrics and validation

[Project overview](../README.md) · [Recorded clips](demo.md) · [December architecture](december-architecture.md)

## December final presentation results

Source: CIS 5810 Computer Vision team presentation *Demo*, December 6, 2026, revised December 11, slide 13 ("Experimental results"). The source reports evaluation subsets per metric; do not combine them into a single success rate. Details have been transcribed from the presentation, not independently recomputed from raw logs.

| Metric | Reported result | Interpretation and denominator |
| --- | --- | --- |
| Re-identification | 3/3 scenarios regained enrolled-target MATCH; maximum 4.04 s between MATCH observations | Three scenarios in the reported subset; MATCH gap includes disappearance time. Not independently labeled correct-recovery accuracy. |
| Viewpoint proposal | 3/3 final trials produced a plan; 1.41 s mean loss-to-proposal | Three final viewpoint trials; no claim of physical motion or time-to-reacquisition after movement. |
| Viewpoint quality | +16.3–88.8 pp modeled visibility gain | Planner-estimated gain. Range from reported proposals; slide does not specify additional sample count or externally measured visibility. |
| Motion prediction | 143 px mean return-center residual vs. 96 px hold-last | Motion estimate worse than stationary baseline; relative to return detection center, not ground-truth hidden target. Sample count not disclosed on that slide. |

Selected individual examples (different subsets; not additional independent rates):

- FOV exit (slide 3): tracker ID 11 → 14, same enrolled target UID, 4.04 s MATCH gap, return cosine score 0.801.
- Short occlusion (slide 5): 1.14 s between matches; forecast center residual 132 px vs 40 px for hold-last relative to next detection center.
- Annotated distractor clip (slide 4): tracker IDs 7 → 16 → 19, same enrollment; logged cosine summaries are asynchronous, not frame-aligned. This is qualitative evidence, not a distractor false-accept rate.

The edited end-to-end clip (slide 12) shows a fixed camera, proposed new viewpoint and target return independently. This establishes the operator-guided pipeline's example behavior, not a demonstrated mobile robot control loop or evidence that moving caused recovery.

## Source-reported engineering checks (separate from presentation experiments)

| Check | Reported result | Interpretation |
| --- | --- | --- |
| Historical UI/metric-depth iteration | 236 Python checks passed, 3 opt-in skips | Source-reported software testing, not a rerun of the December demo suite. |
| CPU vs strict MPS | Matched all 13 person detections over 12 identical recorded frames | Device agreement, not detector accuracy. |
| Floor-camera offline planning replay | 17 timestamps: 0 original, 8 adjusted-origin, 16 adjusted-origin + multi-height visibility proposals | Reported candidate-availability comparison, not physical recovery success. |

Sources: [validation history](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/VALIDATION.md), [native runtime validation](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/NATIVE_RUNTIME_VALIDATION.md), [Studio guide](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/PEEKABOT_STUDIO.md).

No fresh full implementation test suite or independent ground-truth recovery trial was run for this portfolio refresh. Public clips are redacted presentations, not original trial bundles.

## Next validation campaign

The motion baseline failed to improve observed return-center residual in the reported comparison. That gives a concrete next experiment: use calibrated camera/depth, map constraints and uncertainty; compare frozen identical-anchor motion predictions against hold-last and verify future box centers separately from system predictions.

For recovery, use matched active-view versus stationary conditions:

| Measurement | Definition |
| --- | --- |
| Correct recovery | Independently correct current MATCH + TRACK after true loss and subsequent opportunity to observe |
| Loss-to-confirmation | First correct confirmation minus independently annotated disappearance |
| Visible-to-confirmation | First correct confirmation minus independently annotated first reappearance |
| Recovery @ 5/10/20/30 s | Correct confirmation within deadline after disappearance; report evaluable counts, including failures |
| Wrong confirmation | Independently incorrect MATCH + TRACK after loss |
| Prediction residual | Frozen predicted vs independently annotated future box center; compare hold-last |
| Spatial accuracy | Independent measured target location and camera pose error |
| Travel distance / time | Executed physical path and time, not proposed route length |
| Runtime | Processed frames per capture/media second; p50/p95 overlay-log latency, separately from sensor-to-display latency |

Plan at least three trials per condition for a pilot: continuous visibility, short occlusion, long occlusion, reversal and distractor while absent. Freeze scene, target, camera, thresholds and weights; use one designed loss interval per trial. Independent review labels must remain separate from the pipeline output. Retain failures and interrupted trials; right-censor trials ending before a deadline; report evaluable counts and Wilson 95% intervals rather than overinterpreting small samples.

The implementation records clean processed frames, rendered overlay, frame metadata, events, run manifest and configuration/model/source fingerprints. It records frames consumed by the pipeline, not every webcam sensor frame. Overlay-log latency is not sensor-to-display latency; media FPS is not processing throughput.

The earlier November concept animation illustrated a supplied-map route with scripted perception, and is excluded from experimental evidence.
