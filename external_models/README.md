# External Models

Model weights are not distributed with the course submission package. To retrain the models, place the following model directories in this folder:

```text
external_models/
|-- bert-base-chinese/
`-- medbert-base-wwm-chinese/
```

The frozen results are stored in `05_experiments/final_test_results_corrected_v2/`. They can be audited directly with `05_experiments/evaluation_code/verify_frozen_results.py`; retraining is not required.
