# MM_MissingModality_M3AE

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | self_supervised (pre-training) + supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object RGB + projected LiDAR depth, presence of Car / Pedestrian / Cyclist |
| Verdict | **pass** - converged, above the reference |
| Metric | mean test mAP (RGB-D, RGB only, depth only) = **0.7468** (reference: chance / trivial baseline = 0.6763) |
| Training loss, first 10 % → last 10 % | 0.44596 → 0.19597 |
| Compute | 0.009 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

M3AE (Liu et al. 2023): masked multimodal autoencoding with random modality dropping (patch mask 50 %), a learned substitute input for a missing modality (model inversion), then fine-tuning with random missing modalities; the logged S loss is the fine-tuning stage; 3000 train / 1000 test frames, presence [0.8880000114440918, 0.23399999737739563, 0.1550000011920929]; per condition [0.799, 0.763, 0.679], reference [0.886, 0.696, 0.447]; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/mm.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/mm.py --model m3ae
python - <<'EOF'
import json; print(json.load(open("runs/mm_m3ae/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
