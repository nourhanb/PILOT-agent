# PILOT: An Uncertainty-based Agentic-AI Framework for Interactive 3D CT Tumor Segmentation

**Nourhan Bayasi**<sup>1,2</sup>, **Fereshteh Yousefirizi**<sup>1,2</sup>, **Arman Rahmim**<sup>1,2</sup>

<sup>1</sup> University of British Columbia, Vancouver, BC, Canada  
<sup>2</sup> BC Cancer Research Institute, Vancouver, BC, Canada

Correspondence: nbayasi@bccrc.ca

> Accepted to SPIE Medical Imaging 2027.
> **Code release: coming soon.** This repository currently contains the project description only.

---

## Abstract

Interactive 3D CT tumor segmentation with Segment Anything Models (SAMs) follows a simple loop: the physician supplies a sparse prompt (a point, box, or scribble), and the model returns a mask for review. What remains costly is not the decode itself, but the decisions that surround it: whether the resulting contour is reliable enough to accept, where the next correction would matter most, and which prompt type would resolve it most efficiently. Existing SAM-based pipelines offer no support for any of these decisions, leaving the physician to resolve them without guidance.

We propose **PILOT**, an agentic co-pilot built on a fine-tuned 3D SAM that informs these decisions through two complementary forms of uncertainty. Rather than collapsing to a single mask, the decoder produces three candidate contours with predicted IoU scores, where the disagreement among them, together with a calibrated quality estimate, defines a *decision uncertainty* that flags when the current contour is unlikely to be reliable. The mask candidate with the highest predicted IoU is retained as the working mask, and its missed-tumor and over-segmented regions are ranked by clinical priority to yield a *spatial uncertainty* that indicates where the next correction is likely to matter most. A Double-DQN policy, conditioned on both uncertainties, then recommends which prompt type to use next, giving the physician a coherent basis for deciding when to stop, where to correct, and how to proceed.

Under simulated physician interaction on CT colon, pancreas, and kidney tumors, PILOT reaches 84.7/97.2, 91.4/100.0, and 92.5/99.8 Dice%/NSD% at a mean of 7.2, 10.4, and 6.7 interactions, outperforming automated segmentation methods and fixed-budget interactive SAM baselines.

---

## Overview

PILOT keeps the physician in charge of accepting a mask and supplies the information needed to decide well. At each interaction step it answers three questions:

| Question | Signal | How it is obtained |
| :-- | :-- | :-- |
| **Whether** the current contour is reliable | Decision uncertainty | Disagreement among three candidate masks combined with a calibrated IoU-head confidence |
| **Where** the next correction matters most | Spatial uncertainty | Residual (missed / over-segmented) regions of the working mask ranked by clinical priority |
| **What** prompt type to use next | Double-DQN policy | A policy over point / box / scribble / stop, conditioned on both uncertainties |

### Method in brief

1. **3D SAM backbone with multi-candidate decode.** A 3D SAM is fine-tuned end-to-end on tumor-centered 128³ patches. The decoder emits N = 3 candidate masks with predicted IoU scores; the highest predicted IoU is the working mask.
2. **Decision uncertainty.** A scalar `u` in [0, 1] combines candidate disagreement with the calibrated confidence of the IoU head. High `u` suppresses the stop action and escalates to a stronger prompt; low `u` supports accepting the mask.
3. **Spatial uncertainty.** Residual connected components of the working mask are scored by error volume, isolation, intensity contrast and boundary overlap; the top-scoring component is the suggested edit locus.
4. **Double-DQN prompt policy.** A small Q-network over a five-scalar state (predicted Dice, its change, interaction progress, top-residual volume fraction, decision uncertainty) selects among point, box, scribble and stop. The reward combines Dice gain, an effort penalty, and terms aligned with the decision uncertainty. A single effort weight trades a little accuracy for fewer interactions (**PILOT-eff**).

---

## Results

Test-split Dice % / NSD % / mean interactions K̄ under simulated physician interaction (mean of three seeds). Interactive SAM baselines use a fixed 11-step budget.

| Method | Colon | Pancreas | Kidney |
| :-- | :-: | :-: | :-: |
| nnU-Net (automated) | 43.91 / 52.52 / – | 41.65 / 62.54 / – | 73.07 / 77.47 / – |
| SAM-Med3D-turbo | 73.77 / 94.95 / 11.0 | 74.87 / 96.43 / 11.0 | 89.26 / 98.30 / 11.0 |
| SAM-Med3D-organ | 70.75 / 91.03 / 11.0 | 76.40 / 97.75 / 11.0 | 88.20 / 97.80 / 11.0 |
| PRISM | 67.18 / 85.28 / 11.0 | 65.73 / 89.51 / 11.0 | 85.29 / 93.55 / 11.0 |
| **PILOT-eff (ours)** | 83.6 / 96.3 / 6.81 | 87.1 / 99.9 / 6.83 | 91.7 / 99.6 / 6.30 |
| **PILOT (ours)** | **84.7 / 97.2** / 7.22 | **91.4 / 100.0** / 10.42 | **92.5 / 99.8** / 6.72 |

Datasets: Colon (MSD Task10), Pancreas (MSD Task07, tumor label), Kidney (KiTS21, tumor label); ~70/10/20 train/val/test splits.

Evaluation relies on simulated physician interaction; a study with clinicians is left to future work.

---

## Citation

A citation entry will be added when the paper is available.

## Contact

Nourhan Bayasi: nbayasi@bccrc.ca
