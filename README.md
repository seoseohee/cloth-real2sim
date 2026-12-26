<div align="center">

# Real2Sim: Cloth Physics from a Phone Video

**We film a cloth with a phone, then find the physics that makes a simulated cloth move the same way.**

![MuJoCo](https://img.shields.io/badge/MuJoCo-4.0.1-0B5C97?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-pretrained_models-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Git LFS](https://img.shields.io/badge/Git_LFS-required-6B6B6B?style=flat-square&logo=gitlfs&logoColor=white)

[Results](#results) · [Pipeline](#pipeline) · [Our Code](#our-code) · [Limitations](#limitations) · [Files](#files)

<br>

<img src="assets/demo.gif" alt="Simulated cloth mesh drawn over the phone video" width="440">

<sub>Orange: simulated cloth. Green: points tracked in the video. Blue: corners held by the hands.</sub>

</div>

## Overview

The input is one flat photo of a cloth, its size measured with a ruler, and one RGB video of two hands moving it. No depth camera is used. The output is two physical values for the simulator:

- **Air drag**, which decides how quickly the cloth stops swinging
- **Bending stiffness** (Young's modulus), which decides how much it folds

This is Team T02's work for Deep Learning Assignment 02.

## Results

| | Value |
|:---|:---|
| **Air drag** | **0.34** N·s/m³ (per m² of cloth) |
| **Young's modulus used** | **10⁵ Pa**, with no upper bound found between 10² and 3.2 × 10⁵ Pa |
| **Mean distance, video to simulation** | **20.9 mm** on fit frames, **21.5 mm** on held-out frames (38 × 38 cm cloth) |
| **Synthetic check, air drag** | ✅ found 1.89 for a true value of 1.5 (must be within 2×) |
| **Synthetic check, stiffness** | ✅ upper bound 1.5 × 10⁵ Pa lies above the true 2 × 10⁴ Pa |
| **Function tests** | ✅ 13 of 13 passed |

The first 28.7 s of the video were used for fitting. The remaining 15.3 s were held out.

<div align="center">
<img src="assets/real2sim_figure.png" alt="Pipeline, overlays, loss curves, and synthetic check" width="900">
</div>

**Figure 1. The video favors an air drag near 0.34 but leaves the stiffness open.** (a) Pipeline. The open point in the 3-D view is a corner whose depth fell on the wall behind it. The last picture comes from the synthetic take. (b) Simulated cloth over the video at four times. At 22 s and 33 s, some tracked edge points sit on the wall instead of the cloth. (c, d) Mean distance between tracked and simulated points for eight values of each parameter. The band in (d) starts at the mean of the three lowest fit losses. (e) One synthetic video with known physics. Shaded ranges count as a pass.

## Pipeline

| Step | What happens | Tool |
|:---|:---|:---|
| 🧵 **Mesh** | Turn a flat photo and ruler measurements into a 2 cm triangle mesh | Grounding DINO, SAM 2.1 |
| 📷 **Calibrate** | Get the camera parameters from a checkerboard video (error 0.14 px) | OpenCV |
| ✂️ **Segment** | Find the cloth and its four corners | [Grounding DINO](https://huggingface.co/IDEA-Research/grounding-dino-tiny), [SAM 2.1](https://huggingface.co/facebook/sam2.1-hiera-small) |
| 📍 **Track** | Follow 121 points through 1,320 frames | [CoTracker3](https://github.com/facebookresearch/co-tracker) |
| 📏 **Depth** | Estimate the depth of every frame | [Depth Anything V2](https://huggingface.co/depth-anything/Depth-Anything-V2-Metric-Indoor-Base-hf) |
| 🧊 **Lift** | Move the points to 3-D: fix the depth scale with the known cloth size, and gravity with vertical lines in the scene | Our code |
| 🌬️ **Fit** | Simulate many cloths and keep the values that match the video | [MuJoCo](https://github.com/google-deepmind/mujoco), our code |

## Our Code

The notebook framework and the `r2s/` and `sim/` modules were provided by the course and are not included here. We wrote these seven functions, all in the notebook:

| Part | Function | Purpose |
|:---|:---|:---|
| Lift to 3-D | `backproject` | Convert a pixel and its depth to a 3-D point |
| | `per_frame_scale` | Correct the depth scale of each frame using true edge lengths |
| | `floor_frame` | Build a world frame from the floor plane |
| Fit | `frame_loss` | Mean distance over visible points in one frame |
| | `episode_loss` | Average loss over the selected frames |
| | `curve_min` | Find the lowest point of the air drag curve with a parabola |
| | `upper_bound` | Find where stiffness starts to disagree with the video |

We also added a step that fits stiffness with a 37 cm edge between the hands, because the fingers cover part of the 38 cm edge.

## Limitations

- **Stiffness is not determined by this video.** All eight values tried stay within the 2 mm tolerance. We used 10⁵ Pa because it had the lowest mean distance across our three takes. Only the first take is in this repository.
- **The air drag minimum is shallow.** Between 0.2 and 0.7, the fit distance changes by only about 0.3 mm, and the held-out curve is nearly flat. The value 0.34 is a best estimate, not a precise measurement.
- **Tracking slips on one edge.** In 34% of frames, the outermost column of points along one side is more than 1.5 times its normal distance from the next column. This probably adds to the reported distance.
- **The mesh photo was taken almost straight on.** The mesh matches the cloth well (IoU 0.987), but the script could not estimate a realistic focal length from the photo and flagged the result for a manual check.

## Files

| File | Contents | Size |
|:---|:---|---:|
| `DL_Assignment02_Real2Sim_T02_executed.ipynb` | Full notebook with outputs | 68 MB |
| `results_T02.zip` | Tracks, depth, mesh, videos, and `results.json` | 183 MB |
| `submission_T02.zip` | `params.json` and the predicted cloth motion | 9 MB |
| `assets/` | Images for this README | 5 MB |

The large files are stored with Git LFS:

```bash
git lfs install
git clone https://github.com/seoseohee/dl2_r2s.git
```

GitHub may not preview the notebook because of its size. Open it in Jupyter, VS Code, or Colab instead. Running it again also needs the course repository and the original videos, which are not included.
