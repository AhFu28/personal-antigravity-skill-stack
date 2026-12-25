---
name: technical-analysis-trading
description: Use when analyzing financial market price charts, identifying candlestick or geometric patterns, or calculating technical indicators (RSI, MACD, Bollinger Bands) for trading strategies.
---

# Technical Analysis & Trading

## Overview
Technical analysis uses historical price action and volume data to identify market trends, patterns, and indicators to make trading decisions.

## When to Use

### Triggering Symptoms
- Formulating automated trading rules or algorithms.
- Identifying chart patterns (head & shoulders, double bottoms, candlesticks).
- Calculating technical indicators like RSI, MACD, or Bollinger Bands.

### When NOT to Use
- Long-term fundamental valuation (DCF, macroeconomics) where price charts are irrelevant.

## Core Frameworks & Concepts
- Dow Theory: Trends have three phases and must be confirmed by volume and indices.
- Fibonacci Retracement: Levels (38.2%, 50%, 61.8%) used to identify potential support/resistance.
- Support and Resistance: Horizontal or trendlines marking price levels where buyers or sellers historically cluster.

## Key Formulas & Equations
- Relative Strength Index (RSI): \(RSI = 100 - \frac{100}{1 + RS}\), where \(RS = \frac{Average\ Gain}{Average\ Loss}\).
- MACD: \(MACD\ Line = EMA_{12}(Price) - EMA_{26}(Price)\); \(Signal\ Line = EMA_9(MACD\ Line)\).
- Extracted formula: `Vol. 35 Iss 1 pp. 97-111 <a href="https://doi.org/10.1108/IJBM-12-2015-0195">https://doi.org/10.1108/`
- Extracted formula: `International Journal of Bank Marketing, Vol. 35 Iss 1 pp. 128-146 <a href="https://doi.org/10.1108/`
- Extracted formula: `<a href="https://doi.org/10.1108/ARJ-07-2016-0092">https://doi.org/10.1108/ARJ-07-2016-0092</a>`
- Extracted formula: `SSRN: https://ssrn.com/abstract=2462059.`

## Typical Workflows
1. Identify the prevailing market trend (Uptrend, Downtrend, Range).
2. Draw key support and resistance lines/channels.
3. Overlay indicators (RSI for overbought/oversold, MACD for momentum crossovers).
4. Define entry, stop-loss, and take-profit rules based on breakouts or pattern confirmation.

## Reference Implementation & Code
```python
import pandas as pd
import numpy as np

# Simple Moving Average (SMA) calculation in Python
def calculate_sma(df, window=20):
    return df['Close'].rolling(window=window).mean()
```

## Common Mistakes
- Over-complicating charts with too many indicators (leads to analysis paralysis).
- Trading breakouts without volume confirmation (leads to false breakouts/whipsaws).
