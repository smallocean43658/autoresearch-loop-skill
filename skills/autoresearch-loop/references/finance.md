# Finance And Trading Reference

Use this reference when the research loop involves trading, investing, backtests, execution, risk, or portfolio decisions.

## Boundaries

Default forbidden surface:

- Live order placement
- Broker or exchange credentials
- Position sizing hard limits
- Stop-loss, max drawdown, leverage, and kill-switch constraints
- Production scheduling, auto-execution, and account configuration

Only include those surfaces when the user explicitly asks and gives precise limits.

## Required Baseline

Record:

- Data source and date range
- Universe definition
- Train, validation, test, or walk-forward split dates
- Transaction cost and slippage assumptions
- Initial capital
- Position sizing rules
- Existing strategy parameters
- Baseline metrics and output paths
- Data version, corporate-action policy, and artifact paths

## Promotion Gates

Prefer several gates instead of one return number:

- Out-of-sample or walk-forward performance improves.
- Max drawdown does not worsen beyond the agreed limit.
- Profit factor, Sharpe-like metric, or expectancy improves.
- Trade count is large enough to avoid noise-driven conclusions.
- Turnover and costs remain realistic.
- Results survive robustness checks, such as parameter perturbation, universe sensitivity, date split, higher slippage, and fee stress.
- Walk-forward design is documented, including purge or embargo rules when labels overlap.
- Minimum trade count or exposure threshold is met before trusting Sharpe-like or profit-factor metrics.

## Failure Patterns

- Overfitting one date range.
- Improving return by accepting unacceptable drawdown.
- Increasing turnover until costs dominate live trading.
- Using future data, survivorship-biased universes, or stale corporate-action data.
- Treating a low-trade-count result as reliable.
- Optimizing on one market regime and promoting without split hygiene.

## Session Output Additions

Add:

- Risk-adjusted interpretation
- Live-trading readiness: research only, paper trading, or candidate for manual review
- Any data-quality limitations

Do not recommend live deployment unless the user explicitly asks for a deployment review and all gates support it.
