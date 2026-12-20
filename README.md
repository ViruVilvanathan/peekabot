# Peekabot — Identity-aware active perception

**University of Pennsylvania · CIS 5810 Computer Vision · Fall 2026 team project**

Peekabot explores how a camera-equipped observer can retain a selected person's identity, reason about where the person may be when occluded, and recommend a new viewpoint to recover visual evidence. The December demo connects learned visual perception to **Atlas**, my spatial robotics backend.

[**Runnable code (my attributed fork)**](https://github.com/ViruVilvanathan/CIS5810-Peekabot/tree/demo) · [Original team demo](https://github.com/XinningHe/CIS5810-Peekabot/tree/demo) · [Atlas spatial backend](https://github.com/ViruVilvanathan/Robotics/tree/051e587aaa36dfe42863b3924277936d04d201c7/Atlas) · [November architecture](docs/architecture.md) · [Validation and metrics](docs/evaluation.md)

> This is Viru Vilvanathan's portfolio and contribution case study, not a separate implementation of the team project. The original public repository is [XinningHe/CIS5810-Peekabot](https://github.com/XinningHe/CIS5810-Peekabot). Its default `main` is an early detector milestone; use `demo` for the integrated December prototype. The [team commit history](https://github.com/XinningHe/CIS5810-Peekabot/commits/demo/) preserves the original authorship.

## What we built

| Layer | Implemented prototype |
| --- | --- |
| Visual perception | YOLO11n detection, ByteTrack association, OSNet appearance verification and selected-target enrollment |
| Evidence gating | Fresh, identity-approved observations enter the spatial pipeline; ambiguous or missing observations are not invented measurements |
| Spatial estimation | Operator-confirmed camera pose and approximate intrinsics project bounding-box-based evidence to an estimated floor; Atlas maintains timestamped world-frame Kalman belief and covariance |
| Scene geometry | Imported estimated point cloud and occupancy voxels, with explicit free/occupied/unknown space and footprint clearance |
| Active recovery | Short 1.5 s motion forecast, bounded 30 s estimated-demo search, visibility and arrival/travel-cost scoring, candidate rotations and reachable views around mapped blockers |
| Operator workflow | Studio live camera, 3D scene and planning map; advisory route acceptance, manual repositioning, pose reconfirmation and identity reacquisition |
| Evaluation | Exact-frame evidence, runtime diagnostics, segmented trial recordings, JSONL logs and downloadable trial bundles |

```mermaid
flowchart LR
    C["Live camera"] --> D["YOLO + ByteTrack"]
    D --> I["OSNet identity gate"]
    I --> E["Current approved evidence"]
    E --> K["Atlas ground-plane belief"]
    M["Imported voxel map + assumed camera pose"] --> K
    K --> P["Visibility + clearance-aware viewpoint planner"]
    M --> P
    P --> U["Studio advisory recovery"]
    U --> R["Manual reposition + pose confirmation"]
    R --> C
```

This is an **operator-guided research prototype**, not autonomous hardware navigation or certified safety. The imported scene, ground-contact proxy and camera pose are estimates. Moving the camera invalidates the prior spatial pose and starts a new estimated belief. Visibility scores and map-conditioned search probabilities are heuristic, not calibrated recovery probabilities.

## My contributions and team attribution

**Viru Vilvanathan** ([commit history](https://github.com/XinningHe/CIS5810-Peekabot/commits/demo/?author=ViruVilvanathan)) — recovery state machine and supervision, known-map recovery planning, spatial evidence integration, Atlas world-belief/visibility-planning interface, Studio frontend and operator workflow, runtime commissioning and recording/evaluation tooling. I also developed the separate Atlas companion backend.

**Xinning He** ([GitHub](https://github.com/XinningHe)) — [initial detector](https://github.com/XinningHe/CIS5810-Peekabot/commit/80942d6374660e34b8eaf508cb15ff3b9fc335de) and [identity-verification pipeline](https://github.com/XinningHe/CIS5810-Peekabot/commit/1343c261458b0b484ed44eb76685f5888c429b53), including [identity recovery fixes](https://github.com/XinningHe/CIS5810-Peekabot/commit/f5f7a4b2dd56266a0670d8a331084ff2a7242dd1).

**Colin** ([colin-airalux](https://github.com/colin-airalux)) — [baseline person tracking](https://github.com/XinningHe/CIS5810-Peekabot/commit/8a583cd48d7c31ca755287a1f9c6bbb2e54ee7d9), [selected-target memory](https://github.com/XinningHe/CIS5810-Peekabot/commit/bad4dd8530290beabefd28e3fd9f044fe6aa6514) and [motion prediction](https://github.com/XinningHe/CIS5810-Peekabot/commit/10be0ba161bf661dab4ae6a6951b1dd88a158965).

The upstream history also records [Chall523](https://github.com/Chall523) as the account that [merged the baseline tracking contribution](https://github.com/XinningHe/CIS5810-Peekabot/commit/20ec7d6bf570702ad008ca596e84f660f55d2c00). The entire team retains credit for the shared project; the above describes contributions supported by commit history, not exclusive ownership. We integrated existing pretrained models and algorithms, not original training of YOLO or OSNet.

## Technical evidence

| Reported evidence | What it establishes |
| --- | --- |
| 236 Python checks passed; 3 opt-in skips in historical UI/metric-depth iteration | Software contract and UI regression coverage, not a final-demo test rerun |
| 13 person detections matched across CPU and strict Apple Silicon MPS on 12 identical recorded frames | Numerical agreement across devices; not detector accuracy |
| 17 planning timestamps replayed from the Dec 5 floor-camera trial: 0 original proposals, 8 with origin adjustment, 16 with origin adjustment and multi-height visibility | Reported offline candidate-availability comparison, not physical recovery success |

Sources: [validation history](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/VALIDATION.md), [native inference commissioning](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/NATIVE_RUNTIME_VALIDATION.md), [Studio guide and replay](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/PEEKABOT_STUDIO.md). Full matched-baseline recovery rates, independently measured spatial accuracy and physical navigation performance are not established by the committed evidence.

## Demo and evolution

The original November showcase assets below illustrate the earlier supplied-map prototype; they are **not screenshots or recorded video of the December Studio**.

![Earlier dashboard design preview](assets/frontend-overview.png)
*Redrawn frontend layout based on the earlier implementation.*

[Watch the 24-second illustrative animation](assets/peekabot-concept.mp4). It uses scripted visual evidence and an actual planner route on supplied example geometry, rather than live webcam measurements.

The [December Studio guide](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/PEEKABOT_STUDIO.md) documents the integrated camera, scene, plan and recording workflow. A reviewed recording of that demo has not been added to this showcase.

## Run the original team implementation

The December 6 [demo snapshot](https://github.com/XinningHe/CIS5810-Peekabot/tree/f3fffe877aa86148a0c426c2322cc05d7e05aef0) pins [Atlas](https://github.com/ViruVilvanathan/Robotics/tree/051e587aaa36dfe42863b3924277936d04d201c7/Atlas) as a Git submodule at `vendor/robotics`. Use native Python 3.11 and Git; follow the [upstream platform setup](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/README.md) and scene-package instructions.

```sh
git clone --branch demo --recurse-submodules https://github.com/XinningHe/CIS5810-Peekabot.git
cd CIS5810-Peekabot
bash scripts/workstation.sh setup
bash scripts/workstation.sh launch
```

Open `http://localhost:8000/peekabot`. The full workflow requires a prepared scene ZIP and camera access; follow upstream instructions for the supported platforms.

For exact reproducibility, the reviewed commits are Peekabot `f3fffe877aa86148a0c426c2322cc05d7e05aef0` and Atlas `051e587aaa36dfe42863b3924277936d04d201c7`. Historical research branches are retained upstream; do not replace the pinned submodule with a floating Atlas checkout.

There is no license detected on the team repository, so public access should not be taken as a grant of unrestricted reuse or redistribution.

[GitHub profile](https://github.com/ViruVilvanathan) · [Robotics portfolio](https://github.com/ViruVilvanathan/Robotics)
