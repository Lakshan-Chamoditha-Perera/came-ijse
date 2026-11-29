# Assignment 02 · Colorectal Histopathology CNN Classifier

**Student:** Lakshan Chamoditha Perera · CAME Batch 02

## Folder layout

```text
Assignment_02/
├── README.md                     ← this file
├── CAME_Assignment 02_ ... .md   ← assignment specification (source of truth)
├── submission/
│   └── assignment02.py           ← ✅ FINAL FILE: upload this to CMS
├── template/
│   └── assignment02.py           ← working copy (currently identical to submission/, weights included)
├── colab_run/
│   ├── colab_assignment02.ipynb  ← the Colab notebook as it was run, with all outputs
│   └── mlflow.db                 ← MLflow log of the 5 tuning runs (SQLite)
└── images/                       ← SVG diagrams for the study notes
    ├── a02_roadmap.svg
    ├── a02_data_pipeline.svg
    ├── a02_cnn_architecture.svg
    ├── a02_training_loop.svg
    └── a02_submission_flow.svg
```

## Which file do I submit?

**`submission/assignment02.py`** (about 1.0 MB, Colab-trained weights embedded in `TRAINED_MODEL_B64`). Do **not** submit a `.ipynb` file: the assignment scores a notebook 0.

Before uploading, check that the file ends with the CMS ending exactly as written:

```python
if __name__ == "__main__":
    if not _run_on_cms_if_needed():
        main()
```

## What is inside `assignment02.py`

| Spec item | Function(s) | Marks |
| --- | --- | --- |
| Task 1: Data pipeline | `official_classes`, `make_transforms`, `build_datasets`, `make_loaders` | 15 |
| Task 2: CNN from scratch | `build_model` → `HistoCNN` | 15 |
| Task 3: Training and checkpointing | `train_model` | 25 |
| Task 4: Inference and metrics | `predict`, `classification_report` | 10 |
| Task 5: Embedded weights | `TRAINED_MODEL_B64`, `encode_model_to_b64`, `load_trained_model` | 35 |
| CMS entry point | `main`, `_run_on_cms_if_needed` | — |

## Results of the Colab run (Tesla T4)

| Item | Value |
| --- | --- |
| Data | balanced subset of NCT-CRC-HE-100K: 7,650 train / 1,350 validation (850 / 150 per class) |
| Model | `HistoCNN`, 4 conv blocks (32→64→128→256) + global average pooling, 391,689 parameters |
| MLflow sweep | 5 runs: lr 1e-3 / 12, 20, 30 epochs · lr 5e-4 / 20 epochs · lr 2e-3 / 12 epochs |
| Best run (by validation macro recall) | lr 0.0005, 20 epochs, batch 64 (best epoch 18) |
| Validation macro recall | 0.9356 |
| Unseen patients (CRC-VAL-HE-7K, 7,180 patches) | accuracy 0.8628, **macro recall 0.8346** |
| Gate checks | all PASS; simulated CMS Stage A run took about 2–4 s on CPU |

## Code style

Checked with `pycodestyle` (PEP 8, 79-character lines):

- The weights string is split into 76-character lines. `base64.b64decode()` ignores the line breaks, so loading works unchanged.
- `E401` on `import sys, runpy, zipfile` is kept on purpose. It is part of the CMS ending, which the lecturer requires to be kept exactly as written.
- 11 lines of code are 80–88 characters long (E501). They were left on one line for readability.

## Re-running on Colab

`colab_run/colab_assignment02.ipynb` is the notebook that produced these weights. To re-run it:

1. Open it in Colab.
2. Set the runtime to **T4 GPU**.
3. Choose **Run all**.

It writes `assignment02.py` itself through `%%writefile` cells, so there is nothing to upload. It then streams the data, runs the MLflow sweep, tests on unseen patients, embeds the best weights, and downloads the finished file.

Its `%%writefile` cells hold the code as it was **before** the PEP 8 clean-up and the name header. After a re-run, compare the downloaded file with `submission/assignment02.py` before you replace it.
