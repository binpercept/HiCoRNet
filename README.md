# HiCoRNet

Repository for **HiCoRNet: High-Resolution Cross-Scale Refinement for RGB-Thermal Object Detection**.

> Status: repository scaffold. Training code, configuration files, checkpoints, and reproducibility artifacts will be added after cleanup.

## Repository structure

```text
src/        Reusable model, data, optimization, and solver code
configs/    Dataset, model, experiment, and runtime configurations
tools/      Dataset preparation, inference, visualization, benchmarking, and deployment
datasets/   Local dataset layout and preparation instructions; data files are ignored
assets/     Lightweight figures and qualitative examples for documentation
reference/  Upstream project links, pinned revisions, patches, and license notes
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
