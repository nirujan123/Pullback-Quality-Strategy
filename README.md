# Continuation Quality Index (CQI)

A Pine Script strategy designed to identify high-quality pullbacks in strong uptrends using volatility, structure, and volume confirmation.

## Overview

The Continuation Quality Index (CQI) is a systematic trend-continuation model that scores pullback setups based on:

- Trend strength (EMA structure and slope)
- Pullback depth (measured in ATR units)
- Volume behaviour during retracement
- Entry trigger confirmation

The model converts these conditions into a 0–100 score and executes trades when a defined threshold is met.

---

## Logic

### Trend Filter
- Price above rising 20 and 50 EMA
- EMA stacking confirms structural uptrend

### Pullback Quality
- Retracement measured in ATR units
- Pullback must occur within defined volatility range

### Volume Filter
- Pullback volume must contract relative to average

### Trigger Confirmation
- EMA reclaim or bullish continuation breakout

---

## Risk Management

- Stop loss: ATR-based
- Take profit: ATR-based
- Position sizing: % of equity

---

## Research Status
Tested on: 4H and Daily timeframes  
Results: Modest positive expectancy, regime-dependent performance

