# Computer Assignment 3

Fundamentals of Computer Vision, University of Tehran,
Fall Semester 1405–1406.

## Sections

| Section | Topic | Notebook | Status |
| --- | --- | --- | --- |
| 1 | Image Classification | [Sec1.ipynb](Section_1/Sec1.ipynb) | Completed (available data) |
| 2 | Object Detection | [Sec2.ipynb](Section_2/Sec2.ipynb) | Completed |
| 3 | Semantic Segmentation | [Sec3.ipynb](Section_3/Sec3.ipynb) | Completed (public samples) |
| 4 | Advanced Segmentation | [Sec4.ipynb](Section_4/Sec4.ipynb) | Completed |

## Report

- [Assignment Instructions](HW3.pdf)
- [Final Persian Report](CA3_Report.docx)

The final report covers all four sections, including
experimental results, figures, tables, comparisons,
and analytical answers.

## Setup

Use Python 3.10–3.12 and a virtual environment.
Install PyTorch and torchvision compatible with your
CPU or GPU.

From the CA3 directory, run:

    python -m pip install -r requirements.txt
    python -m jupyterlab

Run each notebook from its own section directory.
Download the required datasets and pretrained weights
according to the notebook instructions.

## Section 1 — Image Classification

Evaluation of ResNet50, MobileNetV3-Large, ViT-B/16
and CLIP ViT-B/32, including Native and Closed-Set
classification, image perturbations, performance
benchmarks and explainability methods.

The official blind test images were not available.

## Section 2 — Object Detection

Evaluation of Faster R-CNN, YOLOv8n and DETR-R50,
including confidence thresholds, IoU matching,
COCO AP, hard-image analysis, inference timing
and optional YOLOv8s comparison.

[Comparison results](Section_2/outputs/comparison.csv)

## Section 3 — Semantic Segmentation

Evaluation of U-Net, DeepLabV3-ResNet50 and
SegFormer-B0 on 12 available public test images.

The experiments include:

- Binary segmentation evaluation
- IoU, mIoU and Pixel Accuracy
- Preprocessing ablation
- Inference timing
- Prediction and error map visualization
- Analytical questions

The TA-only challenge images were not evaluated.

### Section 3 Outputs

- [Aggregate Metrics](Section_3/outputs/aggregate_metrics.csv)
- [Per-Image Metrics](Section_3/outputs/per_image_metrics.csv)
- [Preprocessing Ablation](Section_3/outputs/preprocessing_ablation.csv)
- [Inference Timing](Section_3/outputs/inference_timing.csv)

## Section 4 — Advanced Segmentation

Evaluation of Mask R-CNN and YOLOv8m-Seg on six
sample images.

The experiments include:

- Instance segmentation
- Semantic and instance segmentation comparison
- Watershed and GMM post-processing
- Mask2Former panoptic segmentation
- Preprocessing ablation
- Architecture comparison
- Final analytical discussion

### Section 4 Outputs

- [Mask R-CNN Ablation](Section_4/Mask_R-CNN_ablation.csv)
- [YOLOv8m-Seg Ablation](Section_4/YOLOv8m-seg_ablation.csv)

## Deliverables

- Four completed notebooks with saved outputs
- Experimental CSV files
- Sample images
- Final Persian report

Large downloaded datasets and pretrained model
weights are not included in the repository.