# Lane detection and path planning in GTA gameplay

This computer vision project uses recorded GTA gameplay to estimate the player’s lane and draw a proposed path. It combines lane boundaries from CLRerNet with vehicle masks from Ultralytics YOLO to distinguish a vehicle ahead from one in the next lane.

The notebook compares raw and temporally stabilised paths. It shortens the path when a vehicle blocks the lane and, when road-plane calibration succeeds, checks whether a proposed lane change has enough clearance. The output is an annotated video with a path and a suggested action.

## Run on a recording

1. Open a Jupyter environment with an NVIDIA GPU and matching CUDA-enabled PyTorch and torchvision installations.
2. Place your recording at `videos/gameplay.mp4` relative to the notebook. To use an existing recording elsewhere, set the `GTA_CLIP_PATH` environment variable before launching Jupyter.
3. Open [gta_lane_path.ipynb](gta_lane_path.ipynb). Run sections 1–2 for dependencies and model downloads. In section 3, set the start time and duration for your clip.
4. Run sections 4–21 in order. Check the crop and car position in section 5. The notebook writes videos to `outputs/` and audit images to `audit/`. The final troubleshooting and webcam cells are optional.

## Models and implementation credits

- Lane detection weights come from [CLRerNet](https://github.com/hirotomusiker/CLRerNet). The notebook loads them using the [standalone CULane inference implementation](https://github.com/DRTS-Lab-Edge-AI-Optimization/CLRerNet-CULane-GPU-Profiling/tree/5d855fedc216fa9314e265c4a28b2f9821293f69).
- Vehicle segmentation uses [Ultralytics YOLO](https://github.com/ultralytics/ultralytics). See the [Ultralytics licensing terms](https://www.ultralytics.com/license).
