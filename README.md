# Monthly Sales Forecasting with Honest Backtesting

A finance-style forecasting pipeline: hierarchical monthly sales (M5, state x department) evaluated with rolling-origin backtesting against naive benchmarks.

## Key results (WIP)

| Model | WAPE | MASE | Bias | vs. seasonal naive |
|---|---|---|---|---|
| SeasonalNaive | … | … | … | baseline |
| AutoETS | … | … | … | … |
*12 rolling origins, h = 3 months, mean ± std across origins.*

![Backtest WAPE by model](reports/figures/wape_by_model.png)

**Findings:**(WIP)
* Bullets with what I learned

##Why this setup
State x dpartment monthly series mimic an FP&A forecast (division country x franchise x month):
~63 observations per series, strong seasonality, calendar effects, a hierarchy that must add up

## Pipeline(WIP)

```mermaid
flowcahrt LR
A[Raw M5 daily] --> B[Aggregate + drop partial months] --> C[pandera validation]
C --> d[Features] --> E[rolling-origin backtest] --> F[metrics + report]
```

#Avaluation methodolog (WIP)
Rolling origin, horizon matching the business use, no leakage, why WAPE/MASE/bias.

##Design decisions (WIP)
Short list + link to docs/decisions.md (e.g. why partial months are dropped).

##Data quality checks (WIP)
What the schema enforces and why

##In order to reproduce
```bash
uv sync
# download M5 from Kaggle into data/raw/ (not redistributed)
uv run python -m src.data
uv run pytest
```
## Project structure(WIP)
## Limitations and next steps(WIP)
## License
