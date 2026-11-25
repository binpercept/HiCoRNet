# Configuration files

This directory will contain reproducible experiment configurations.

Planned organization:

```text
configs/
├── dataset/       M3FD and R-LiViT data and evaluation settings
├── hicornet/      Baseline and HiCoRNet model configurations
└── runtime.yml    Shared runtime, logging, and seed settings
```

Each released result should identify its exact configuration, random seed, checkpoint, and evaluation command.
