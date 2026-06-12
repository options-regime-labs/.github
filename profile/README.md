# Options Regime Labs

**Options Regime Labs** is building an analytics-first decision system for options trading.

Our focus is not to copy existing options visualizers or create another generic chatbot.  
We are building a structured engine that analyzes real market data, detects market regimes, scores options strategies, and explains why a specific setup may or may not fit the current conditions.

---

## What we are building

The core product is an **Options Decision OS** — a backend-first system for identifying high-quality options strategy candidates.

The system is designed to:

- analyze stock and options market data;
- detect market regimes;
- evaluate strategy suitability;
- select expirations and strikes;
- build candidate option structures;
- score strategies based on risk, liquidity, volatility, and price behavior;
- explain trade logic in a clear and structured way.

Example output:

```text
Ticker: NVDA
Regime: High IV / Overextended

Best strategies:
1. Broken Wing Butterfly — 87
2. Call Credit Spread — 81
3. Calendar Spread — 42
