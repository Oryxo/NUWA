# Nuwa

**Evaluation-Grounded Agentic Construction of Time Series Forecasting Systems**

Nuwa constructs time series forecasting systems by testing changes to model components, exogenous variables, and hyperparameters. Its Design Memory records which changes helped under which data conditions and uses that evidence to guide later experiments.

## DojoDuck

DojoDuck is a platform for sharing and reusing agent skills and memories. Nuwa’s Design Memory on DojoDuck includes individual evaluation records and design preferences derived from comparisons across runs. For example, it links embedding and encoder choices to the properties of the series on which they performed well. [DojoDuck](https://dojoduck.co/) · [Nuwa Design Memory](https://dojoduck.co/MemFoundry/Nuwa)

## Experimental results

### Forecasting configurations

The eight CSV files below contain 12,893 successful runs. Each row records a configuration and its errors. To compare configurations on the same task, select a dataset and fix the lookback (`seq_len`) and forecast horizon (`pred_len`). The `overrides` field gives the settings used for the run. The `mse` and `mae` fields report mean squared error and mean absolute error, respectively. Lower values are better for both metrics.

| Dataset | Runs |
| --- | ---: |
| [ETTh1](results/forecasting/result_ETTh1.csv) | 1,767 |
| [ETTh2](results/forecasting/result_ETTh2.csv) | 1,801 |
| [ETTm1](results/forecasting/result_ETTm1.csv) | 1,807 |
| [ETTm2](results/forecasting/result_ETTm2.csv) | 1,795 |
| [Electricity (ECL)](results/forecasting/result_ECL.csv) | 1,352 |
| [Solar](results/forecasting/result_Solar.csv) | 1,506 |
| [Traffic](results/forecasting/result_Traffic.csv) | 1,135 |
| [Weather](results/forecasting/result_Weather.csv) | 1,730 |

### Exogenous variables

The TimeXer export contains 100 electricity price forecasting (EPF) runs and 104 traffic forecasting runs. The `overrides` field identifies the dataset, forecast horizon, and exogenous inputs requested for each run. Check `msg` when interpreting the scores. In 63 rows it reports that one or more requested input columns were missing. [Download the EPF and Traffic results](results/exogenous/tasks_epf_and_traffic.csv).
