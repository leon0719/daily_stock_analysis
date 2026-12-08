# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

General repo rules, commands and architecture live in `AGENTS.md` (`CLAUDE.md` is a symlink to it). That file comes from upstream; do not edit it in this fork, or every sync conflicts. This file covers only what is specific to this fork.

## Fork model

- `origin` = `leon0719/daily_stock_analysis` (fork), `upstream` = `ZhuLinsen/daily_stock_analysis`.
- `main` mirrors `upstream/main` exactly (fast-forward only, never commit to it).
- `tw-custom` is the deployed branch: a small stack of fork commits rebased on top of `main`.
- `make sync`: fetch upstream, fast-forward and push `main`, rebase `tw-custom` onto it, `git push --force-with-lease origin tw-custom`, then `make rebuild` (`docker compose ... up -d --build analyzer`). It refuses to run with uncommitted changes.
- When the rebase stops on a conflict, upstream has often fixed the same problem in its own way. Keep upstream's structure and re-apply only the fork's intent on top (example: upstream #2799 limited the capital-flow "not_supported" exemption to US; the fork widens it to every market so TW buys are not downgraded).
- Review the whole fork stack with `git diff main tw-custom`. Fork edits inside upstream files are marked with a `本地修改` comment.

## Fork customizations (Taiwan stocks, Slack)

- `REPORT_BUY_ONLY` (`src/config.py`, `src/core/pipeline.py`): push only buy results; with no buys, push a single "今日無買進訊號" line.
- Slack output is converted from Simplified to Taiwan Traditional Chinese with `opencc` `s2twp` (`src/notification_sender/slack_sender.py`).
- TW Chinese stock names come from `src/data/tw_names.json` (generated from the `taiwan-stock-bot` watchlist) and take priority over the English names quote sources return.
- The brief report drops the news-gap note, the data-source line and the timestamp (`src/notification.py`). Because of this, `tests/test_pipeline_index_targets.py::PipelineDailySourceAttributionTestCase::test_v10_agent_branch_persists_and_renders_daily_source` fails on `tw-custom` (it passes on `main`). This is a known failure, not a regression.
- Capital flow is `not_supported` for TW; the stability guard in `src/analyzer.py` must not turn those buys into hold.

## Downstream consumer: taiwan-stock-bot

The sibling repo `../taiwan-stock-bot` (`scripts/dsa-paper.ts`) runs a paper-trading ledger on DSA's buy calls. It mounts `data/` read-only and depends on:

- `data/analysis_run_state.json` (`src/core/analysis_run_marker.py`): it waits for `run_date == today` and `completed_at`.
- `data/stock_analysis.db`, table `analysis_history`: columns `code` (`2330.TW`), `operation_advice` (Simplified keywords such as `买入`), `stop_loss`, `take_profit`, `sentiment_score`, `created_at`.

Changing these names, the advice wording, or the marker format breaks that ledger silently.

## Running tests locally

The repo has no `pyproject.toml`; dependencies are in `requirements.txt`. Use a venv outside the repo, for example:

```bash
uv venv /path/outside/repo/venv -p 3.12
VIRTUAL_ENV=/path/outside/repo/venv uv pip install -r requirements.txt pytest
/path/outside/repo/venv/bin/python -m pytest -q -m "not network" tests/test_decision_stability.py
```

The deployed container is `stock-analyzer` (daily 08:00 container time; compose sets `TZ=Asia/Shanghai`, same UTC+8 offset as Taipei). Code is baked into the image, so a change takes effect only after `make rebuild`.
