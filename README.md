# YOLOv8 Waste Classification & Detection System

A real-time garbage-sorting detector built with **YOLOv8 (Ultralytics)**, OpenCV and PyQt5. Trained on roughly 2,700 annotated images across four waste categories, with three inference modes — single image, video file and live webcam.

> **Team project** — developed with TEAM BUN for INT6064 at The Education University of Hong Kong (2025). My contributions: **training the YOLOv8 model** and the **main application program** (GUI integration, inference pipeline, detection-to-retraining feedback loop).

<p align="center">
  <img src="docs/results.png" width="600" alt="Training results"/>
</p>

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

Training curves and the confusion matrix exported by Ultralytics are included in [`docs/`](docs/) as the evaluation evidence. No accuracy figure is claimed in text — the plots are the source of truth.

## Repository contents

```
.
├── train.py                    # fine-tune YOLOv8n on the waste dataset
├── Config.py                   # model path, class names, output directory
├── detect_tools.py             # drawing / image-conversion helpers
├── imgTest.py / VideoTest.py / CameraTest.py   # three inference entry points
├── UIProgram/                  # PyQt5 desktop application
├── datasets/GarbageSorting/data.yaml           # dataset config (4 classes)
├── docs/                       # training curves + confusion matrix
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
