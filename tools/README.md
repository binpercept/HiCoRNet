# Tools

Utilities that are not imported as core training modules belong here.

Planned organization:

```text
tools/
├── dataset/        Dataset preparation and validation
├── inference/      Image and video inference
├── visualization/  Feature and detection visualization
├── benchmark/      FLOPs, latency, throughput, and robustness tests
└── deployment/     ONNX and TensorRT export
```

Scripts should expose documented command-line arguments and avoid hard-coded local paths.
