# AGENTS.md

## Cursor Cloud specific instructions

This repo is a Python CLI data toolkit for Binance (no web UI, no database, no build step). Two products share one entry point `cli.py`:
- **BHDS** — batch download/verify/convert of historical data from the Binance AWS data center (`data.binance.vision`).
- **BMAC** — long-running async client that bootstraps history via REST then streams live K-lines over WebSocket (`python cli.py bmac start <dir>`).

### Environment
- Dependencies are installed into a Python venv at `~/crypto_venv` (Python 3.12), created by the startup update script from the pip section of `environment.yml`. The repo's `environment.yml` targets conda/Python 3.10, but the pinned pip wheels install and run fine on 3.12 — conda is not used here.
- Run everything with `~/crypto_venv/bin/python cli.py ...`.
- `aria2` is a required system dependency for BHDS downloads (installed via `apt`, persisted in the VM snapshot; not in the update script).
- Data is written under `~/crypto_data` (override with `CRYPTO_BASE_DIR`).

### Non-obvious network limitation (important)
- The Binance **REST + WebSocket** APIs (`api.binance.com`, `fapi.binance.com`, `dapi.binance.com`) return **HTTP 451 (geo-blocked)** from this VM's region. Therefore anything needing the live API cannot fetch data here: **BMAC** (`bmac start`), `bhds download_aws_missing_candle`, and `bhds update_exchange_info`.
- The AWS bulk data center (`data.binance.vision` / `s3-ap-northeast-1.amazonaws.com`) **is reachable**, so the core BHDS pipeline works end to end: `get_aws_candle` / `get_aws_all_*` → `verify_aws_candle` → `convert_aws_candle_csv` → `fix_candle`.

### Running / testing
- No lint config and no formal test runner exist.
- The scripts in `test/` (`test_market.py`, `test_socket.py`) are stale integration smoke scripts: they don't match the current `BinanceFetcher(trade_type, session)` signature and also require live (geo-blocked) REST access, so they are not runnable here. Run any script from the repo root with `PYTHONPATH=.`.
- Verified working smoke flow (real data): `~/crypto_venv/bin/python cli.py bhds get_aws_candle usdt_futures 1h BTCUSDT` then `verify_aws_candle usdt_futures 1h` then `convert_aws_candle_csv usdt_futures 1h`.
