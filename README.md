<div align="center">

# Real2Sim: Cloth Physics from a Phone Video

**Film a cloth with a phone. Get a virtual cloth that moves like it.**

![MuJoCo](https://img.shields.io/badge/MuJoCo-4.0.1-0B5C97?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-pretrained_models-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)

<br>

<img src="assets/video_to_simulation.gif" alt="The same six seconds tracked, measured in depth, and simulated" width="900">

<sub>The same six seconds of video, tracked, measured, and simulated. The room is shown in gray so that the results stand out.</sub>

</div>

## In Short

We used one RGB video, one photo, and a ruler. No depth camera. The simulator then needs two unknown values, and we asked whether the video can reveal them.

| 🌬️ Air drag | 🧵 Stiffness | 📏 Match |
|:---:|:---:|:---:|
| **0.34 N·s/m³** | **Cannot be determined** | **21.5 mm** |
| Best estimate from the video | Every value we tried fits, so we used 10⁵ Pa | Mean gap on held-out video, for a 38 cm cloth |

## What We Found

<div align="center">
<img src="assets/what_the_video_tells.png" alt="Air drag changes the fit, stiffness barely does" width="820">
</div>

**The video says something about air drag and almost nothing about stiffness.** Too much air drag clearly makes the match worse. Changing stiffness by a factor of 3,000 barely matters, because a cloth this large hangs mostly by gravity and by where the hands are.

To check the method, we also ran it on a synthetic video with known answers. It passed both tests: air drag was 1.89 for a true value of 1.5, and the upper bound on stiffness lay above the true value.

## The Virtual Cloth

<div align="center">
<img src="assets/digital_twin.gif" alt="Virtual cloth with the fitted values, moved by two hands" width="440">

<sub>Our submitted prediction (<code>RGBD_match</code>), simulated with the values above and drawn with the texture of the real cloth. Blue: the two hands.</sub>
</div>

## How It Works

| Step | What happens | Tool |
|:---|:---|:---|
| **1. Mesh** | A flat photo and ruler measurements become a 2 cm mesh | Grounding DINO, SAM 2.1 |
| **2. Track** | 121 points are followed through 1,320 frames | [CoTracker3](https://github.com/facebookresearch/co-tracker) |
| **3. Measure** | Depth is estimated, then corrected with the known cloth size | [Depth Anything V2](https://huggingface.co/depth-anything/Depth-Anything-V2-Metric-Indoor-Base-hf), our code |
| **4. Simulate** | Many virtual cloths follow the same hands, and the best match wins | [MuJoCo](https://github.com/google-deepmind/mujoco), our code |

<details>
<summary><b>The seven functions we wrote</b></summary>

<br>

The notebook framework and the `r2s/` and `sim/` modules were provided by the course and are not included here. Our functions are in the notebook and pass all 13 tests.

| Function | Purpose |
|:---|:---|
| `backproject` | Convert a pixel and its depth to a 3-D point |
| `per_frame_scale` | Correct the depth scale of each frame using true edge lengths |
| `floor_frame` | Build a world frame from the floor plane |
| `frame_loss` | Mean distance over visible points in one frame |
| `episode_loss` | Average loss over the selected frames |
| `curve_min` | Find the lowest point of the air drag curve with a parabola |
| `upper_bound` | Find where stiffness starts to disagree with the video |

We also added a step that fits stiffness with a 37 cm edge between the hands, because the fingers cover part of the 38 cm edge.

</details>

## Limitations

- **0.34 is an estimate.** Between 0.2 and 0.7, the fit changes by only about 0.3 mm.
- **10⁵ Pa is a choice.** It had the lowest mean gap across our three takes. Only the first take is in this repository.
- **Folds match less well.** When the hands come together, the virtual cloth sits higher than the real one, as the animation shows.
- **Some tracked points leave the cloth.** Along one edge they slip onto the wall, which probably adds to the measured gap.

## Files

| File | Contents | Size |
|:---|:---|---:|
| `DL_Assignment02_Real2Sim_T02_executed.ipynb` | Full notebook with outputs | 68 MB |
| `results_T02.zip` | Tracks, depth, mesh, videos, and `results.json` | 183 MB |
| `submission_T02.zip` | `params.json` and the predicted cloth motion | 9 MB |

These files are stored with [Git LFS](https://git-lfs.com). Run `git lfs install` before cloning. GitHub may not preview the notebook because of its size, so open it in Jupyter, VS Code, or Colab. Running it again also needs the course repository and the original videos.

<sub>Team T02, Deep Learning Assignment 02</sub>
