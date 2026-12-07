# AISE 4010 — Electricity Load Forecasting | Group 04

Deep learning comparison for **24-hour-ahead Germany electricity load forecasting** with Open Power System Data (OPSD).

## Project files

| File | Contents |
|---|---|
| `AISE4010_Project_Group04_STAGE1_(1).ipynb` | Original Demo 1 notebook (previously uploaded) |
| `AISE4010_Demo2_Executed.ipynb` | Executed Demo 2 notebook, MLP/CNN/recurrent/TCN comparison |
| **`AISE4010_Demo3_Executed.ipynb`** | **Final executed notebook with all 7 models, Transformer, HPO, prediction curves, error analysis and checkpoint verification** |
| `figures/` | Exported figures from the completed Demo 3 notebook |

## Forecasting setup

- Target: `DE_load_actual_entsoe_transparency` (electricity demand, MW)
- Lookback: 168 hours; horizon: a single load value 24 hours ahead
- Chronological split: 60% training, 20% validation, 20% test
- Seven architectures: MLP, 1D CNN, SimpleRNN, LSTM, GRU, TCN, and Transformer
- Training-only normalization; model/hyperparameter selection by validation RMSE
- Final test covers all 10,080 test windows

## Final Demo 3 results (executed notebook)

- Selected by **validation RMSE**: **Tuned 1D CNN**
- Validation RMSE: **2,737.07 MW**
- Test MAE: **2,036.60 MW**
- Test RMSE: **3,035.33 MW**
- Weekly seasonal naive test RMSE: **3,886.99 MW**
- Improvement over weekly baseline: **21.91% lower test RMSE**
- Transformer executed successfully (validation RMSE **3,656.34 MW**, test RMSE **3,988.60 MW**)

These are regression-error metrics, **not classification accuracy**. Results reflect this experiment's 40% subsample of the training windows (12,020), not a full-data training run.

## Comparison curves

### Six-model comparison (72-hour detail)

![Six-model forecasting comparison](figures/six_model_72hour_forecasts.png)

### Seven-model comparison including Transformer

![Seven-model forecasting comparison](figures/seven_model_72hour_forecasts.png)

Other figures are available under [`figures/`](figures/), including a 14-day comparison, learning curves, hourly errors, frequency analysis, and robustness results.

## Reproducing the project

1. Download the OPSD hourly single-index CSV (`time_series_60min_singleindex.csv`) from the original Open Power System Data source. The raw file is intentionally **not included** because it is larger than GitHub's normal upload limit.
2. Open `AISE4010_Demo3_Executed.ipynb` in Google Colab (or Jupyter with TensorFlow), upload the CSV if prompted, and run the notebook in order.
3. The notebook exports numerical comparisons, figures, and an `.keras` checkpoint to its local output folder. Full neural-network retraining can take substantial CPU time; the existing notebook preserves the original executed output for review.
4. For model-only inference without retraining, obtain and load the exported final `.keras` checkpoint plus the saved preprocessing metadata from the Colab evidence ZIP. The notebook alone does not embed the checkpoint.

## Notes

- This repository preserves the earlier project notebook and documents the final end-to-end implementation.
- Keep raw data and large generated artifacts out of the repository. The `figures/` folder contains small, human-readable examples of the final outputs.
