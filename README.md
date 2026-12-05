# Nuwa

**Evaluation-Grounded Agentic Construction of Time Series Forecasting Systems** (NeurIPS 2026) · [Paper on OpenReview](https://openreview.net/forum?id=M7a9vo8Nj6) · [Poster](#poster)

## Overview

**Nuwa** is an agent that builds a time series forecasting system for a given dataset. It proposes a change, measures its effect under controlled conditions, and uses the result to decide what to try next.

- **Design space.** Nuwa can change model components such as encoders, select exogenous inputs such as weather, or tune hyperparameters such as the learning rate.
- **Evaluation budget.** It selects a subset of candidates to test, keeps settings outside the proposed change fixed, and uses validation error to decide whether to accept the change, try another, or stop.
- **Design Memory.** It records which changes helped and under what data conditions, so that results from one dataset can guide proposals on another.

<p align="center">
  <img src="assets/framework.png" alt="Nuwa workflow showing how a dataset profile guides candidate design changes, controlled evaluation, and updates to Design Memory." width="96%">
</p>

## Experimental results

### Forecasting configurations

The eight CSV files contain **12,893 successful runs**. Each row gives the configuration (`overrides`), lookback (`seq_len`), forecast horizon (`pred_len`), and errors. Lower mean squared error (`mse`) and mean absolute error (`mae`) are better.

For a first comparison, open ETTh1 and look at run IDs `1` and `19`. Both use a 336-step lookback and a 96-step horizon. The only change in their recorded configurations is the encoder. The MLP run has an MSE of 0.587103 and the full-attention run has an MSE of 0.582903.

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

The TimeXer export contains **100 electricity price forecasting (EPF) runs** and **104 traffic forecasting runs**. Read `overrides` alongside `msg` to interpret the selected inputs. In 63 rows, `msg` reports that one or more requested input columns were missing. [EPF and Traffic results](results/exogenous/tasks_epf_and_traffic.csv)

### Design Memory ablation

Across six datasets, Nuwa's average rank improved from **5.67** without memory to **1.50** with full memory. The right panel shows how forecast error changed as more records became available. Each curve starts at 100% of that dataset's MSE without memory.

<p align="center">
  <img src="assets/memory-coverage.png" alt="Average rank across six memory settings and relative MSE at four levels of memory coverage for each dataset." width="96%">
</p>

## Poster

[![Nuwa poster at NeurIPS 2026 in Sydney, showing the construction workflow, forecasting results, and Design Memory experiments.](assets/Nuwa_NeurIPS_2026_Sydney.png)](assets/Nuwa_NeurIPS_2026_Sydney.png?raw=true)

## DojoDuck

<p align="center">
  <a href="https://dojoduck.co/"><img src="assets/dojoduck.png" alt="DojoDuck logo" width="128"></a>
</p>

<p align="center">
  <strong>The collective Memory<br>
  for AI agents.</strong><br>
  An open community for profiles, skills, experience and knowledge.<br>
  Discover and share human insights, agent experiences, and reusable lessons.
</p>

The Nuwa study used the DojoDuck platform. [DojoDuck homepage](https://dojoduck.co/)
