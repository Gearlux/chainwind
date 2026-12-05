# Chainwind Mandates

Rules only. What is built and how to use it is the [README](README.md); open work is [`TASKS.md`](TASKS.md).
Workspace rules are not repeated here.

## What it is

A crypto-coin data viewer, package `chainwind`, CLI `chainwind` (a liquifai app): downloaders for crypto-website and
on-chain series, a catalog of what is on disk, and a local web UI. Depends on traidwind (its downloaders and
`traidwind.paths`), liquifai, loggair, confluid, numpy, pandas, requests and zarr; `fastapi` and `uvicorn` come with
the `[http]` extra. Optional in the workspace: `active = false` in `workspace.toml`.

## Structure

| module (`chainwind/`) | holds |
| --- | --- |
| `download/` | the six downloaders: `DownloadCoinGeckoMarketCap`, `DownloadDeFiLlamaStablecoins`, `DownloadFarsideETFFlows`, `DownloadFearGreed`, `DownloadMVRVZScore`, `DownloadCoinMetricsMVRV` |
| `coins` | `CoinSpec`, `BUILTIN_COINS` |
| `trackers` | `TrackerSpec`, `BUILTIN_TRACKERS`, `list_trackers`, `get_tracker`, `catalog` |
| `discovery` | the catalog scanned from disk (`discover_trackers`, one provider per path convention) |
| `series` | a Zarr store as JSON |
| `update` | `update_tracker` and freshness |
| `server` | the local FastAPI app (`build_app`, `serve`) |
| `cli` | `list-coins`, `list-trackers`, `catalog`, `freshness`, `update`, `serve` |

`config/` holds one download config per downloader. `frontend/` is the React SPA (Vite, TypeScript); it builds to
`frontend/dist`, which the server mounts at `/`. `tests/test_<module>.py` holds each module.

## Rules

### Scope

- **Extend traidwind, never duplicate it.** A backtest panel reuses traidwind's `FreqtradeAdapter`, its config
  translator and its indicator/overlay registry.
- **The crypto-website and on-chain sources are this project's; CCXT exchange data and non-crypto macro (FRED,
  yfinance) stay in traidwind.**
- **A fetch the UI starts goes through a downloader,** so loggair lineage is kept.

### MVRV

- **MVRV is two downloaders, split by coverage:** `DownloadMVRVZScore` is Bitcoin-only and writes `[mvrv_zscore]`;
  `DownloadCoinMetricsMVRV` is multi-asset, derives the Z-Score locally and writes `[mvrv, mvrv_zscore]`
  (`tests/test_download_mvrv_z_score.py::TestDownloadMVRVZScore::test_run_writes_zarr`,
  `tests/test_download_coinmetrics_mvrv.py::TestDownloadCoinMetricsMVRV::test_run_writes_two_columns`).
- **An unsupported or gated asset (Solana) logs `[unsupported]`, writes nothing and never raises**
  (`tests/test_download_coinmetrics_mvrv.py::TestDownloadCoinMetricsMVRV::test_unsupported_asset_logs_warning`).
- **The two Z-Scores are not scale-comparable:** chart the ratio of a CoinMetrics series and attach no `zones` unless
  they are calibrated per asset (the `eth_mvrv` tracker).

### The registries

- **Metadata lives in the registries, never inline in UI, CLI or API code:** new coins extend `BUILTIN_COINS`, new
  trackers extend `BUILTIN_TRACKERS`, and the UI reads `list_trackers()` / `get_tracker()` (`tests/test_coins.py`,
  `tests/test_trackers.py`).
- **A tracker's `downloader_factory` is the single source of its update path:** `chainwind update` builds it and sets
  `skip_if_fresh=False` under `--force` (`tests/test_update.py::test_update_tracker_force_disables_skip`).
- **`category`, `chart_lib` and `chart_type` stay closed `Literal`s**
  (`tests/test_trackers.py::test_chart_fields_are_closed_values`).

### The catalog

- **The catalog is disk truth:** `trackers.catalog()` is `discovery.discover_trackers()` merged with the curated
  `BUILTIN_TRACKERS`, matched by `zarr_path`. A curated tracker not yet on disk still lists, as missing
  (`tests/test_discovery.py::test_catalog_merges_curated_overlay`).
- **Discovery's path-to-id conventions are the exact inverse of the writers (`traidwind.paths._zarr_path`):** disk
  `BTC_USDT:USDT` is CCXT `BTC/USDT:USDT`; only `spot/` and `futures/` are walked (`tests/test_discovery.py`).
- **A dataset with no downloader is view-only:** `update_tracker` raises `ValueError` and the server answers HTTP 400
  (`tests/test_server.py::test_update_view_only_returns_400`).
- **A new downloader or path convention gets a discovery provider in the same change.**

### The UI

- **The renderer comes from `TrackerSpec.chart_lib`:** `lightweight-charts` for exchange OHLCV and curated prices,
  ECharts for discovered single-column series and zoned indicators.
  Never hard-code a library per panel.
- **Before `setData`, times are deduped by business day, last wins** (`dedupeByTime` in
  `frontend/src/components/PriceChart.tsx`): `lightweight-charts` needs strictly ascending unique times. No test pins
  it.
- **`chainwind serve` binds `127.0.0.1`. Never `0.0.0.0`, never public**
  (`tests/test_server.py::test_serve_invokes_uvicorn`). `CHAINWIND_HTTP_HOST` overrides it unchecked — open in
  `TASKS.md`.
- **`fastapi` and `uvicorn` stay behind the `[http]` extra,** so a data-only install has no web stack.

## Working on it

- On for a machine with `aisland workspace configure active set chainwind true --machine-only`; never flip `active`
  in `workspace.toml`.
- The UI is built in `frontend/` (`npm install`, `npm run build`) before `chainwind serve` has a page to mount.
- The server tests need `fastapi` and `httpx` (the `dev` extra).
