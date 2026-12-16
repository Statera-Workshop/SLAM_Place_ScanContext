# SLAM_Place_ScanContext

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | KITTI tracking LiDAR + OXTS |
| Verdict | **pass** - better than the trivial reference |
| Metric | AUROC near vs far = **1.0** (reference: chance / trivial baseline = 0.5) |
| Compute | CPU, seed 777 |


## Notes

38 pairs

## Method and Workshop deviations

See the docstring at the top of `code/slam.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/slam.py --model scancontext
python - <<'EOF'
import json; print(json.load(open("runs/slam_scancontext/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
