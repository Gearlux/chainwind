# chainwind — backlog

Open work for this project. Cross-project work lives in the workspace root `TASKS.md`. Completed items are deleted;
git history is the record.

- [ ] **Updaters for the view-only families** @low — `discovery._discover_view_only` lists Coinalyze liquidations and
  the derived dominance / SSR stores with no `downloader_factory`, so `chainwind update <id>` refuses them. Done: each
  family has a factory (traidwind's downloader or compute config) and updates from the CLI and the UI.
- [ ] **Coin tab and portfolio tab** @medium @feature — `frontend/src/App.tsx` has neither. The coin tab: per-coin
  OHLCV with overlays, per-dataset freshness with a one-click "Download missing", and a backtest panel built on
  traidwind's `FreqtradeAdapter`.
- [ ] **Richer indicator widgets** @low — a Fear & Greed gauge and ETF-flow diverging bars, chosen through
  `TrackerSpec.chart_type` and drawn with ECharts; `frontend/src/components/IndicatorChart.tsx` draws lines only.
- [ ] **`CHAINWIND_HTTP_HOST` can bind the server to a public address** @low @bug — `server.serve` takes the variable
  over its `host` argument with no check, so `CHAINWIND_HTTP_HOST=0.0.0.0` serves publicly;
  `tests/test_server.py::test_serve_invokes_uvicorn` tests the argument only. `CHAINWIND_HTTP_PORT` wins over
  `--port` the same way (the README documents both). Decide: refuse a non-loopback host, or drop the variable; and
  whether a variable fills in only when the flag is absent. Done: the choice is in `server.serve` under a test.
