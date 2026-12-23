# Ego-Lane Path Estimation from Driving Footage

A perception and planning prototype for autonomous driving. From a single front-facing video, it estimates the lane the vehicle is in, draws a path through it (including across gaps in the lane markings), flags vehicles that block that lane, and proposes a lane change when the neighbouring lane is clear.

It runs entirely on **pretrained models**, with no training or fine-tuning, on third-person GTA gameplay recordings. That makes it a test of how far models trained on real roads transfer to a very different camera view.

<!-- Add a short GIF of the raw vs stable comparison video here, for example: ![demo](docs/demo.gif) -->

## Pipeline

```mermaid
flowchart LR
    A[Video frame] --> B[CLRerNet<br/>lane boundary curves]
    A --> C[YOLO26s-seg<br/>vehicle masks]
    B --> D[Select the two boundaries<br/>around the ego car]
    D --> E[Midpoint path]
    C --> F[Vehicle in my lane?<br/>stop path before it]
    E --> F
    F --> G[Temporal stabilisation<br/>tracking, smoothing, hold]
    G --> H[Neighbour-lane check<br/>and time to contact]
    H --> I[Planner: follow, slow down,<br/>or change lane]
    I --> J[Annotated video]
```

| Stage | What it does |
|---|---|
| Lane detection | [CLRerNet](https://github.com/hirotomusiker/CLRerNet) (DLA34, CULane) predicts each lane boundary as a curve. It is trained to extend boundaries through occlusions, so dashed markings and gaps still yield a continuous line. |
| Vehicle segmentation | YOLO26s-seg (Ultralytics) gives pixel masks for cars, trucks, buses and motorcycles. The player's own car is identified as the mask covering a fixed point at the bottom centre and excluded. |
| Ego-lane path | The nearest boundary on each side of the car is selected. The path is their midpoint, rejected if the lane width is implausible or a boundary is missing. |
| Lead-vehicle check | A vehicle blocks the lane only if the **bottom strip of its mask** (where it meets the road) overlaps the lane. A truck beside you leaves the path unchanged; a car ahead stops it. |
| Temporal stabilisation | IoU-based vehicle tracking, exponential smoothing of the boundaries, a short hold through detection dropouts, a gate against sudden lane jumps, and hysteresis on the in-lane decision. |
| Lane-change planning | Time to contact is estimated from the growth of the lead vehicle's mask. If a neighbouring lane is visible and unoccupied, a smooth lane change is generated on a calibrated road plane (a homography estimated from a straight stretch). |

Observed lane paint is drawn solid and inferred stretches dashed. This is a display-only brightness check and never changes the path.

## Run on a recording

1. Open a Jupyter environment with an NVIDIA GPU and matching CUDA-enabled PyTorch and torchvision installations.
2. Place your recording at `videos/gameplay.mp4` relative to the notebook. To use an existing recording elsewhere, set the `GTA_CLIP_PATH` environment variable before launching Jupyter.
3. Open [gta_lane_path.ipynb](gta_lane_path.ipynb). Run sections 1–2 for dependencies and model downloads. In section 3, set the start time and duration for your clip.
4. Run sections 4–21 in order. Check the crop and car position in section 5. The notebook writes videos to `outputs/` and audit images to `audit/`. The final troubleshooting and webcam cells are optional.

Model files and source code are downloaded at pinned versions and verified against SHA-256 hashes. The notebook stops if a hash does not match. It also refuses to run inference on CPU.

Developed on Windows with Python 3.13 and an RTX 5060 Laptop GPU (8 GB). The two models together ran at about 13 FPS in the notebook's timing cell.

## Evaluation

The notebook includes a small audit harness rather than relying on screenshots. It samples about 40 frames (evenly spaced, vehicle-flagged and hard cases), shows the raw and stabilised pipelines side by side, and you list only the frames that are wrong (wrong path, no path, false vehicle alarm, missed vehicle). It reports pass rates with 95% Wilson intervals, separately for the evenly spaced frames, which are the fairest estimate for the clip.

The stabiliser is also compared on label-free stability metrics (path jitter, availability gaps, flag flips) so that smoother is not mistaken for more correct.

<!-- After running the audit, add a results table here, for example:
| Pipeline | Path correct (even frames) | Vehicle decision correct (even frames) |
|---|---|---|
| Raw | k/n (low-high%) | k/n (low-high%) |
| Stabilised | k/n (low-high%) | k/n (low-high%) |
-->

## Limitations

- **Open loop.** The system perceives and plans on recorded video. It does not steer or brake, so planned lane changes are not validated by driving them.
- **Domain shift.** CLRerNet is trained on dash-camera footage of real roads. Third-person game footage differs in viewpoint and rendering, and the crop of the model input has to be tuned to the camera.
- **Limited testing.** Results come from a small number of clips, mostly highway driving in light traffic.
- **Approximate geometry.** Path planning uses image-space or flat-road approximations. Time to contact comes from apparent size growth and is noisy. Road-plane calibration needs a straight stretch of road.
- **Hand-set thresholds.** The in-lane overlap, lane-width range and stabiliser settings were set by inspection, not learned.

## Next steps

- Evaluate on a second, different clip and on real-road footage.
- Label lane boundaries on a sample of frames to report lateral error in pixels.
- Convert the path into steering and braking commands, and test closed loop in a driving simulator such as CARLA.
- Fine-tune the lane model on game frames and measure the change.

## Credits and licences

- Lane detection weights: [CLRerNet](https://github.com/hirotomusiker/CLRerNet) (Apache-2.0). Inference uses a [standalone CULane implementation](https://github.com/DRTS-Lab-Edge-AI-Optimization/CLRerNet-CULane-GPU-Profiling/tree/5d855fedc216fa9314e265c4a28b2f9821293f69) (Apache-2.0).
- Vehicle segmentation: [Ultralytics YOLO](https://github.com/ultralytics/ultralytics), licensed under AGPL-3.0. See the [Ultralytics licensing terms](https://www.ultralytics.com/license) before reusing this project in other software.
- Gameplay footage is not included. Grand Theft Auto is a trademark of Take-Two Interactive / Rockstar Games, and this project is not affiliated with or endorsed by them.
