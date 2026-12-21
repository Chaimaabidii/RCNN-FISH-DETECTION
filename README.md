# R-CNN Fish Detection

This final-year project evaluates region-based convolutional neural networks for fish detection and fish-species recognition. The experiments use **Fast R-CNN**, **Faster R-CNN**, and **Mask R-CNN** through Detectron2.

## Objectives

- Detect fish in images using region-based object-detection models.
- Compare Fast R-CNN, Faster R-CNN, and Mask R-CNN.
- Train models on a custom fish dataset with COCO-style annotations.
- Evaluate models and visualize predictions on test images.

## Repository contents

- `fast_rcnn.ipynb` and `fast_rcnn_pfe.ipynb` — Fast R-CNN experiments.
- `faster_rcnn.ipynb` and `faster_rcnn_pfe.ipynb` — Faster R-CNN experiments.
- `mask_rcnn_pfe .ipynb` — Mask R-CNN experiment with instance segmentation.

## Requirements

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- PyTorch and Torchvision
- Detectron2
- A CUDA-compatible GPU is recommended for training

## Dataset

The notebooks use a labelled fish dataset with COCO-format annotations. Configure the dataset and annotation paths before training.

> The Roboflow API-key fields are intentionally empty. Use your own key locally and never publish it.

## Usage

```bash
jupyter notebook faster_rcnn_pfe.ipynb
```

Choose the notebook for the target model, then run its cells in order: install/configure Detectron2, register the dataset, configure training, train, inspect TensorBoard, evaluate with COCO metrics, and run inference.

## Results

Training outputs include checkpoints, loss curves, COCO evaluation metrics, and prediction visualizations. Complete the following comparison after the experiments:

| Model | AP / mAP | Precision | Recall | Notes |
| --- | --- | --- | --- | --- |
| Fast R-CNN | To be added | To be added | To be added | |
| Faster R-CNN | To be added | To be added | To be added | |
| Mask R-CNN | To be added | To be added | To be added | Includes masks |

## Notes

Datasets, checkpoints, output files, virtual environments, and secrets are excluded from Git.
