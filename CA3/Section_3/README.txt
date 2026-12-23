How to run
1. Use Python 3.10–3.12.
2. Install a compatible PyTorch/torchvision pair for your CPU/GPU:
   https://pytorch.org/get-started/locally/
3. Install the remaining dependencies:
   pip install -r requirements.txt
4. Open the notebook and run cells from top to bottom.
5. The notebook downloads the 1,994-pair Oxford Pet subset, the U-Net checkpoint,
   Torchvision DeepLabV3 weights and the NVIDIA SegFormer-B0 checkpoint.
6. Save the notebook with outputs and submit the generated outputs/ folder.

Important
- Model weights and image files are downloaded at runtime; they are not embedded in this ZIP.
- No training or fine-tuning is permitted.
- The notebook selects 12 public images from the U-Net held-out test split.
- The TA-only challenge images are not included in this student package.
- Check each checkpoint/dataset license before redistributing files.

Sources
- Dataset: https://huggingface.co/datasets/KetkiKP/PetSegmentation
- U-Net: https://github.com/manahillllll/pet-segmentation-unet
- DeepLabV3: https://docs.pytorch.org/vision/main/models/segmentation.html
- SegFormer: https://huggingface.co/nvidia/segformer-b0-finetuned-ade-512-512
- Oxford Pet: https://www.robots.ox.ac.uk/~vgg/data/pets/
