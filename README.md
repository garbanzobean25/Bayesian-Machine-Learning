# London Airbnb Price Prediction with Bayesian Methods

This project explores Airbnb price prediction in London through a Bayesian lens, comparing four modelling approaches to answer a simple question: can Bayesian methods deliver competitive predictive accuracy while also giving you honest uncertainty estimates, not just point predictions?

## Models

- **Sequential Bayesian Linear Regression** — updates beliefs over time using temporal "eras," letting the model adapt as market conditions shift rather than treating the dataset as static.
- **Bayesian Hierarchical Regression** — pools information across London neighbourhoods, allowing local pricing patterns to borrow strength from the broader city-wide trend rather than being estimated in isolation.
- **Sparse Gaussian Process (FITC)** — a scalable GP approximation that captures non-linear pricing relationships while remaining tractable on a dataset too large for a full GP.
- **Ridge Regression** — a frequentist baseline used to benchmark the Bayesian models against a standard approach.

## Key Finding

The Sparse Gaussian Process delivered the best predictive performance overall.
More broadly, the project's central narrative held up: Bayesian approaches added calibrated uncertainty quantification around every price estimate without sacrificing accuracy relative to simpler baselines. This is an advantage for a domain like pricing, where knowing how confident a prediction is matters as much as the prediction itself.

## Why This Matters

Point estimates alone don't tell hosts or platforms how much to trust a given price suggestion. By framing the problem probabilistically, this project produces not just a predicted price but a distribution over plausible prices which is useful for risk-aware decision-making, flagging low-confidence predictions, and understanding which factors (location, seasonality, listing features) drive both the price and the uncertainty around it.
