# Daily Risk Report
_Generated 2026-12-18 - GB day-ahead power. Auto-updated daily._

## Market conditions

| metric | value |
|---|---|
| spot (last daily peak) | £166.58/MWh |
| 30-day daily volatility | **17.7%** |
| 90-day daily volatility | 22.1% |
| 90-day range | £118 - £498/MWh |
| worst single-day move (90d) | -44.4% |

**Volatility regime: CALM** (30d vs 90d). 
Short-term volatility is below the 90-day norm: conditions permit larger size, but do not confuse calm with safe.

## Value at Risk (1-day, parametric)

VaR = position value x daily volatility x z. Using the 30-day volatility.

| position | side | volume (MWh) | value (£) | VaR 95% (£) | VaR 99% (£) |
|---|---|---|---|---|---|
| GB power DA (reference) | long | 100 | 16,658 | 4,877 | 6,887 |
| **PORTFOLIO** | | | **16,658** | **4,877** | **6,887** |

Interpretation: on roughly 1 day in 20, a loss of at least **£4,877** would be expected.

## Stress tests

Deterministic shocks. Unlike VaR, these carry no probability - they size the scenario.

| price shock | portfolio P&L (£) |
|---|---|
| -50% | -8,329 |
| -20% | -3,332 |
| -10% | -1,666 |
| +10% | +1,666 |
| +20% | +3,332 |
| +50% | +8,329 |

Note: the worst single day in the last 90 was **-44.4%**, so the larger shocks above are not hypothetical.

## Exposure vs limits

| limit | set | current | status |
|---|---|---|---|
| max single position | 20,000 MWh | 100 MWh | OK |
| max portfolio VaR (95%) | £15,000 | £4,877 | OK |

## Position sizing at current volatility

At **17.7%** daily volatility and a £15,000 VaR limit, the largest permissible position is:

### **308 MWh**

Volatility dictates size. When volatility rises, the permissible position falls, even if conviction does not.

## Limitations (read these)

- **Parametric VaR assumes roughly normal returns.** Power prices have fat tails and spike on events, so real losses on bad days can exceed VaR. VaR is a routine-day gauge, not a worst case. That is why stress tests sit alongside it.
- **Volatility is backward-looking.** It measures what happened, not what will.
- **Portfolio VaR here is a simple sum** across positions, which ignores diversification and is therefore conservative.
- **This is peak-price volatility**, the most volatile point of the day; average prices are calmer.