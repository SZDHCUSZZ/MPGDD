<h2 align="center">LID: A Large-Scale Benchmark for Multimodal Prompt Guidance in Industrial Defect Detection</h2>

<div align="center">
<p>
MPGDD 🚀<br>
A benchmark-oriented multimodal framework for industrial defect detection,
supporting closed-set detection, open-vocabulary evaluation, and industrial pre-training.
</p>
</div>

<p align="center">
  English | <a href="./README_cn.md">简体中文</a>
</p>

<p align="center">
  <a href="mailto:your_email@domain.com">
    <img alt="contact" src="https://img.shields.io/badge/contact-email-yellow">
  </a>
  <a href="https://github.com/your-repo-link">
    <img alt="repo" src="https://img.shields.io/badge/code-GitHub-black">
  </a>
  <a href="https://arxiv.org/abs/your-paper-id">
    <img alt="paper" src="https://img.shields.io/badge/paper-arXiv-red">
  </a>
</p>

---

## Overview

Industrial defect detection has advanced rapidly, but most existing studies remain restricted to dataset-specific label spaces and closed-set settings. To address the lack of a standardized multimodal benchmark for industrial defect understanding, we establish **Large Industrial Defect (LID)**, a large-scale benchmark with **164K samples from 20 industrial products**, unified defect semantics, and hierarchical image-text annotations.

Built upon LID, we further propose **Multimodal Prompt-Guided Defect Detection (MPGDD)** as an anchor baseline. MPGDD improves industrial defect detection through:

- **SGDM**: converting generic saliency evidence into continuous and shape-aware localization priors
- **HDLoRA**: aligning a pre-trained text encoder with hierarchical industrial semantics
- **Multi-scale distillation**: enhancing cross-scale representation consistency during prior transfer

MPGDD achieves **68.94% mAP@0.5** in the closed-set setting and **34.08% AP50** in the open-vocabulary setting.

---

## Framework

<div align="center">
  <img src="./images/framework.png" width="900">
</div>

> **Figure placeholder**: Replace `./images/framework.png` with your overall framework figure.

---

## Benchmark Highlights

- **LID benchmark** for closed-set, open-vocabulary, and industrial pre-training settings
- **Unified defect semantics** with hierarchical text annotations
- **Benchmark-oriented baseline (MPGDD)** for multimodal industrial defect detection
- Strong results on both **closed-set** and **open-vocabulary** evaluation

---

## Main Results

<div align="center">
  <img src="./images/main_results.png" width="900">
</div>

> **Figure placeholder**: Replace `./images/main_results.png` with your quantitative comparison figure or result table snapshot.

---

## Visualization Results

<div align="center">
  <img src="./images/visualization.png" width="900">
</div>

> **Figure placeholder**: Replace `./images/visualization.png` with qualitative visualization results.

---

## Dataset

### LID Benchmark

Please place the dataset under the following structure (modify as needed):

```text
LID/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── annotations/
│   ├── instances_train.json
│   ├── instances_val.json
│   └── instances_test.json
└── texts/
    ├── category_prompts.json
    └── hierarchical_semantics.json
```

> **Path placeholder**: Replace the dataset structure above with your actual released organization.

---

## Quick Start

### Installation

```bash
conda create -n mpgdd python=3.10
conda activate mpgdd
pip install -r requirements.txt
```

> **Path placeholder**: If your project depends on external modules (e.g., MobileSAM / Ultralytics / CLIP), add the corresponding installation commands here.

### Training

```bash
# Closed-set training
python train.py --config configs/mpgdd_closed.yaml
```

```bash
# Open-vocabulary training
python train.py --config configs/mpgdd_ovd.yaml
```

### Evaluation

```bash
# Closed-set evaluation
python test.py --config configs/mpgdd_closed.yaml --eval bbox
```

```bash
# Open-vocabulary evaluation
python test.py --config configs/mpgdd_ovd.yaml --eval ovd
```

> **Command placeholder**: Replace the commands above with your actual training/testing scripts.

---

## Checkpoints

You can place released checkpoints here:

- `./checkpoints/mpgdd_closed.pth`
- `./checkpoints/mpgdd_ovd.pth`

> **Path placeholder**: Replace with your actual checkpoint links or download paths.

---

## Project Structure

```text
MPGDD/
├── configs/
├── datasets/
├── models/
├── scripts/
├── tools/
├── images/
├── checkpoints/
├── train.py
├── test.py
└── README.md
```

> **Path placeholder**: Adjust this tree according to your actual repository.

---

## Citation

If you find this project useful, please consider citing:

```bibtex
@article{yourpaper2026lid,
  title   = {LID: A Large-Scale Benchmark for Multimodal Prompt Guidance in Industrial Defect Detection},
  author  = {Author1 and Author2 and Author3 and Author4},
  journal = {Information Fusion},
  year    = {2026}
}
```

> **Citation placeholder**: Replace with your final BibTeX entry after publication or arXiv release.

---

## Acknowledgement

This project benefits from prior work on multimodal learning, industrial defect detection, and vision foundation models. Please add the repositories, datasets, and third-party libraries you actually use in your final release.

---

## Contact

For questions or collaboration, please contact:

- **Name**: Your Name
- **Email**: your_email@domain.com
- **Affiliation**: Your Institution

