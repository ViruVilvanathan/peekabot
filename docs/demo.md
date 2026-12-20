# December 2026 recorded demo library

[Project overview](../README.md) · [Project showcase](https://viruvilvanathan.github.io/peekabot/) · [Evaluation](evaluation.md)

These videos are the real clips from the December 6 Penn CIS 5810 course presentation, *Demo*, slides 4, 6, 8, 11 and 12. They are distinct from the November concept animation.

The public copies have pixelated camera panes to obscure recognizable participants; map/score/status readouts remain intact. They retain source timing and are re-encoded to H.264/MP4 with no audio. Original deck sharing links and unredacted clips are not included. No new experiment was performed to produce these excerpts.

## End-to-end (27.6 s)

[![End-to-end presentation recording](media/end-to-end.jpg)](media/end-to-end.mp4)

[Watch or download](media/end-to-end.mp4).

| Approximate clip time | Activity | Evidence boundary |
| --- | --- | --- |
| 0–6 s | Import prepared scene and inspect source point cloud/planning grid | Imported estimate, not live autonomous mapping. Setup speed adjusted in original clip. |
| 6–10 s | Confirm camera position and heading | Operator input; not continuous visual localization. |
| 10–18 s | Enroll and track target | Visible tracking; pose assumed (tracking portion sped up 1.5× in source). |
| 18–25 s | Target moves behind obstacle; loss triggers search belief and a candidate viewpoint | Estimated search and advisory route, not executed robot motion. |
| ~25–27.6 s | Target re-enters view and is reacquired | Camera remains stationary; target returns independently. |

Timings refer to the *edited presentation video*, not trial timestamps or measured system latency.

## Additional experiments

| Presentation slide | Recording | Evidence and caveat |
| --- | --- | --- |
| 4 | [Identity against distractor](media/distractor.mp4) · 8.0 s | Annotated real camera excerpt; target tracker IDs 7 → 16 → 19 while enrollment stays unchanged. Displayed cosine readouts are asynchronous UI log samples, not frame-aligned detection overlays. |
| 6 | [FOV exit left](media/exit-left.mp4) · 5.5 s | Split camera/map recording; observed → predicted/uncertain → candidate → observed. Native camera feed and map are asynchronous. |
| 8 | [Tracking in separate environments](media/cross-environment.mp4) · 16.46 s | Two recorded scenes with respective approximate maps; visible tracking, not a cross-camera identity transfer or generalization benchmark. |
| 11 | [FOV exit right](media/exit-right.mp4) · 5.875 s | Split recording of target exit, candidate availability and return; camera stationary, route advisory. |
| 12 | [End-to-end presentation demo](media/end-to-end.mp4) · 27.6 s | Edited sequence of setup, enrollment, streaming state, occlusion, proposal and independent target return. |

## Source provenance

Course presentation *Demo* (December 6, 2026; last revision December 11, 2026), original presentation video filenames:

- `04 - OSNet distractor test (annotated).mp4`
- `01 - FOV exit left.mp4`
- `02 - Cross-environment tracking.mp4`
- `03 - FOV exit right.mp4`
- `05 - Peekabot end-to-end demo.mp4`

Public copies were generated from the downloaded source clips, whose SHA-256 hashes matched their Google Drive metadata. These are presentation excerpts, not the full independently labeled trials. The actual source snapshot is [Peekabot demo](https://github.com/XinningHe/CIS5810-Peekabot/tree/f3fffe877aa86148a0c426c2322cc05d7e05aef0), with [Atlas pinned](https://github.com/ViruVilvanathan/Robotics/tree/051e587aaa36dfe42863b3924277936d04d201c7/Atlas). Raw trial bundles were not available for this refresh.

## Historical November concept material

The earlier [24-second concept animation](../assets/peekabot-concept.mp4) is AI-authored and uses scripted perception decisions with a real planner route on supplied example geometry. It is **not** a camera recording, a benchmark, or evidence of December Studio performance.

[Earlier redrawn dashboard](../assets/frontend-overview.png) · [November supplied-map architecture](architecture.md).
