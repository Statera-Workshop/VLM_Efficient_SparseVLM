# VLM_Efficient_SparseVLM

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `semantics.visual_language_understanding` |
| Learning paradigm (method) | multi-stage (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | synthetic scenes, colour presence (200 yes / no questions) |
| Verdict | **pass** - stable, accuracy above 0.6 with fewer visual tokens |
| Metric | accuracy (colour presence, 200 yes / no questions) = **0.77** (reference: chance / trivial baseline = 0.5) |
| Compute | 0.014 GPU-h on one RTX 4090, seed 777 |


## Notes

SparseVLM (Zhang et al. 2024): text raters score the visual tokens; 576 -> 300 / 200 / 110 at layers 2 / 6 / 15, the best 30 % of the dropped tokens recycled into 1/10 cluster averages; visual tokens 576 -> 112 (last layer, mean); unreduced model 0.7850; present 0.990, absent 0.550; parsable replies 200/200; weights llava-hf/llava-1.5-7b-hf; peak VRAM 13.2 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/vlmtok.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vlmtok.py --model sparsevlm
python - <<'EOF'
import json; print(json.load(open("runs/vlmtok_sparsevlm/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
