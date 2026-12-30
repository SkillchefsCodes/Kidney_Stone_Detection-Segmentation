# MABStoneNet: Kidney Stone Segmentation and Detection in CT

Code for the study **“MABStoneNet: Multi-Scale Attention and Boundary-Supervised Kidney Stone Segmentation with Instance-Level Detection in CT”** (manuscript in preparation).

## Overview

- **Segmentation:** MABStoneNet (ResNet34 encoder, multi-scale dilated bridge, attention-gated skips, boundary supervision) compared with U-Net, UNet++ and DeepLabV3+
- **Detection:** YOLO11n and Faster R-CNN (ResNet50-FPN)
- **Classification:** ResNet50, EfficientNet-B0, ConvNeXt-Tiny, Swin-Tiny and MSAP-Net
- **Patient level:** Reliability-Aware Multiple Instance Learning (RA-MIL)
- **Reliability:** explainability, robustness, calibration, uncertainty and hospital hold-out evaluation

## Dataset

[Axial CT Imaging Dataset for AI-Powered Kidney Stone Detection](https://doi.org/10.17632/fwhytt5mzd.2), Mendeley Data, Version 2 (CC BY 4.0): 3,364 original images from 201 patients at three hospitals in Iraq.

The lesion reference used for segmentation and detection has 3,156 slices from 195 patients, with 2,000 annotated 2D stone instances. It was reviewed by two medical specialists.

The dataset is not included in this repository. Download it from the link above. The derived annotations, split manifests and checkpoints are not publicly released at present.

## Results

Held-out test set: 700 slices, 39 patients, 451 stone instances. Single seed (42).

### Segmentation

| Model | Dice | IoU | HD95 (px) |
|---|---|---|---|
| U-Net | 0.7795 | 0.6551 | 28.57 |
| UNet++ | 0.7752 | 0.6483 | 31.22 |
| DeepLabV3+ | 0.7764 | 0.6515 | 31.85 |
| MABStoneNet | 0.7907 | 0.6678 | 24.55 |

Dice and IoU are patient-averaged over stone-positive slices. MABStoneNet’s Dice gains were not statistically significant, and it produced more false positives on stone-free slices than the baselines.

### Detection

| Model | AP50 | AP50–95 | Sensitivity | FP / image |
|---|---|---|---|---|
| YOLO11n | 0.8194 | 0.3939 | 70.51% | 0.0514 |
| Faster R-CNN | 0.7769 | 0.3356 | 76.27% | 0.2029 |

## Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/SkillchefsCodes/Kidney_Stone_Detection-Segmentation.git
   ```
2. Download the dataset from Mendeley Data.
3. Open the notebooks in Google Colab with a GPU runtime.
4. Set the dataset path, then run the notebooks in numerical order.

Main libraries: PyTorch, timm and Ultralytics.

## Limitations

The data come from one country, the test cohort is small, the lesion models use a single seed, and there is no external validation. This is research code and is **not intended for clinical use**.

## Citation

```bibtex
@unpublished{mabstonenet,
  title  = {MABStoneNet: Multi-Scale Attention and Boundary-Supervised Kidney Stone Segmentation with Instance-Level Detection in CT},
  author = {AUTHOR NAMES},
  note   = {Manuscript in preparation},
  year   = {2026}
}
```
