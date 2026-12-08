# Daily Risk Report
_Generated 2026-12-08 - GB day-ahead power. Auto-updated daily._

## Market conditions

| metric | value |
|---|---|
| spot (last daily peak) | £269.49/MWh |
| 30-day daily volatility | **24.9%** |
| 90-day daily volatility | 21.9% |
| 90-day range | £118 - £498/MWh |
| worst single-day move (90d) | -44.0% |

**Volatility regime: NORMAL** (30d vs 90d). 
Short-term volatility is in line with the 90-day norm.

## Value at Risk (1-day, parametric)

VaR = position value x daily volatility x z. Using the 30-day volatility.

| position | side | volume (MWh) | value (£) | VaR 95% (£) | VaR 99% (£) |
|---|---|---|---|---|---|
| GB power DA (reference) | long | 100 | 26,949 | 11,061 | 15,620 |
| **PORTFOLIO** | | | **26,949** | **11,061** | **15,620** |

Interpretation: on roughly 1 day in 20, a loss of at least **£11,061** would be expected.

## Stress tests

Deterministic shocks. Unlike VaR, these carry no probability - they size the scenario.

| price shock | portfolio P&L (£) |
|---|---|
| -50% | -13,474 |
| -20% | -5,390 |
| -10% | -2,695 |
| +10% | +2,695 |
| +20% | +5,390 |
| +50% | +13,474 |

Note: the worst single day in the last 90 was **-44.0%**, so the larger shocks above are not hypothetical.

## Exposure vs limits

| limit | set | current | status |
|---|---|---|---|
| max single position | 20,000 MWh | 100 MWh | OK |
| max portfolio VaR (95%) | £15,000 | £11,061 | OK |

## Position sizing at current volatility

At **24.9%** daily volatility and a £15,000 VaR limit, the largest permissible position is:

### **136 MWh**

Volatility dictates size. When volatility rises, the permissible position falls, even if conviction does not.

## Limitations (read these)

- **Parametric VaR assumes roughly normal returns.** Power prices have fat tails and spike on events, so real losses on bad days can exceed VaR. VaR is a routine-day gauge, not a worst case. That is why stress tests sit alongside it.
- **Volatility is backward-looking.** It measures what happened, not what will.
- **Portfolio VaR here is a simple sum** across positions, which ignores diversification and is therefore conservative.
- **This is peak-price volatility**, the most volatile point of the day; average prices are calmer.