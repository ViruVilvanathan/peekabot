# Peekabot — Identity-aware active perception

**University of Pennsylvania · CIS 5810 Computer Vision · Fall 2026 team project**

What should a camera-equipped robot do when it can no longer see its target?

Peekabot combines identity-aware person tracking with **Atlas**, a map-conditioned spatial backend that reasons about missing visual evidence and recommends a viewpoint for recovery. This is an operator-guided research prototype, not a claim of autonomous navigation on a physical robot.

[Project showcase](https://viruvilvanathan.github.io/peekabot/) · [Recorded demo library](docs/demo.md) · [Runnable implementation (attributed fork)](https://github.com/ViruVilvanathan/CIS5810-Peekabot/tree/demo) · [Original team repo](https://github.com/XinningHe/CIS5810-Peekabot/tree/demo) · [Atlas backend](https://github.com/ViruVilvanathan/Robotics/tree/051e587aaa36dfe42863b3924277936d04d201c7/Atlas)

![Track, propose a candidate viewpoint, and reacquire the target — actual frames from the December presentation](docs/media/story.jpg)

*Actual frames from the December demo, with camera imagery pixelated for participant privacy. The camera remains stationary during loss and return; the proposed viewpoint is advisory, and the target returns independently.*

## Watch the system

[![End-to-end December demo — import approximate map, confirm pose, enroll, lose target, propose viewpoint, reacquire](docs/media/end-to-end.jpg)](docs/media/end-to-end.mp4)

**[Watch the 28-second end-to-end recording](docs/media/end-to-end.mp4)** — prepared scene import, camera pose confirmation, target enrollment, spatial tracking, occlusion, recommended viewpoint and reacquisition. The setup/visible-tracking portions have presentation speed adjustments; the loss-to-return segment is shown at original speed.

| Recorded experiment | What it demonstrates |
| --- | --- |
| [Identity against distractor (8 s)](docs/media/distractor.mp4) | Enrolled-target identity retained despite changing ByteTrack IDs; asynchronous logged cosine scores differentiate a distractor. |
| [Field-of-view exit: left (5.5 s)](docs/media/exit-left.mp4) | Transition from observed target to missing/predicted or uncertain search, candidate route, then return. |
| [Field-of-view exit: right (5.9 s)](docs/media/exit-right.mp4) | Corresponding loss/return sequence with estimated search and proposed route. |
| [Tracking in separate environments (16.5 s)](docs/media/cross-environment.mp4) | Visible tracking in two distinct environments, with approximate scene maps and assumed pose. Not cross-camera re-ID. |

All five are actual presentation recordings; only the camera panes are coarsely pixelated for privacy, while the system's map, state and score readouts are preserved. See the [clip descriptions and provenance](docs/demo.md).

## Experimental evidence

| Reported metric | Result | Scope |
| --- | --- | --- |
| Target re-identification | **3/3 scenarios regained enrolled-target MATCH** | Maximum gap between MATCH observations: 4.04 s. Small, recorded subset; not general recovery accuracy. |
| Viewpoint proposal | **3/3 final trials produced a plan** | Mean loss-to-proposal 1.41 s. Not travel or reacquisition time. |
| Viewpoint quality | **+16.3–88.8 percentage points** | Modeled visibility gain, not measured improvement in detector performance. |
| Motion prediction | **143 px vs 96 px hold-last** | Mean residual against return detection center; motion extrapolation was worse than the stationary baseline. |

Source: December 6 CIS 5810 final presentation, slide 13. These experiments used different metric-specific subsets. The motion prediction comparison is not against independent ground-truth hidden trajectories. [Full evaluation and evidence caveats](docs/evaluation.md).

![Animated actual field-of-view exit right trial, with camera pixelation, search belief and candidate route](docs/media/recovery-preview.gif)

*Actual short trial excerpt: the proposed cyan route and search visualization update, then tracking returns. The view is stationary; no route is executed.*

## How it works

```mermaid
flowchart LR
    C["Live camera"] --> D["YOLO11n + ByteTrack"]
    D --> I["OSNet + identity gallery"]
    I --> E["Fresh, verified observation"]
    E --> K["Atlas ground-plane belief"]
    M["VGGT-derived scene + corrected voxels + assumed pose"] --> K
    M --> P["Visibility / travel-cost ranking"]
    K --> P
    P --> U["Advisory route · Studio"]
    U --> R["Operator repositions and confirms pose"]
    R --> C
```

- **Identity:** a tracker association is not persistent person identity. A selected gallery gates fresh evidence, including when a person returns under a changed track ID.
- **Spatial belief:** an approximate camera pose, bounding-box-based depth proxy and estimated scene geometry support world-frame belief and motion prediction. Missing detections are not fabricated observations.
- **Viewpoint selection:** after sustained loss, the search distribution is updated using modeled detectability; candidate views are ranked by visibility gain minus a travel/orientation cost, constrained by estimated occupancy and clearance.
- **Recovery supervisor:** TRACK → COAST → PLAN → MOVE → VERIFY → TRACK, with bounded deadlines, rejection, stale-route invalidation and LOST fallback. The operator is the actuator.

[December architecture, methods, system boundaries](docs/december-architecture.md) · [Historical November prototype](docs/architecture.md).

## Contributions

This is **Viru Vilvanathan's portfolio case study of a shared Penn team project**, not a separate implementation and not sole authorship.

- **Viru Vilvanathan** ([commits](https://github.com/XinningHe/CIS5810-Peekabot/commits/demo/?author=ViruVilvanathan)): recovery supervisor, known-map recovery planning, spatial evidence integration, Atlas world-belief/visibility-planning interface, Studio frontend and operator workflow, runtime commissioning, recording and evaluation tooling; developed the separate Atlas companion backend.
- **Xinning He** ([GitHub](https://github.com/XinningHe)): [initial detector](https://github.com/XinningHe/CIS5810-Peekabot/commit/80942d6374660e34b8eaf508cb15ff3b9fc335de), [identity-verification pipeline](https://github.com/XinningHe/CIS5810-Peekabot/commit/1343c261458b0b484ed44eb76685f5888c429b53) and [identity recovery fixes](https://github.com/XinningHe/CIS5810-Peekabot/commit/f5f7a4b2dd56266a0670d8a331084ff2a7242dd1).
- **Colin** ([colin-airalux](https://github.com/colin-airalux)): [baseline tracking](https://github.com/XinningHe/CIS5810-Peekabot/commit/8a583cd48d7c31ca755287a1f9c6bbb2e54ee7d9), [selected-target memory](https://github.com/XinningHe/CIS5810-Peekabot/commit/bad4dd8530290beabefd28e3fd9f044fe6aa6514) and [motion prediction](https://github.com/XinningHe/CIS5810-Peekabot/commit/10be0ba161bf661dab4ae6a6951b1dd88a158965).

The upstream history also records [Chall523](https://github.com/Chall523) as the account that [merged the baseline contribution](https://github.com/XinningHe/CIS5810-Peekabot/commit/20ec7d6bf570702ad008ca596e84f660f55d2c00). See the [complete upstream commit history](https://github.com/XinningHe/CIS5810-Peekabot/commits/demo/); credit is not exclusive. We integrated pretrained YOLO11n, ByteTrack, OSNet and VGGT — we did not train these models or invent the original algorithms.

## Run the team implementation

This showcase contains the case study and recorded evidence. The **native GitHub fork** preserves the shared implementation and authorship; its `main` is an early detector milestone. Use `demo`:

```sh
git clone --branch demo --recurse-submodules https://github.com/ViruVilvanathan/CIS5810-Peekabot.git
cd CIS5810-Peekabot
git checkout f3fffe877aa86148a0c426c2322cc05d7e05aef0
git submodule update --init --recursive
bash scripts/workstation.sh setup
bash scripts/workstation.sh launch
```

Open `http://localhost:8000/peekabot`. Native Python 3.11, a prepared scene ZIP, model dependencies and camera access are needed; see the [upstream platform setup](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/README.md) and [Studio workflow](https://github.com/XinningHe/CIS5810-Peekabot/blob/f3fffe877aa86148a0c426c2322cc05d7e05aef0/docs/recovery/PEEKABOT_STUDIO.md). Atlas is pinned at `051e587aaa36dfe42863b3924277936d04d201c7`.

No license was detected in the original team repository; public access is not a grant of unrestricted reuse or redistribution.

## Next experiment

Calibrate pose and depth, compare improved map-constrained motion against hold-last, and close the control loop on a mobile robot. Run matched stationary and active-view trials and measure independently correct identity, reacquisition time and travel distance. The present demo proposes new viewpoints but does not validate autonomous execution, calibrated localization or measured causal recovery benefit.

[GitHub profile](https://github.com/ViruVilvanathan) · [Robotics portfolio](https://github.com/ViruVilvanathan/Robotics)
