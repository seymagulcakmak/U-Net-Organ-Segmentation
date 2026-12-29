# U-Net-Organ-Segmentation

Segmentation of 8 abdominal organs in CT slices with U-Net. The project compares three models on the same data split and test protocol: a U-Net trained from scratch, a multi-task U-Net that also predicts which organs are present, and a U-Net with an ImageNet-pretrained ResNet-34 encoder.

**Best result:** the pretrained ResNet-34 U-Net reached a mean Dice of **76.61 ± 0.90** and an HD95 of **29.67 ± 7.12** on 12 test volumes (3 seeds), compared with 67.82 ± 1.26 and 55.25 ± 2.09 for the U-Net trained from scratch.
<img width="1947" height="1491" alt="qualitative_results" src="https://github.com/user-attachments/assets/199a38c4-8746-4e09-9661-be041c41c8cf" />

*Worst, median and best test cases, ranked by the baseline's Dice (seed 42). Left to right: CT, ground truth, baseline U-Net, multi-task U-Net.*

## Results

Mean ± standard deviation over seeds 42, 123 and 456. DSC is in %, HD95 is in voxels.

| Model | DSC ↑ | HD95 ↓ |
|:--|:--|:--|
| U-Net (baseline) | 67.82 ± 1.26 | 55.25 ± 2.09 |
| Multi-task U-Net (λ = 0.1) | 69.11 ± 2.26 | 49.37 ± 2.35 |
| Multi-task U-Net + presence gating | 67.82 ± 2.55 | 44.77 ± 2.68 |
| **U-Net + ResNet-34 (ImageNet)** | **76.61 ± 0.90** | **29.67 ± 7.12** |

Dice per organ (%):

| Organ | Baseline | Multi-task | ResNet-34 |
|:--|:--|:--|:--|
| Aorta | 82.80 ± 2.69 | **83.39 ± 1.71** | 83.34 ± 2.30 |
| Gallbladder | 51.95 ± 5.20 | **59.72 ± 0.80** | 58.02 ± 6.94 |
| Kidney (L) | 69.36 ± 4.95 | 64.49 ± 7.01 | **82.67 ± 2.52** |
| Kidney (R) | 60.53 ± 0.86 | 59.28 ± 2.90 | **80.26 ± 1.70** |
| Liver | 90.25 ± 0.82 | 91.76 ± 0.72 | **93.85 ± 0.52** |
| Pancreas | 46.06 ± 3.75 | 45.18 ± 8.31 | **54.34 ± 2.22** |
| Spleen | 75.33 ± 2.87 | 79.98 ± 1.80 | **87.42 ± 0.74** |
| Stomach | 66.28 ± 3.08 | 69.10 ± 2.99 | **72.95 ± 2.40** |

- The pretrained encoder improved both DSC and HD95 for every seed. The largest gains were in the kidneys.
- The multi-task head lowered HD95 for every seed, but improved DSC for only two of the three.
- Presence gating, which removes organs the head predicts as absent, lowered HD95 further but also lowered DSC for every seed.

<img width="1290" height="439" alt="training_curves" src="https://github.com/user-attachments/assets/aa32c590-926c-4f72-82c6-80180efefc06" />

*Pretrained U-Net training curves. Grey lines are baseline runs (seeds 123 and 456).*

## Notebooks

| Notebook | Content |
|:--|:--|
| [`U_Net_Project.ipynb`](U_Net_Project.ipynb) | Data exploration, patient-level split, baseline U-Net and 3D evaluation |
| [`U_Net_Project_Week_2.ipynb`](U_Net_Project_Week_2.ipynb) | Multi-task U-Net, λ sweep, presence gating and 3-seed comparison |
| [`U_Net_Project_Week_3.ipynb`](U_Net_Project_Week_3.ipynb) | U-Net with a pretrained ResNet-34 encoder |

## Dataset

[Synapse multi-organ CT (BTCV)](https://www.synapse.org/#!Synapse:syn3193805/wiki/217789), in the preprocessed version provided by [TransUNet](https://github.com/Beckschen/TransUNet). **The data is not included in this repository.**

| Split | Cases | Size |
|:--|:--|:--|
| Train | 15 | 1,832 slices |
| Validation | 3 (`case0005`, `case0006`, `case0026`) | 379 slices |
| Test | 12 | 12 volumes |

The split is made by patient, so slices from one patient never appear in both training and validation.

Labels: 0 background, 1 aorta, 2 gallbladder, 3 left kidney, 4 right kidney, 5 liver, 6 pancreas, 7 spleen, 8 stomach.

## Method

- **Baseline:** 2D U-Net with batch normalization, 31.0M parameters.
- **Multi-task:** the baseline plus a presence head on the bottleneck (global average pooling and a linear layer). Loss: `L = L_seg + λ · BCE`, with λ chosen on the validation set from 0.1, 0.3 and 1.0.
- **Pretrained:** U-Net with an ImageNet ResNet-34 encoder from `segmentation_models_pytorch`, 24.4M parameters.

| Setting | Value |
|:--|:--|
| Input size | 224 × 224 |
| Segmentation loss | 0.5 · cross-entropy + 0.5 · soft Dice |
| Optimizer | AdamW, learning rate 1e-4, weight decay 1e-4 |
| Batch size / epochs | 16 / 100 |
| Augmentation | Random 90° rotations and flips |
| Checkpoint | Highest validation mean Dice |

Predictions are made slice by slice, resized to the original resolution, stacked into volumes and scored in 3D.

## How to run

The notebooks were run on Google Colab with a Tesla T4 GPU.

1. Get the preprocessed dataset by following the TransUNet instructions.
2. Save it as `MyDrive/U-Net_Project/project_TransUNet.zip` in Google Drive. The notebooks expect this layout inside the zip:

   ```text
   project_TransUNet/
   ├── data/Synapse/
   │   ├── train_npz/        # 2,211 .npz slices
   │   └── test_vol_h5/      # 12 .npy.h5 volumes
   └── TransUNet/lists/lists_Synapse/
   ```

3. Open the notebooks in Colab, select a GPU runtime and run them in order. Weeks 2 and 3 read files saved by the earlier notebooks.

Packages missing from Colab are installed by the notebooks. To install them manually:

```bash
pip install medpy segmentation-models-pytorch
```

## Limitations

- The ResNet-34 model differs from the baseline in both architecture and pretraining, so the gain cannot be attributed to pretraining alone.
- Validation uses only 3 patients, so validation scores are noisy.
- `case0035` has no gallbladder in the ground truth. Under the evaluation protocol used here, any gallbladder prediction for this case scores Dice 1.0 and HD95 0, which raises the gallbladder average.

## References

- Ronneberger et al., [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597), 2015
- He et al., [Deep Residual Learning for Image Recognition](https://arxiv.org/abs/1512.03385), 2015
- Chen et al., [TransUNet: Transformers Make Strong Encoders for Medical Image Segmentation](https://arxiv.org/abs/2102.04306), 2021
- [segmentation_models.pytorch](https://github.com/qubvel-org/segmentation_models.pytorch)

## Author

Şeymagül Çakmak, Istanbul Technical University
