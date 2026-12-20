# Visual direction and implementation

**Portfolio objective:** the first 15 seconds should establish a real computer-vision/robotics problem, a working system, what was measured, and Viru's role within a team project.

## Direction

- **Theme:** an engineering research case study, not a product landing page. Deep slate surfaces, off-white text, cyan/teal for verified evidence and routes, amber for uncertainty and the negative experimental result. The visual language follows the actual Atlas Studio UI.
- **Hero:** a montage from the December course recording: TRACK → proposed viewpoint → target reacquired. Show the camera and the spatial map together; no stock robots or fabricated lab footage.
- **Visual hierarchy:** lead with the problem and recorded video; follow with denominators, the failure result, system architecture, four evidence clips, then contributions and source links.
- **Responsive layout:** native HTML video controls, semantic figures, local media, no trackers, no external fonts or Javascript dependencies. Images are responsive, with keyboard focus and reduced-motion styles.
- **Privacy:** use separate pixelated-camera versions of the five source clips; preserve visible planning maps and logged scores. No unrestricted source deck or original unredacted footage is re-published.
- **Source transparency:** identify the edited presentation recording, estimated map and pose, and stationary-camera target return. Do not equate a viewpoint proposal with executed motion or claim the reported 3/3 as general recall/recovery accuracy.

## Repository structure

- Repository README: recruiter-readable summary with actual visual evidence and runtime source links.
- `docs/index.html` and `docs/showcase.css`: standalone project showcase (GitHub Pages, main branch /docs source).
- `docs/media/`: public redacted recordings and thumbnails; replace only with reviewed media.
- `docs/evaluation.md`, `docs/december-architecture.md`, `docs/demo.md`: traceable evidence, implementation detail, recorded-clip context.
- Original team code resides in the native CIS5810-Peekabot fork, retaining its original Git history; Atlas remains a pinned companion backend.

## Acceptance criteria

- All five video files decode; posters and local links resolve. No raw identifiable camera footage or deck sharing links committed.
- Responsive desktop/mobile page, keyboard-operable video players, no horizontal scrolling, readable chart and captions.
- Report result denominators and comparison definitions precisely; flag negative results and limitations of autonomy.
- Source links and attribution point to original commits and preserved fork. Changes are restricted to the personal showcase, not the team implementation.
