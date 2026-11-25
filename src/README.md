# Source code

This directory will contain the HiCoRNet implementation.

Planned organization:

```text
src/
├── core/          Configuration registry and shared runtime utilities
├── data/          RGB-thermal datasets, transforms, and collators
├── nn/            Network components, including HiCoRNet modules
├── optim/         Optimizers, schedulers, and parameter-group policies
├── solver/        Training and evaluation loops
└── zoo/           Model definitions and experiment registration
```

Keep executable entry points at the repository root or in `tools/`; reusable Python modules belong here.
