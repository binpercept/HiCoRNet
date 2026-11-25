# HiCoRNet

Repository for **HiCoRNet: High-Resolution Cross-Scale Refinement for RGB-Thermal Object Detection**.

> Status: repository scaffold. Training code, configuration files, checkpoints, and reproducibility artifacts will be added after cleanup.

## Repository structure

```text
code/       Model, data-loading, training, evaluation, and utility code
configs/    Dataset and experiment configurations
datasets/   Dataset preparation instructions and expected directory layouts
scripts/    Reproducible train, evaluate, infer, and export entry points
weights/    Checkpoint download instructions and integrity information
results/    Metrics, logs, and links to reproducibility artifacts
docs/       Installation, reproduction, and implementation documentation
assets/     Architecture figures and qualitative examples
```

## Data policy

M3FD and R-LiViT are not redistributed in this repository. The `datasets/` directory documents how to obtain each dataset from its original source and how to prepare the expected local layout.

## Reproducibility plan

- Publish the exact M3FD and R-LiViT configurations.
- Record software versions, preprocessing, data splits, and evaluation protocols.
- Release training and evaluation entry points.
- Document experiments for random seeds 0, 1, 2, 3, and 4.
- Report mean and standard deviation for repeated experiments.
- Provide checkpoint hashes and representative logs when release conditions permit.

## Citation

BibTeX will be added after publication.

## License

A software license will be selected before public release.
