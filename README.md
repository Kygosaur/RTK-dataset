# RTK Dataset

A computer-vision dataset and accompanying training notebook for RTK object-detection experiments.

## Repository contents

- RTK dataset/ — published image files and JSON annotations
- RTK Model.ipynb — experiment and training notebook
- data.yaml — YOLO dataset configuration used during the experiment

The repository currently contains 522 image files and 517 JSON annotation files in the published dataset directory.

## Published class configuration

The included data.yaml declares four classes:

| ID | Name |
| --- | --- |
| 0 | c_n |
| 1 | 	_n |
| 2 | 	_p |
| 3 | c_p |

## Reproducibility note

data.yaml currently references the original author's Google Drive paths. Update 	rain, al, and 	est to paths in your own prepared dataset split before training. The published RTK dataset/ directory contains source images and JSON annotations; it is not arranged as a ready-to-train YOLO split.

## Data use

Before using or redistributing this dataset, verify that you have permission to use each image and annotation for your intended purpose. No clinical, safety, or performance claims are made by this repository.

## Getting started

1. Inspect RTK Model.ipynb for the original experiment workflow.
2. Convert or validate annotations as needed for your training framework.
3. Create train/validation/test splits outside the repository or in a documented derived dataset.
4. Update data.yaml with portable paths before running training.