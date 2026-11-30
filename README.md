<div align="center">

<h1><img src="assets/logo.svg" height="44" align="top" alt=""> DriveBlox</h1>

<h3>Driving Video Generation from Blocks Code World with Instance-Level Memory</h3>

<p>
<a href="https://mskwak01.github.io">Min-Seop Kwak</a><sup>3*</sup> &nbsp;·&nbsp;
<a href="https://hyelinnam.github.io">Hyelin Nam</a><sup>1</sup> &nbsp;·&nbsp;
<a href="https://devinluo27.github.io">Yunhao Luo</a><sup>1</sup> &nbsp;·&nbsp;
<a href="https://abbaraju7.github.io">Praveen Abbaraju</a><sup>2</sup> &nbsp;·&nbsp;
Subrata Kumar Kundu<sup>2</sup> &nbsp;·&nbsp;
<a href="https://cvlab.kaist.ac.kr/">Seungryong Kim</a><sup>3</sup> &nbsp;·&nbsp;
<a href="https://jjparkcv.github.io">Jeong Joon Park</a><sup>1</sup>
</p>

<p>
<sup>1</sup>University of Michigan &nbsp;&nbsp; <sup>2</sup>Astemo Americas, Inc. &nbsp;&nbsp; <sup>3</sup>KAIST<br>
<sub><sup>*</sup>Work done while a visiting scholar at the University of Michigan.</sub>
</p>

<p>
<a href="https://minseop-kwak.github.io/DriveBlox/"><img src="https://img.shields.io/badge/Project-Web-4c9b2e" alt="Project page"></a>
<a href="https://drive.google.com/file/d/10sKukRx3db0wICJ-euGcL2CyG-fQ4p30/view?usp=sharing"><img src="https://img.shields.io/badge/Paper-PDF-c4403b" alt="Paper (PDF)"></a>
<img src="https://img.shields.io/badge/arXiv-Coming%20soon-b31b1b?logo=arxiv&logoColor=white" alt="arXiv: coming soon">
<img src="https://img.shields.io/badge/Hugging%20Face-Coming%20soon-e07b33?logo=huggingface&logoColor=white" alt="Hugging Face checkpoints: coming soon">
</p>

</div>

Official code for **DriveBlox**, a driving world model that generates video from an editable **blocks code world**.

<div align="center">
  <a href="https://minseop-kwak.github.io/DriveBlox/"><img src="assets/teaser.webp" alt="Generated driving videos and their blocks-world conditions" width="100%"></a>
  <br><sub>Left of the light line: the blocks-world condition. Right: the video DriveBlox generates from it.</sub>
</div>

<br>

Almost every object in a driving scene can be abstracted as a 3D block. DriveBlox builds on this in three steps:

1. **Observation to blocks code world.** A training-free, closed-loop LLM agent turns a real driving video, or a single image, into a **blocks code world**: a Python scene file of buildings, vegetation, lanes and signs, and every vehicle and pedestrian with a persistent ID, size and trajectory.
2. **Blocks-world conditioned generation.** A video model conditioned on the view-space rendering of that world generates photorealistic driving video. The blocks fix where everything is and how it moves, and text controls appearance. Edit the code (a cut-in, a fire, rain, an aerial camera) and you get a new video, zero-shot, without fine-tuning on such data.
3. **Instance-level memory.** Each object's tokens are stored by its ID, so buildings and vehicles stay consistent when they come back into view, even after long stretches out of sight.

<div align="center">
  <img src="assets/teaser_figure.png" alt="DriveBlox overview" width="100%">
</div>

<p align="center">
  <b>▶ Watch the overview video on the <a href="https://minseop-kwak.github.io/DriveBlox/">project page</a>.</b>
</p>

## Observation to Blocks Code World

<div align="center"><img src="assets/scan.webp" alt="A real frame becomes its blocks code world and bird's-eye view" width="88%"></div>

An LLM agent runs closed-loop in a persistent kernel with tool calls, using code as its world interface. It calls off-the-shelf perception models (Depth Anything 3, Mask2Former, SAM 3, WildDet3D, RTMPose, lane detection), renders its world back onto the image and a bird's-eye view, compares it with the video, and revises. No ground-truth labels or poses are needed. The result is `scene_world.py`, a scene you can read, edit and re-render.

## Blocks-World Conditioned Video Generation

<div align="center"><img src="assets/weather.webp" alt="One blocks world, four text prompts" width="88%"></div>

Conditioned on the blocks world's view-space rendering, the video model keeps the scene's content while text controls its appearance: one blocks world, four prompts.

## Code-World Editing

<div align="center"><img src="assets/edit.webp" alt="A vehicle edited in the code world: original and edited blocks worlds and generations" width="80%"></div>

The code world is plain Python, so a scenario edit is a few lines of code. The model then generates both versions from the same real first frame (shown at 2× speed).

```python
# illustrative: the editing API ships with the code release
car = scene.agent("veh017")
car.lane_change(-3.2, t0=20, t1=40)   # cut in: 3.2 m to its right, keyframes 20 -> 40
scene.clone("veh017", "veh017_b")     # add another vehicle with the same size and route
scene.remove("ped004")                # take a pedestrian out
```

## Instance-Level KV Memory

<div align="center"><img src="assets/memory.webp" alt="The white van returns after 41 seconds out of view, recalled from its instance memory" width="88%"></div>

Instead of caching every past frame, DriveBlox keeps a few key/value observations per object ID and recalls them when the object returns. Over a 55 s drive this stores **15× fewer KV tokens** than dense KV caching, and each chunk needs **24× less K/V memory and compute**.

## Release plan

- [x] Project page
- [ ] Paper on arXiv
- [ ] Inference code and DriveBlox checkpoint (Hugging Face)
- [ ] SceneClaw: the video-to-blocks-code-world agent
- [ ] Code-world editing tools and examples
- [ ] Instance-level KV memory for long-horizon generation

## Citation

```bibtex
@article{kwak2026driveblox,
  title   = {DriveBlox: Driving Video Generation from Blocks Code World with Instance-Level Memory},
  author  = {Kwak, Min-Seop and Nam, Hyelin and Luo, Yunhao and Abbaraju, Praveen and
             Kundu, Subrata Kumar and Kim, Seungryong and Park, Jeong Joon},
  journal = {arXiv preprint},
  year    = {2026}
}
```
