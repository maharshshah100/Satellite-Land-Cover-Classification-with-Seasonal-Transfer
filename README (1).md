# Satellite Land-Cover Classification with Seasonal Transfer

Multi-spectral (Sentinel-2 / SEN12MS) land-cover classification studied under seasonal distribution shift.

## Summary
- Split by season: train on Spring, validate on Summer, test on Fall + Winter.
- Task: classify each image patch by its dominant land-cover class (simplified 10-class IGBP scheme).
- Models: a compact 4-band CNN (trained from scratch) and a frozen ImageNet ResNet50 encoder.

## Key results (matched 6k test subset)
| Model | Accuracy | Macro-F1 |
|---|---|---|
| Majority baseline | 0.2464 | — |
| Compact CNN (4-band) | 0.3813 | 0.3293 |
| ResNet50 (frozen) + LogReg | 0.4510 | 0.3965 |

- Accuracy declines with seasonal distance from Spring (Summer ~0.57 → Fall 0.40 → Winter 0.37).
- ResNet50 transfers across seasons better than the from-scratch CNN, with the biggest gains on vegetation classes.
- The seasonal drop appears in both models, showing it is a property of the data, not a single model.

## Notes
- The SEN12MS dataset is not included in this repo (too large). Download it separately and place the ROI folders in a local `Data/` directory before running the notebook.
- Label CSVs are included so the analysis cells can run without recomputing the slow labelling step.
