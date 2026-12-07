# AISE 4010 — Electricity Load Forecasting | Group 04

This project compares deep learning architectures for forecasting Germany's aggregated electricity load 24 hours ahead using Open Power System Data (OPSD).

## Project files

- [Final executable notebook](AISE4010_Project_Group04.ipynb): authoritative implementation with all seven models and saved experimental outputs.
- [Stage 1 notebook](AISE4010_Project_Group04_STAGE1_%281%29.ipynb): earlier project snapshot.
- [Stage 2 notebook](AISE4010_Demo2_Executed.ipynb): earlier executed comparison of MLP, CNN, recurrent models and TCN, uploaded retrospectively.
- [Environment requirements](requirements.txt).
- [Dataset instructions](data/README.md).

The standalone comparison figures are exports from the final Demo 3 experiment, rather than evidence of an earlier commit date.

## Experimental setup

- Target: `DE_load_actual_entsoe_transparency` (national aggregate electricity load, MW).
- Hourly observations from January 2015 to September 2020; 50,400 usable observations.
- Input: 168 historical hourly values; output: one load value 24 hours ahead.
- Chronological 60/20/20 train/validation/test split; standardization fitted on training observations only.
- Fixed seed 137; 12,020 sampled training windows (40% of available training windows); full validation and test sets of 10,080 windows each.
- MLP, 1D CNN, SimpleRNN, LSTM, GRU, TCN and Transformer; four CNN hyperparameter trials selected using validation RMSE.

## Final results

| Model | Test RMSE (MW) |
| --- | ---: |
| Tuned 1D CNN | 3035.33 |
| Default CNN | 3067.51 |
| TCN | 3223.55 |
| MLP | 3265.01 |
| LSTM | 3302.40 |
| SimpleRNN | 3786.01 |
| GRU | 3805.95 |
| Weekly seasonal naive | 3886.99 |
| Transformer | 3988.60 |
| Daily persistence | 6308.97 |

The selected CNN uses 48 filters and kernel size 3. Its validation RMSE is 2737.07 MW and test MAE is 2036.60 MW. The test RMSE reduction relative to weekly naive is 21.91%; this is not classification accuracy.

## Comparison figures

![Six-model forecast comparison](six_model_72hour_forecasts.png)

![Seven-model forecast comparison](seven_model_72hour_forecasts.png)

Additional figures: [six-model 14-day forecast](six_model_14day_forecasts.png), [seven-model 14-day forecast](seven_model_14day_forecasts.png), [validation learning curves](six_model_validation_learning_curves.png), [frequency analysis](frequency_analysis.png), [hourly error](hourly_error_comparison.png), and [robustness analysis](robustness_test.png).

## Reproduction

1. Clone or download this repository. Open the repository root as the working directory.
2. Use Google Colab or a local Python 3.11–3.13 environment with a compatible TensorFlow build. The recorded run used TensorFlow 2.21.0. For local execution, install the dependencies with `python -m pip install -r requirements.txt`, and open the notebook in Jupyter.
3. Follow [data/README.md](data/README.md) to obtain the CSV. Place it next to the notebook, or upload it in Colab when prompted.
4. Open `AISE4010_Project_Group04.ipynb`, restart the runtime/kernel, and run every cell in order. The earlier notebooks are historical snapshots and are not prerequisites.
5. The run creates `artifacts/` with the result tables, plots, configuration and selected `.keras` checkpoint. The export cell checks the checkpoint and figures, then packages the artifacts in `AISE4010_Group04_DEMO3_EVIDENCE.zip`.

The recorded training times for the seven default models and four HPO trials total approximately 85 minutes. Allow about 90–120 minutes or more for the full workflow on comparable resources; actual runtime depends on hardware and execution overhead. Existing notebook outputs are available without retraining. The generated checkpoint is not committed; running the notebook regenerates it.

## Limitations

The forecast uses historical load only (plus relative position for the Transformer), not weather or calendar inputs. Only one chronological split, one seed, and a limited training sample and HPO budget were used. The validation residual band achieved 84.69% coverage on the test period and is not a guaranteed calibrated interval. The Transformer did not outperform the weekly baseline in this run.

## Version

The executed notebook was preserved unchanged in commit [`9c41bba`](https://github.com/Jaspreet050/AISE-4010-PROJECT/commit/9c41bba4686cb4e05c983bcd5f08ac429bbd5c56). The final submission SHA is the head of [main](https://github.com/Jaspreet050/AISE-4010-PROJECT/commits/main/) at submission time; it is supplied separately with the repository URL.
