<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/title_dark.png">
  <img src="assets/title_light.png" width="100%" alt="DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory">
</picture>

<p>
<a href="https://mskwak01.github.io">Min-Seop Kwak</a><sup>3*</sup> &nbsp;·&nbsp;
<a href="https://hyelinnam.github.io">Hyelin Nam</a><sup>1</sup> &nbsp;·&nbsp;
<a href="https://devinluo27.github.io">Yunhao Luo</a><sup>1</sup> &nbsp;·&nbsp;
<a href="https://abbaraju7.github.io">Praveen Abbaraju</a><sup>2</sup> &nbsp;·&nbsp;
Subrata Kumar Kundu<sup>2</sup><br>
<a href="https://cvlab.kaist.ac.kr/">Seungryong Kim</a><sup>3</sup> &nbsp;·&nbsp;
<a href="https://jjparkcv.github.io">Jeong Joon Park</a><sup>1</sup>
</p>

<p>
<sup>1</sup>University of Michigan &nbsp;&nbsp; <sup>2</sup>Astemo Americas, Inc. &nbsp;&nbsp; <sup>3</sup>KAIST<br>
<sub><sup>*</sup>Work done as a visiting researcher at the University of Michigan.</sub>
</p>

<p>
<a href="https://minseop-kwak.github.io/DriveBlox/"><img src="https://img.shields.io/badge/Project-Web-4c9b2e" alt="Project page"></a>
<a href="https://arxiv.org/pdf/2612.04169"><img src="https://img.shields.io/badge/Paper-PDF-c4403b" alt="Paper (PDF)"></a>
<a href="https://arxiv.org/abs/2612.04169"><img src="https://img.shields.io/badge/arXiv-2612.04169-b31b1b?logo=arxiv&logoColor=white" alt="arXiv 2612.04169"></a>
<img src="https://img.shields.io/badge/Hugging%20Face-Coming%20soon-e07b33?logo=huggingface&logoColor=white" alt="Hugging Face checkpoints: coming soon">
</p>

</div>

Official code for **DriveBlox**, a driving world model that turns a real driving video into an editable **blocks code world** and generates photorealistic video from it.

> [!NOTE]
> The code and checkpoints are being prepared for release (see the [release plan](#release-plan)). The commands below are the release interface.

<div align="center">
  <a href="https://minseop-kwak.github.io/DriveBlox/"><img src="assets/teaser_figure.webp" alt="DriveBlox overview: (I) observation to code blocks world with a closed-loop agent, (II) blocks-world conditioned video generation, (III) instance-level persistent memory" width="100%"></a>
</div>

What if every object in a driving scene were a block you could move with code? DriveBlox has three parts. **SceneClaw**, a training-free LLM agent, runs closed-loop in a persistent Python kernel. It calls off-the-shelf perception models and turns a real driving video into `scene_world.py`, a blocks code world of buildings, vegetation, lanes, signs, and every vehicle and pedestrian with a persistent ID, size and trajectory. A video model built on [NVIDIA Cosmos-Predict2.5](https://github.com/nvidia-cosmos/cosmos-predict2.5) is conditioned on the view-space rendering of that world: the blocks fix the content and the text prompt sets the appearance. An **instance-level KV memory** keeps each object consistent when it comes back into view over minute-long drives.

## Getting started

### Step 1. Installation

```bash
git clone https://github.com/minseop-kwak/DriveBlox.git
cd DriveBlox
uv python install
uv sync --extra=cu128        # CUDA 12.8
source .venv/bin/activate
```

For environment details and troubleshooting, please refer to the [cosmos repository setup guide](https://github.com/nvidia-cosmos/cosmos-predict2.5/blob/main/docs/setup.md).

Video generation has been tested on NVIDIA L40S (48 GB) and RTX PRO 6000 Blackwell (96 GB) GPUs.

### Step 2. Download checkpoint & sample data

> The checkpoint is a derivative of NVIDIA Cosmos-Predict2.5 and is subject to the
> [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/).

| | Hugging Face |
|---|---|
| DriveBlox checkpoint (`driveblox.pt`, bf16, ~5.2 GB) | coming soon |
| Sample blocks worlds (`samples/`: canvases, first frames, prompts) | coming soon |

```bash
# Checkpoint  -> checkpoints/driveblox.pt
huggingface-cli download minseop-kwak/DriveBlox driveblox.pt --local-dir checkpoints

# Sample data  -> data/samples/
huggingface-cli download minseop-kwak/DriveBlox --include "samples/*" --local-dir data
```

### Step 3. Run a demo

The demo renders one blocks world from a real Argoverse 2 drive and generates it under four prompts.

```bash
SAMPLE=data/samples/av2_downtown CKPT=checkpoints/driveblox.pt bash scripts/generate.sh
```

Output goes to `outputs/av2_downtown/`:

- `clear.mp4`, `rain.mp4`, `snow.mp4`, `sunset.mp4`: one generated video per prompt
- `grid.mp4`: the four videos in a 2×2 grid around the shared blocks-world condition

| Prompt | Conditioning |
|---|---|
| `clear` | the scene's prompt, real first frame |
| `rain`, `snow`, `sunset` | the scene's prompt plus one weather sentence, no first frame |

<div align="center"><img src="assets/demo_weather.webp" alt="Demo output: one blocks world, four prompts" width="100%"></div>

### Step 4. Run on your own video

**4.1 Build the blocks code world.** SceneClaw needs a front-camera driving video (or a single image) and an
[Anthropic API key](https://console.anthropic.com/). It runs its perception models (Depth Anything 3, SAM 3, Mask2Former, WildDet3D, RTMPose)
in a separate environment.

```bash
export ANTHROPIC_API_KEY=...
VIDEO=/path/to/front_camera.mp4 OUT=worlds/my_drive bash scripts/sceneclaw.sh
# -> worlds/my_drive/{scene_world.py, canvas.mp4, bev.mp4}
```

**4.2 Edit the world (optional).** `scene_world.py` is plain Python. Move, add or remove agents, then re-render the canvas:

```python
car = scene.agent("veh017")
car.lane_change(-3.2, t0=20, t1=40)   # cut in: 3.2 m to its right, keyframes 20 -> 40
scene.clone("veh017", "veh017_b")     # another vehicle with the same size and route
scene.remove("ped004")                # take a pedestrian out
```

```bash
WORLD=worlds/my_drive FPS=24 bash scripts/render_world.sh      # -> worlds/my_drive/canvas.mp4
```

**4.3 Generate.**

```bash
CANVAS=worlds/my_drive/canvas.mp4 FIRST_FRAME=worlds/my_drive/first_frame.png \
    PROMPT="A city street at sunset, warm light and long shadows" \
    CKPT=checkpoints/driveblox.pt bash scripts/generate.sh
# -> outputs/my_drive/{generated.mp4, visualization.mp4}
```

`visualization.mp4` shows `[blocks-world condition | generated]` side by side.

### Long-horizon generation

Long drives are generated chunk by chunk. With `MEMORY=instance`, each object's key/value observations are stored by its
ID and recalled when it returns. Over a 55 s drive this caches 15× fewer KV tokens than dense KV caching and reads 24× less
K/V memory per chunk.

```bash
CANVAS=worlds/my_drive/canvas.mp4 MEMORY=instance CKPT=checkpoints/driveblox_memory.pt bash scripts/generate.sh
```

## Release plan

- [x] Project page
- [x] Paper on arXiv
- [ ] Inference code and DriveBlox checkpoint (Hugging Face)
- [ ] Sample blocks worlds and the demo
- [ ] SceneClaw: video to blocks code world
- [ ] Code-world editing and canvas rendering
- [ ] Instance-level KV memory for long-horizon generation

## Citation

```bibtex
@article{kwak2026driveblox,
  title   = {DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory},
  author  = {Kwak, Min-Seop and Nam, Hyelin and Luo, Yunhao and Abbaraju, Praveen and
             Kundu, Subrata Kumar and Kim, Seungryong and Park, Jeong Joon},
  journal = {arXiv preprint arXiv:2612.04169},
  year    = {2026}
}
```
