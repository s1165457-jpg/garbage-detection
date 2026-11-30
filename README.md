# YOLOv8 Waste Classification & Detection System

A real-time garbage-sorting detector built with **YOLOv8 (Ultralytics)**, OpenCV and PyQt5. Trained on roughly 2,700 annotated images across four waste categories, with three inference modes — single image, video file and live webcam.

> **Team project** — developed with TEAM BUN for INT6064 at The Education University of Hong Kong (2025). My contributions: **training the YOLOv8 model** and the **main application program** (GUI integration, inference pipeline, detection-to-retraining feedback loop).

<p align="center">
  <img src="docs/demo_camera_live.jpg" width="650" alt="Live webcam detection in the PyQt5 GUI"/>
</p>

<p align="center"><em>Live webcam inference in the PyQt5 application — recyclable waste detected at 85.7% confidence, ~0.09 s per frame.</em></p>

## What it does

- Detects and classifies waste into four categories defined by China's municipal sorting standard:
  **recyclable**, **hazardous**, **kitchen**, **other**.
- Runs inference in three ways:
  - `imgTest.py` — single image
  - `VideoTest.py` — video file
  - `CameraTest.py` — live webcam feed
- A **PyQt5 desktop UI** (`UIProgram/`) wraps the detector with a friendly interface for non-technical users (designed as a computational-thinking teaching module for secondary-school students).
- A **correction-feedback loop**: misclassifications flagged by users can be fed back into the training set for re-training.

## Technical details

| Item | Value |
|---|---|
| Model | YOLOv8n (Ultralytics), fine-tuned |
| Classes | 4 (recyclable / hazardous / kitchen / other) |
| Dataset | ~2,700 annotated images (1,920 train / 548 val / 275 test) |
| Training | batch 4, image size 640, seed 0; `train.py` (250 epochs) and `args.yaml` (final run, 300 epochs) |
| Frame | PyTorch + OpenCV + PyQt5 |
| Evaluation | Precision / Recall / F1 curves and confusion matrix in `docs/` |

## Live demo

<p align="center">
  <img src="docs/demo_kitchen_bone.jpg" width="48%" alt="Kitchen waste detection"/>
  <img src="docs/demo_recyclable_powerbank.jpg" width="48%" alt="Recyclable waste detection"/>
</p>

<p align="center"><em>Image mode: kitchen waste at 79.3% and recyclable waste at 82.9% confidence — ~0.1 s inference per image, with detection overlay and per-target result logging in the GUI.</em></p>

## Training & evaluation

<p align="center">
  <img src="docs/results.png" width="600" alt="Training results"/><br/>
  <em>Training curves (loss, mAP, precision/recall) across the run.</em>
</p>

<p align="center">
  <img src="docs/val_batch2_pred.jpg" width="600" alt="Validation predictions"/>
</p>

<p align="center">
  <img src="docs/val_batch2_labels.jpg" width="600" alt="Validation ground truth"/>
</p>

<p align="center"><em>Validation batch: model predictions (with detection boxes) vs. ground-truth labels.</em></p>

Training curves, the confusion matrix (PR / F1 curves also in `docs/`) and validation-batch prediction samples are exported directly from Ultralytics `runs/train`. No accuracy figure is claimed in text — the plots are the source of truth.

## Repository contents

```
.
├── train.py                    # fine-tune YOLOv8n on the waste dataset
├── Config.py                   # model path, class names, output directory
├── detect_tools.py             # drawing / image-conversion helpers
├── imgTest.py / VideoTest.py / CameraTest.py   # three inference entry points
├── UIProgram/                  # PyQt5 desktop application
├── datasets/GarbageSorting/data.yaml           # dataset config (4 classes)
├── docs/                       # demo screenshots + training curves + confusion matrix
├── requirements.txt
└── CITATION.cff
```

## Setup

```bash
pip install -r requirements.txt
python train.py                 # requires the dataset (see note below)
python imgTest.py               # or VideoTest.py / CameraTest.py / UIProgram/UiMain.py
```

**Important:** To keep this repository lightweight and avoid redistributing third-party assets, the following are **intentionally not included**:

- The ~2,700 training images and their labels
- Trained weights (`best.pt`) and the pretrained `yolov8n.pt`
- UI icon/font resources

`data.yaml` still points to the original local dataset path (`E:\MyCVProgram\...`); update the `train` / `val` / `test` fields to your own dataset location before re-training. The source code and full training configuration are provided so the pipeline is reproducible given the data.

## Attribution

Built on [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics), licensed under **AGPL-3.0** (see `CITATION.cff`). Dataset and UI resources belong to the original project contributors.
