# December integrated architecture

[Project overview](../README.md) · [Recorded demos](demo.md) · [Evaluation](evaluation.md)

The research question is whether an observer can retain a target's identity beyond momentary detections, reason about a missing target relative to scene geometry, and suggest a useful next observation.

## System boundary

**Peekabot** owns detector, tracker, selected-target identity, live pipeline and recovery supervision. **Atlas** supplies the spatial belief, geometry-conditioned detectability, occupancy and viewpoint utility. Studio connects the layers in an operator-facing workflow. The camera is not a verified localized mobile robot; the operator imports the scene, confirms an approximate camera pose, and would execute any proposed movement manually.

| Component | Implementation / evidence |
| --- | --- |
| Detection and association | YOLO11n person detections; ByteTrack association. |
| Identity gate | OSNet embeddings and gallery cosine similarity, accepted only when confident and unambiguous. Example: track ID 11 → 14, same enrolled UID, 4.04 s between MATCH observations, 0.801 return cosine similarity (presentation slide 3). |
| Motion and evidence | Only current approved evidence updates recent visual motion history; fit recent verified centers. World position estimated via assumed target width/box width, camera intrinsics and pose. Scene-conditioned ground-plane Kalman belief and covariance. |
| Scene estimate | Multi-view walkthrough → VGGT point cloud → manually corrected geometry → voxel occupancy grid. Free, occupied and unknown differ; visibility and reachability are evaluated against estimates. |
| Search | Bounded 1.5 s short-horizon motion forecast and 30 s demo search. Missed detections remove or down-weight detectable cells, renormalize supported belief. Not a calibrated search posterior. |
| Viewpoint selection | Sample reachable camera poses; rank by modeled visibility and travel/orientation time. Candidate availability in replay is not actual execution. |
| Studio | Live camera, source cloud, 3D cutaway, map, route guidance and trial recordings. Confirmed camera pose must be refreshed if repositioned. |

![Actual Studio scene inspection screen from December presentation](media/scene.jpg)

## Supervisor design

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> VERIFY: Enrollment
    VERIFY --> TRACK: Repeated accepted identity
    TRACK --> COAST: Missing or ambiguous observation
    COAST --> VERIFY: Candidate reappears
    COAST --> PLAN: Sustained loss
    PLAN --> MOVE: Feasible candidate route
    PLAN --> LOST: Expired or infeasible recovery
    MOVE --> VERIFY: Candidate appears
    MOVE --> PLAN: Pose change invalidates old route
    MOVE --> LOST: Expired recovery
    VERIFY --> LOST: Recovery deadline
    LOST --> VERIFY: New enrollment
```

Rejected verification returns to its prior recovery context; reaching a suggested pose is not proof of correct target identity. Early return avoids unnecessary movement. Safety-critical physical navigation is not established by this prototype.

## Model and heuristic summary (course presentation)

- Approximate depth: Z = f_x W / w_px, where W is assumed person width, w_px is observed box width, f_x is focal length in pixels. Projection into the world uses an estimated pose, and independent depth accuracy was not measured.
- Motion: recent verified center history is fit to a constant-velocity estimate. The small presentation evaluation showed mean return-center residual of 143 px versus 96 px hold-last; return detected center is not ground-truth hidden position.
- Miss evidence: presentation describes a Bayesian-style miss update with weight 0.85, p(x | miss) proportional to p(x) × (1 − 0.85 d(x)), renormalization and exclusion of fully detectable cells. d(x) is modeled detectability.
- Pose utility: visibility gain ΔD(q) − 0.025 T(q), with travel/orientation time T(q) in seconds. Select the highest positive feasible score. The coefficients are tuned, not calibrated.

## Implementation references

- [Original team implementation, pinned December demo](https://github.com/XinningHe/CIS5810-Peekabot/tree/f3fffe877aa86148a0c426c2322cc05d7e05aef0).
- [Studio user workflow and replay](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/PEEKABOT_STUDIO.md).
- [Native runtime validation](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/NATIVE_RUNTIME_VALIDATION.md).
- [Atlas backend, pinned submodule](https://github.com/ViruVilvanathan/Robotics/tree/051e587aaa36dfe42863b3924277936d04d201c7/Atlas).
- Algorithms credited in the course presentation: Ultralytics YOLO11, Zhang et al. ByteTrack (ECCV 2022), Zhou et al. OSNet (ICCV 2019), Wang et al. VGGT (CVPR 2025); related probabilistic sensor planning by Ye & Tsotsos (CVIU 1999). These are integrated methods, not models newly trained by the team.

Historical [November prototype](architecture.md) documents the earlier supplied-map baseline; do not use it to infer the December spatial implementation.
