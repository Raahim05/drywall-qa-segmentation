# Prompted Segmentation for Drywall QA

## Model
CLIPSeg (CIDAS/clipseg-rd64-refined)

## Prompts
- "segment taping area" → Dataset 1 (Drywall-Join-Detect)
- "segment crack" → Dataset 2 (Cracks)

## Setup
pip install torch torchvision transformers pillow scikit-learn matplotlib tqdm roboflow

## Run
Open Drywall_QA_Segmentation.ipynb and run cells top to bottom.

## Results
| Dataset | Prompt | mIoU | Dice |
|---|---|---|---|
| Dataset 1 – Taping | segment taping area | 0.2422 | 0.3586 |
| Dataset 2 – Cracks | segment crack | 0.3459 | 0.4739 |

## Reproducibility
- Random Seed: 42
- Epochs: 3 | Batch: 2 | LR: 1e-4
- Device: CPU
