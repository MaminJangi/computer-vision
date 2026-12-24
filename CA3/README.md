# Computer Assignment 3

Fundamentals of Computer Vision, University of Tehran, fall semester 1405–1406.

## Sections

| Section | Topic | Notebook |
| --- | --- | --- |
| 1 | Image classification | [Sec1.ipynb](Section_1/Sec1.ipynb) |
| 2 | Object detection | [Sec2.ipynb](Section_2/Sec2.ipynb) |
| 3 | Semantic segmentation | [Sec3.ipynb](Section_3/Sec3.ipynb) |
| 4 | Advanced segmentation | [Sec4.ipynb](Section_4/Sec4.ipynb) |

The [assignment brief](HW3.pdf) and the original course notebooks define the requirements. The [editable Persian report template](CA3_Report.docx) follows the CA2 report style.

## Setup

Use Python 3.10–3.12 and a virtual environment. Install a PyTorch and torchvision pair compatible with your CPU or GPU using the [PyTorch installation instructions](https://pytorch.org/get-started/locally/).

From `CA3/`, install the remaining dependencies and start JupyterLab.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Run each notebook from its own section directory so its relative dataset and output paths resolve correctly. The first run may download official pretrained weights and the Section 3 dataset. Keep the weights fixed and use inference mode throughout.

## Section workflow

- **Section 1:** Evaluate ResNet50, MobileNetV3-Large, ViT-B/16 and CLIP ViT-B/32 on the visible images, perturbations, benchmarks, explanation methods, and held-out evaluation in Native and Closed-Set modes. Complete all five stages and their analytical questions. The PDF and notebook describe 12 visible images/classes. The archive contains no `blind_test/` folder. Report the available results and evaluate the independent held-out set when its official images and labels are provided.
- **Section 2:** The object-detection notebook completes TODOs 1–14 and all analytical questions for Faster R-CNN, YOLOv8n and DETR-R50. It includes a confidence-threshold sweep, IoU matching, COCO AP, hard-image analysis, GPU timing and the optional YOLOv8s comparison. See the [exported comparison table](Section_2/outputs/comparison.csv).
- **Section 3:** Run the provided U-Net, DeepLabV3-ResNet50 and SegFormer-B0 notebook. Preserve the official split and binary mapping, compare base and four altered inputs, analyze boundary errors, and answer the notebook's questions. The PDF specifies 21 images, while the provided README says 12 public images and that TA-only challenge images are excluded. Record the actual evaluated sample count and verify access to any additional images before claiming full-set results.
- **Section 4:** Record initial predictions for the six input images, complete the Mask R-CNN and YOLOv8-Seg experiments, compare against DeepLabV3, and implement Watershed on synthetic and real masks. Complete the architecture comparison, final analysis, and any chosen bonus experiments.

## Outputs

Use each section's `outputs/` directory for generated result files, figures, and evaluation CSVs. Keep the exact Section 3 notebook output filenames:

- `aggregate_metrics.csv`
- `per_image_metrics.csv`
- `preprocessing_ablation.csv`
- `inference_timing.csv`

Section 3 additionally requires at least four Original/Ground Truth/Prediction/Error Map figures, checkpoint sources, library versions, hardware details, and a 4–6 page report section.

Execute all four notebooks from top to bottom and export the completed report as PDF. The deliverables also include the segmentation outputs and required CSVs.

The supplied ZIP is retained locally. The extracted course materials and original notebook filenames are the working copies.
