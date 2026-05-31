# Crypto Microstructure: 3-State Gaussian HMM Market Regimes

This repository contains the research code and sample data used to model cross-asset information digestion latency, specifically filtering news sentiment shocks through varying order-book regimes.

## Overview
Macro shocks are instantly priced into BTC by HFTs, but mid-caps (like SOL/LINK) often exhibit a 15-30 minute delayed capital rotation. This structural lag is regime-dependent. To isolate the actionable decay windows, this notebook fits a 3-state Gaussian Hidden Markov Model (HMM) on tick-level data.

* **State 0 (Up-trend)**: Directional bullish momentum.
* **State 1 (Down-trend)**: Directional bearish momentum / Liquidation cascade.
* **State 2 (Range-bound)**: Flat / Mean-reverting.

## Usage
1. Clone the repo and install dependencies: `pip install -r requirements.txt`
2. Run the `hmm_regime_calibration.ipynb` notebook to see the transition matrix and emission probabilities.

## Data 
The repository includes a `sample_data.csv` (500 rows) for evaluation and basic testing of the HMM classification logic. 

**Note for out-of-sample backtesting:** To test the delayed latency signals across full market cycles and avoid overfitting, the complete 4-year tick-level dataset (millisecond-aligned timestamps, multi-asset order book snapshots) is available on [Gumroad](https://epilipcuk.gumroad.com/l/crypto-quant-data/KQUANT50) (with special promocode already applied for Reddit comunity).