# Performance, Style & Factor Analysis — URTH, ACWI, Hedge Fund Index & Big Tech

This repository contains an R analysis produced for a group assignment in the
**Financial Economics** course, covering fund performance evaluation, market
timing, Return-Based Style Analysis, and the Fama-French 3-factor model.

Originally developed as a group assignment; this repository reflects further
individual cleanup and refactoring work by Francesca Corò.

The assignment asked us to evaluate the iShares MSCI World ETF (URTH) against its
ACWI benchmark using standard performance and style-analysis tools, extend the same
methodology to a hedge fund index for contrast, and apply a multifactor model to a
sample of individual "Big Tech" stocks. The full task description belonged to the
course instructor and is not reproduced here; the summary above and below reflects
only what was actually implemented.

> This repo contains **Part A** (return analysis), **Part B** (performance, market
> timing, and style analysis for URTH vs. ACWI), **Part C** (the same analysis
> condensed for a Hedge Fund Index, for comparison), and **Part E** (Fama-French
> 3-factor model on AAPL, MSFT, GOOGL, AMZN). An earlier currency-attribution /
> efficient-frontier section (Part D) was dropped from this version pending a fix
> to a missing data-preparation step and some non-portable dependencies.

## What's in here

- `EFK_Performance_Style_Factor_Analysis.Rmd` — full R Markdown analysis: return
  statistics, risk-adjusted performance metrics (Sharpe, Information Ratio, Jensen's
  Alpha, Treynor, M²), Treynor-Mazuy and Henriksson-Merton market timing models,
  6-factor Return-Based Style Analysis via quadratic programming, style-based
  performance attribution, a condensed Hedge Fund Index comparison, and a
  Fama-French 3-factor regression on four large-cap tech stocks.
- `EFK_Performance_Style_Factor_Analysis.pdf` — knitted report with all figures,
  tables, and discussion.

## About the data

Two kinds of inputs are used, and neither is included in this repository:

1. **Market prices**, downloaded live via `quantmod::getSymbols()` from Yahoo
   Finance (URTH, ACWI, AAPL, MSFT, GOOGL, AMZN) — no setup needed beyond an
   internet connection.
2. **Factor / index data**, which must be placed in a `data/` folder next to the
   `.Rmd` file:
   - `6_Portfolios_2x3.csv` — Fama-French 6 value-weighted portfolios (monthly),
     from the [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html).
   - `F-F_Research_Data_Factors.csv` — Fama-French 3-factor monthly data, same source.
   - `Barclay_Hedge_Fund_Index_historical_data.csv` — monthly hedge fund index
     returns, from [BarclayHedge](https://www.barclayhedge.com/).

## Reproducibility notes

A few things were deliberately fixed compared to the original group script:

- **Relative paths.** All three factor/index files are read from `data/`, not
  hard-coded to a personal machine's `~/Downloads/` folder.
- **Fixed calendar dates instead of `Sys.Date()`.** Price downloads use fixed
  `start_date`/`end_date` values, so the 60-month sample — and therefore every
  number and plot in this document — doesn't silently shift depending on when the
  script is run.
- **No duplicated code.** Part C reuses the same style-analysis function defined in
  Part B instead of redefining it, keeping the report focused on what differs
  between the ETF and the hedge fund index rather than repeating identical code.

## Methods summary

- **Risk-adjusted performance**: Sharpe Ratio, Information Ratio, Jensen's Alpha,
  Treynor Ratio, and Modigliani-Modigliani (M²), computed via `PerformanceAnalytics`.
- **Market timing**: Treynor-Mazuy quadratic model and Henriksson-Merton dual-beta
  model, both estimated via OLS on excess returns.
- **Return-Based Style Analysis (RBSA)**: constrained quadratic programming
  (`quadprog::solve.QP`) mapping fund returns onto six Fama-French style buckets
  (Small/Big × Growth/Neutral/Value), both statically (full 60-month window) and
  dynamically (36-month rolling window).
- **Performance & style attribution**: decomposition of total excess/active return
  into Allocation and Selection effects.
- **Multifactor model**: Fama-French 3-factor (Market, SMB, HML) OLS regressions on
  four individual large-cap tech stocks.

## Requirements

```r
install.packages(c("quantmod", "PerformanceAnalytics", "zoo", "xts", "quadprog",
                    "ggplot2", "reshape2", "dplyr", "tidyr"))
```
