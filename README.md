# From Pixels to Policies: A Unified Survey of End-to-End Autonomous Driving Systems

[![arXiv](https://img.shields.io/badge/arXiv-XXXX.XXXXX-b31b1b.svg)](https://arxiv.org/abs/XXXX.XXXXX)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](../../pulls)

> **Reeshad Khan** &middot; University of Arkansas &middot; 2026
>
> :page_facing_up: **Paper:** [https://arxiv.org/abs/XXXX.XXXXX](https://arxiv.org/abs/XXXX.XXXXX)

A comprehensive survey of **end-to-end autonomous driving** — from modular
pipelines, through planning-oriented joint learning (UniAD, VAD, SparseDrive),
to **world models** (GAIA-2, Vista, OccWorld) and **vision-language-action
foundation models** (DriveVLM, EMMA) — plus a critical analysis of the
**open-loop vs. closed-loop evaluation gap** (AD-MLP, BEV-Planner, NAVSIM).

If you find this survey useful, please consider citing it (see below) and
starring the repo :star:.

---

## Taxonomy at a Glance

| Paradigm | Idea | Representative methods |
|---|---|---|
| Modular pipeline | Separate perception → prediction → planning modules with hand-crafted interfaces | classical AV stacks |
| Imitation-based end-to-end | Learn sensors → control directly from expert demonstrations | ALVINN, PilotNet, CIL, ChauffeurNet, TransFuser, InterFuser, LAV |
| Planning-oriented joint learning | Shared scene representation, task heads optimized for planning | ST-P3, UniAD, VAD, PARA-Drive, SparseDrive, Hydra-MDP |
| World models & VLA | Plan by imagining futures or reasoning with multimodal foundation models | MILE, GAIA-1/2, DriveDreamer, Drive-WM, Vista, OccWorld, DriveGPT4, LMDrive, DriveVLM, DriveLM, EMMA |

## Papers Covered (by topic)

<details><summary><b>BEV & Occupancy Perception</b></summary>

- Lift-Splat-Shoot (ECCV 2020) &middot; BEVDet &middot; BEVDepth (AAAI 2023)
- DETR3D (CoRL 2021) &middot; PETR (ECCV 2022) &middot; BEVFormer (ECCV 2022) &middot; FIERY (ICCV 2021)
- PointPillars (CVPR 2019) &middot; CenterPoint (CVPR 2021) &middot; TransFusion (CVPR 2022) &middot; BEVFusion (ICRA 2023) &middot; V2X-ViT (ECCV 2022)
- HDMapNet (ICRA 2022) &middot; MapTR (ICLR 2023) &middot; TPVFormer (CVPR 2023) &middot; SurroundOcc (ICCV 2023) &middot; Occ3D (NeurIPS 2023) &middot; OccNet (ICCV 2023)
- UniSim (CVPR 2023) &middot; NeuRAD (CVPR 2024) &middot; Street Gaussians (ECCV 2024)
</details>

<details><summary><b>Motion Prediction</b></summary>

- Social LSTM (CVPR 2016) &middot; Trajectron++ (ECCV 2020)
- VectorNet (CVPR 2020) &middot; LaneGCN (ECCV 2020) &middot; TNT (CoRL 2020) &middot; DenseTNT (ICCV 2021)
- Scene Transformer (ICLR 2022) &middot; Wayformer (ICRA 2023) &middot; MTR (NeurIPS 2022) &middot; HiVT (CVPR 2022) &middot; QCNet (CVPR 2023) &middot; ViP3D (CVPR 2023)
</details>

<details><summary><b>Planning & End-to-End Systems</b></summary>

- NMP (CVPR 2019) &middot; MP3 (CVPR 2021) &middot; Learning to Drive in a Day (ICRA 2019) &middot; Roach (ICCV 2021) &middot; TCP (NeurIPS 2022)
- Diffusion Policy (RSS 2023) &middot; DiffusionDrive (CVPR 2025)
- CIL (ICRA 2018) &middot; CILRS (ICCV 2019) &middot; ChauffeurNet (RSS 2019) &middot; LBC (CoRL 2020) &middot; TransFuser (TPAMI 2023) &middot; InterFuser (CoRL 2022) &middot; LAV (CVPR 2022)
- ST-P3 (ECCV 2022) &middot; UniAD (CVPR 2023) &middot; VAD (ICCV 2023) &middot; PARA-Drive (CVPR 2024) &middot; SparseDrive &middot; Hydra-MDP
</details>

<details><summary><b>World Models & Vision-Language-Action</b></summary>

- MILE (NeurIPS 2022) &middot; GAIA-1 &middot; GAIA-2 &middot; DriveDreamer (ECCV 2024) &middot; Drive-WM (CVPR 2024) &middot; Vista (NeurIPS 2024) &middot; OccWorld (ECCV 2024)
- DriveGPT4 (RA-L 2024) &middot; LMDrive (CVPR 2024) &middot; DriveVLM (CoRL 2024) &middot; DriveLM (ECCV 2024) &middot; EMMA (TMLR 2025) &middot; LingoQA (ECCV 2024)
</details>

<details><summary><b>Datasets, Benchmarks & Evaluation</b></summary>

- KITTI &middot; nuScenes &middot; Waymo Open Dataset &middot; Argoverse 1/2 &middot; nuPlan &middot; CARLA &middot; Bench2Drive (NeurIPS 2024) &middot; NAVSIM (NeurIPS 2024)
- The open-loop vs. closed-loop gap: AD-MLP (arXiv 2023) &middot; "Is Ego Status All You Need?" (CVPR 2024)
</details>

## Citation

```bibtex
@article{khan2026pixels,
  title   = {{From Pixels to Policies: A Unified Survey of End-to-End Autonomous Driving Systems}},
  author  = {Khan, Reeshad},
  journal = {arXiv preprint arXiv:XXXX.XXXXX},
  year    = {2026}
}
```

## Contributing

PRs adding relevant papers are welcome — please keep the taxonomy structure.

## License

MIT
