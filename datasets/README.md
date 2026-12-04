# Dataset splits

This directory tracks only the M3FD and R-LiViT split lists and split metadata. Images, thermal arrays, annotations, checkpoints and generated results are not redistributed here.

| Directory | Included files | Split counts |
|---|---|---|
| `M3FD/` | `train.txt`, `val.txt` | 3,360 training and 840 validation samples |
| `R-LiViT_COCO/` | `train.txt`, `test.txt`, `test_day.txt`, `test_night.txt`, `train_sequences.txt`, `test_sequences.txt`, `split_manifest.json` | 1,920 training and 480 test samples; test subsets contain 324 daytime and 156 nighttime samples |

The R-LiViT sequence lists retain the official 160 training / 40 test sequence split. `split_manifest.json` records the preprocessing crop, class list and sequence assignment.

Obtain the original datasets from their respective sources and prepare the local image and annotation layout before running training or evaluation. `.gitignore` permits only the listed split files in these two directories.
