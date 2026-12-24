---
name: position-sizing
description: |
  Calculate optimal position sizes for NSE/BSE equity trades using fixed fractional,
  ATR-based, and Kelly criterion methods. Includes portfolio constraints and leverage adjustments.

  Use when the user asks: "how many shares to buy", "position size for [stock]", "how much to
  invest in [stock]", "calculate lot size", "risk per trade", or any question about how much
  capital to allocate to a trade. Also triggers on portfolio allocation and leverage sizing questions.
---

# Position Sizing

Position sizing is how you survive. The goal: risk a small, consistent percentage of capital per trade so that no single loss can cripple your account.

## Prerequisites

No dependencies required. Works with manually provided prices. Enhanced with Groww MCP (live price, ATR, portfolio) or yfinance (`pip install yfinance`).

## Data Needed

1. **Account size**: Total trading capital (ask user if not known)
2. **Current price**: `get_quotes_and_depth` from Groww, or user-provided
3. **ATR(14)**: `get_historical_technical_indicators` from Groww, or calculate from candle data
4. **Existing positions**: `get_equity_portfolio_holdings` to check concentration (optional)

## Method 1: Fixed Fractional (Default)

This is the go-to method. Simple, robust, works for everyone.

```
Risk per trade = Account size × Risk%
Risk per share = |Entry price - Stop-loss price|
Risk-based shares = floor(Risk per trade ÷ Risk per share)
Capital required = Final shares after portfolio limits × Entry price
```

Check that the stop is strictly below entry for a long or above it for a short.
If the distance is zero, the side is unknown or the stop is on the wrong side, ask for corrected inputs before sizing.

**Risk% guidelines:**
| Situation | Risk% |
|-----------|-------|
| Normal (no leverage) | 1-2% |
| With 2x leverage | 0.5-1% |
| With 3-4x leverage | 0.25-0.5% |
| High conviction trade | Up to 3% (rare) |
| New/uncertain setup | 0.5% |

### Example
```
Account: Rs.10,00,000
Risk: 2% = Rs.20,000
Entry: Rs.1,800
Stop: Rs.1,700 (Rs.100 risk per share)
Risk-based ceiling: 20,000 ÷ 100 = 200 shares
Single-stock room with no existing holding: 20% × 10,00,000 = Rs.2,00,000
Capital-based ceiling: floor(2,00,000 ÷ 1,800) = 111 shares
With other limits clear and before costs: 111 shares
Capital: 111 × 1,800 = Rs.1,99,800 (19.98% of account)
Planned loss at the stop: 111 × 100 = Rs.11,100 (1.11% of account)
```

## Method 2: ATR-Based Sizing

Uses volatility to set the stop distance, then sizes accordingly.

```
Stop distance = ATR(14) × multiplier
Shares = Risk amount ÷ Stop distance
```

| Market Condition | ATR Multiplier |
|-----------------|----------------|
| Low volatility (ADX < 20) | 1.5× ATR |
| Normal volatility | 2.0× ATR |
| High volatility (ADX > 30) | 2.5× ATR |

This naturally sizes you smaller in volatile stocks and larger in calm ones.

## Method 3: Kelly Criterion (Advanced)

For traders with a track record of at least 30 trades:

```
Kelly% = W - (1 - W) / R
W = historical win rate
R = average win / average loss

Use Half-Kelly (Kelly% ÷ 2) for real trading — full Kelly is too aggressive.
```

| Win Rate | Avg W/L Ratio | Kelly% | Half-Kelly |
|----------|---------------|--------|------------|
| 40% | 2.0 | 10% | 5% |
| 50% | 1.5 | 17% | 8% |
| 60% | 1.2 | 27% | 13% |

## Portfolio Constraints

These are hard limits — never exceed them regardless of sizing method:

| Constraint | Limit |
|-----------|-------|
| Single stock | Max 20% of portfolio |
| Single sector | Max 35% of portfolio |
| Total open risk | Max 6% of portfolio (sum of all position risks) |
| Correlated positions | Max 3 stocks in same sector simultaneously |

Subtract existing exposure from each applicable cap before sizing an addition.
Use the smallest remaining allowance in shares, round down to a valid lot and
report the binding limit. If even one lot exceeds a cap, report zero. If holdings
are unavailable, label the result provisional and name the unchecked limits.

## Leverage Adjustment

If your rules use a smaller risk percentage on margin, use it once when
setting the cash budget. Compute planned loss from the final share count
and stop distance. At a fixed quantity the price loss is the same regardless
of the margin posted. Check margin capacity separately and reduce the share
count if necessary. A gap through the stop can exceed the planned loss.

## Output

Present position sizing as:
```
Position Size: XXX shares
Capital Required: Rs.X,XX,XXX
Risk Amount: Rs.X,XXX (X.X% of account)
Stop-Loss: Rs.XXX (X.X% below entry for a long or above for a short)
Portfolio Allocation: XX% of total capital
```
