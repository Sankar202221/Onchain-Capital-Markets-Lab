# Case Study 3: Adaptive Perpetual Exchange Design

**Theme:** Market Microstructure  
**Research Question:** Can perpetual exchanges become more capital efficient by adapting to market conditions?

---

## Table of Contents

1. [The Perpetual Futures Primitive](#1-the-perpetual-futures-primitive)
2. [Current Model Analysis](#2-current-model-analysis)
3. [Why Current Funding Rates Fall Short](#3-why-current-funding-rates-fall-short)
4. [The Adaptive Funding Rate Model](#4-the-adaptive-funding-rate-model)
5. [OI Imbalance Component](#5-oi-imbalance-component)
6. [Volatility Premium Component](#6-volatility-premium-component)
7. [Liquidity Depth Adjustment](#7-liquidity-depth-adjustment)
8. [Squeeze Dynamics Analysis](#8-squeeze-dynamics-analysis)
9. [Stress Tests](#9-stress-tests)
10. [Tradeoffs](#10-tradeoffs)

---

## 1. The Perpetual Futures Primitive

A perpetual future is a derivative contract that tracks an underlying asset price with no expiry. It achieves price tracking through a **funding rate mechanism**: periodically, the losing side pays the winning side. If longs are paying funding, it's more expensive to hold long positions, which reduces long demand and closes the premium. If shorts are paying, vice versa.

The funding rate is the protocol's primary tool for:
1. **Price convergence:** Keeping the perp price close to spot
2. **OI balance:** Incentivizing the underrepresented side
3. **Risk management:** Pricing the risk the protocol (or LP pool) bears from imbalanced positions

The current generation of decentralized perp exchanges have built impressive infrastructure but use relatively simple funding rate models. This is the gap this research addresses.

---

## 2. Current Model Analysis

### GMX v2

**Architecture:** Peer-to-pool. LPs provide liquidity to a pool (GM tokens); traders take the other side of all trades. The pool bears price risk from imbalanced positions.

**Funding Rate:** GMX v2 introduced per-market funding rates that adjust based on OI imbalance. The formula moves funding gradually toward the imbalanced side.

```
fundingFactorPerSecond = (OI_long - OI_short) / (OI_long + OI_short) × maxFundingFactor
```

**Strengths:**
- Simple and predictable
- Direct mechanism: OI imbalance → funding direction

**Weaknesses:**
- Doesn't account for volatility — same funding during a calm market and a market crashing 10% per hour
- Doesn't account for liquidity depth — the pool faces different risks when it's deep vs. thin
- Linear sensitivity: no acceleration during extreme imbalances

### Hyperliquid

**Architecture:** Central limit order book (CLOB) with a matching engine built on its own L1. Peer-to-peer matching.

**Funding Rate:**

```
Funding Rate = Premium / 8h + Interest Rate / 8h
```

Where `Premium = (Mark Price - Oracle Price) / Oracle Price`

The funding rate reflects the mark price premium over spot. If longs are bidding up the perp 0.1% above spot, longs pay 0.1% per 8 hours.

**Strengths:**
- Elegant: funding directly reflects price deviation
- Pure market signal: no manual parameter setting for sensitivity

**Weaknesses:**
- Mark price can be manipulated (thin books during low liquidity)
- No explicit volatility or liquidity adjustment
- A large coordinated position can set funding direction cheaply in thin markets

### Drift Protocol

**Architecture:** Hybrid — AMM for guaranteed liquidity, CLOB for price discovery. DLOB (Decentralized Limit Order Book).

**Funding Rate:**

```
Funding Rate = (TWAP_Mark - TWAP_Oracle) / 24h
```

8-hour TWAP of mark vs. oracle price. More resistant to manipulation than spot.

**Strengths:**
- TWAP reduces manipulation surface
- Hybrid architecture gives more flexibility in funding calculation

**Weaknesses:**
- TWAP introduces lag — funding adjusts slowly to new conditions
- Same issue: no volatility or liquidity depth sensitivity

### dYdX v4

**Architecture:** Fully off-chain CLOB on its own Cosmos appchain, with on-chain settlement.

**Funding Rate:**
Similar to Hyperliquid — premium based on mark/oracle divergence, clipped to max/min bounds.

**Summary of Gaps:**

All four protocols use variants of the same idea: funding = f(price premium OR OI imbalance). None explicitly price:
- **Volatility risk:** How much the LP/pool could lose from being short vol
- **Liquidity depth:** How expensive it is to liquidate positions
- **Tail risk periods:** Extreme events where standard models break

---

## 3. Why Current Funding Rates Fall Short

### The LP Risk Problem (Peer-to-Pool Models)

In GMX-style protocols, LPs are the counterparty to all trades. When longs outweigh shorts, the LP is net short. If the market goes up significantly, the LP pool loses money. Funding from longs partially compensates, but:

1. Standard funding doesn't price **volatility risk** — being net short ETH perps when implied vol is 80% is far more dangerous than when it's 20%. The LP is implicitly short a straddle, but funding doesn't reflect this.

2. During crashes, longs may be forced to close at bad prices, but the LP faces losses on the remaining shorts paying in. Standard funding exacerbates this by continuing to pay shorts during a crash, adding to LP losses.

### The Squeeze Problem (All Models)

A **short squeeze** occurs when:
1. Large short OI exists
2. Price starts moving up
3. Shorts start getting liquidated, buying the market
4. More buying → more liquidations → cascade

**The funding rate during a squeeze is counterproductive:** As shorts get liquidated, OI becomes more balanced (shorts decreasing) → funding decreases → there's less incentive for new shorts to enter and balance the market → squeeze continues.

An adaptive model should *increase* incentives to provide the squeezed-against side during a squeeze, not reduce them.

### The Low-Liquidity Problem

During Asian trading hours or holiday periods, liquidity depth is thin. A market order for 50 ETH perps moves the market significantly. Standard funding models treat 2 AM UTC and 3 PM UTC identically, even though the risk profile is completely different.

---

## 4. The Adaptive Funding Rate Model

### The Formula

```
FR(t) = OI_Component(t) + VolPremium(t) + LiquidityAdjustment(t)
```

**Computed every funding interval (default: 1 hour, configurable per market)**

Each component is signed (positive = longs pay shorts, negative = shorts pay longs) and the components are additive.

**Bounds:**
```
FR(t) = clip(FR(t), FR_min, FR_max)
```

Where `FR_min = -0.5%/hour` and `FR_max = +0.5%/hour` for most markets. These prevent funding from becoming punitive (which would drive all traders to competing venues).

---

## 5. OI Imbalance Component

```
OI_Component(t) = k_oi × tanh(δ × Imbalance(t))
```

Where:
```
Imbalance(t) = (OI_long(t) - OI_short(t)) / (OI_long(t) + OI_short(t))
```

- `k_oi` = maximum contribution of this component to funding rate (e.g., 0.20%/hour)
- `δ` = sensitivity parameter (e.g., 3.0)
- `tanh` = hyperbolic tangent — this bounds the response and prevents linear blowup

**Why tanh instead of linear?**

Linear: Imbalance goes from 50% to 90% → funding doubles. The protocol is paying to rebalance in a way that may overcorrect.

Tanh: Imbalance goes from 50% to 90% → funding increases by ~30% (saturates). Beyond a certain imbalance, the marginal funding increase is small — the protocol is already maximally incentivizing balance.

**Dynamic sensitivity acceleration:**

When imbalance has been extreme (>70%) for more than 4 consecutive funding periods:

```
δ(t) = δ_base × (1 + 0.5 × consecutive_extreme_periods)
```

This creates **escalating pressure** when balance doesn't recover, preventing a persistent one-sided market from sitting at high imbalance indefinitely.

---

## 6. Volatility Premium Component

```
VolPremium(t) = k_vol × σ(t) × sign(Imbalance(t))
```

Where:
- `σ(t)` = realized 4-hour volatility, annualized, normalized by 30-day baseline
- `k_vol` = scaling coefficient (e.g., 0.15%/hour per unit of normalized vol)
- `sign(Imbalance(t))` = positive if longs dominate (longs pay more during high vol), negative if shorts dominate

**Intuition:**

When volatility is high, the LP (or the minority side of the OI) is bearing substantial price risk. High vol means potential for large, rapid moves. The protocol should charge more for the implicit option value embedded in imbalanced positions.

A position that's 80% long in a 20% annualized vol market is manageable. The same position in an 80% annualized vol market is dangerous. The funding rate should reflect this.

**Example:**

Market is 60% long, 40% short (Imbalance = 0.20)  
Normal vol (σ_normalized = 1.0): VolPremium = 0.15% × 1.0 × (+1) = +0.15%/hour  
High vol period (σ_normalized = 2.5): VolPremium = 0.15% × 2.5 × (+1) = +0.375%/hour  

At 2.5x normal vol, the vol premium alone is 0.375%/hour = ~33% annualized. This is a strong signal to longs: the market is charging you for your directional exposure during volatile conditions.

---

## 7. Liquidity Depth Adjustment

```
LiquidityAdjustment(t) = k_liq × (1 / L_normalized(t) - 1) × sign(Imbalance(t))
```

Where:
```
L_normalized(t) = CurrentLiquidity(t) / BaselineLiquidity
```

- `CurrentLiquidity(t)` = available liquidity within ±1% of mark price (measured from order book or AMM tick data)
- `BaselineLiquidity` = 14-day median liquidity at same depth
- `k_liq` = scaling coefficient (e.g., 0.10%/hour)

**Behavior:**

When liquidity is at baseline (L_normalized = 1.0): LiquidityAdjustment = 0 (no effect)

When liquidity drops to 50% of baseline (L_normalized = 0.5): LiquidityAdjustment = k_liq × (2 - 1) × sign = k_liq in direction of imbalance → adds 0.10%/hour premium

When liquidity drops to 20% of baseline (L_normalized = 0.2): LiquidityAdjustment = k_liq × (5 - 1) × sign = 4 × k_liq = 0.40%/hour

**Intuition:** When liquidity is thin, liquidating an imbalanced position is expensive. The protocol charges more for the risk it's bearing on the imbalanced side, and simultaneously incentivizes LPs to provide liquidity (since the protocol is in a high-fee regime).

**Asymmetric cap:**

```
LiquidityAdjustment = min(LiquidityAdjustment, 0.3%/hour)
```

Caps the liquidity component to prevent runaway funding during extreme illiquidity (which would cause all traders to exit, making liquidity worse).

---

## 8. Squeeze Dynamics Analysis

### Short Squeeze Mechanics

A short squeeze progresses through phases:

**Phase 1: Setup**  
High short OI. Market has been grinding down or sideways. Funding rate slightly negative (shorts paying longs). Short sellers have accumulated positions looking for further downside.

**Phase 2: Trigger**  
A catalyst causes upward price movement. Could be a positive news event, a whale accumulation, or simply thin liquidity getting swept.

**Phase 3: Initial Liquidations**  
Weakest short positions (highest leverage, closest to liquidation) get hit. Their forced buying adds to upward momentum.

**Phase 4: Cascade**  
Each forced liquidation moves price up, which liquidates more shorts. The feedback loop accelerates.

**Phase 5: Exhaustion**  
Short OI depleted. Price finds a new equilibrium (often retraces significantly after the squeeze exhausts).

### Adaptive Funding During a Short Squeeze

Under current models (static): As shorts are liquidated, short OI falls, imbalance decreases → funding decreases → less incentive for new shorts to enter and cushion the move.

Under VALP Adaptive model:

**Phase 3–4:** 
- Short OI declining → but price velocity is high → VolPremium increases
- Remaining shorts are paying more, BUT longs are also paying more (high vol premium, direction flipped when shorts become the minority)
- Wait — at Phase 3-4, longs are still dominant, so longs pay funding. High vol makes longs pay even more. This creates pressure on new long entries, slowing the cascade.

**Actually, more nuanced:**

During a short squeeze, longs are dominant → longs pay funding. High VolPremium means longs are paying more. This:
- Reduces the P&L of new long positions entered to ride the squeeze
- Reduces the incentive for new longs to pile in
- Does NOT help the remaining shorts (they're being liquidated, not helped by funding)

The adaptive model doesn't stop a squeeze, but it **raises the cost of riding it**, which slows the cascade marginally and reduces the amplitude of overshoot.

### What Could Stop a Squeeze

A truly squeeze-resistant mechanism would:
1. **Auto-deleverage order:** Force-close the most profitable long positions when short OI falls below a critical threshold (dYdX and others have ADL, but it's unpopular with traders)
2. **Insurance fund backstop short selling:** The protocol opens synthetic short positions from an insurance fund when squeeze conditions are detected — interesting but creates protocol-level directional risk
3. **Funding spike on dominant side during high velocity:** When price is moving >5% per hour in the direction of the dominant OI, funding for that side escalates faster. This is the most natural extension of the adaptive model.

**Extension: Velocity-Adjusted OI Component**

```
OI_Component(t) = k_oi × tanh(δ × Imbalance(t)) × (1 + k_squeeze × PriceVelocity_aligned(t))
```

Where `PriceVelocity_aligned` = rate of price movement in the direction of dominant OI (positive when longs dominate and price is rising; positive when shorts dominate and price is falling).

When longs dominate AND price is rising fast (squeeze conditions): funding on longs escalates further. This is an automatic "squeeze tax" on momentum trades.

### Long Squeeze Analysis

The mirror image. When shorts dominate and price falls fast:
- Short OI pressure causes falling price
- Short liquidations are costly (must buy to close → upward pressure)
- Adaptive model: VolPremium accelerates funding costs for dominant shorts
- "Squeeze tax" on shorts riding the momentum

### Market Crash Dynamics

A crash differs from a short squeeze:
1. Usually driven by external negative catalyst, not just OI imbalance
2. Both longs and shorts may be liquidated (longs first, then shorts may get squeezed as price bounces)
3. Liquidity collapses during crashes

Under adaptive model during crash:

**Longs paying high funding** (dominant initially) → correctly prices the LP risk  
**Liquidity depth drops** → LiquidityAdjustment component activates → funding rises further  
**Vol spikes** → VolPremium activates → funding rises further

The adaptive model creates very high funding costs during a crash. This does two things:
- Correctly prices the risk the LP is bearing
- Creates strong incentive for longs to reduce/close positions (deleverage voluntarily)
- Attracts short sellers to provide balance (earning high positive funding)

**Risk:** Very high funding during a crash can cause a self-reinforcing liquidation spiral. If funding is so high that leveraged longs cannot afford to hold their positions, they close → price falls more → funding stays high → more closures. This is why the `FR_max` cap exists.

---

## 9. Stress Tests

### Test 1: Gradual Bull Market, No Manipulation

```
Day 1: ETH $2,000, OI 60L/40S, vol normal
  FR = OI(0.20) + Vol(normal) + Liq(normal) ≈ 0.18%/h → longs pay
  
Day 5: ETH $2,400 (+20%), OI 70L/30S (shorts losing), vol elevated
  FR = OI(0.40, tanh-dampened) + Vol(1.5x) + Liq(normal) ≈ 0.38%/h → longs pay more
  
Day 10: ETH $3,000 (+50%), OI 80L/20S, vol high
  FR ≈ 0.50%/h (capped) → maximum pressure on longs
```

Result: Adaptive model progressively increases cost of holding levered longs through a bull run. Prevents over-leveraging.

### Test 2: Sudden Liquidity Crisis (e.g., Exchange Outage)

Liquidity drops to 15% of baseline for 6 hours:
- LiquidityAdjustment fires at near-maximum
- Funding spikes for dominant side
- New positions are expensive to enter
- This effectively pauses aggressive leverage during the crisis
- When liquidity recovers, funding normalizes automatically

### Test 3: Oracle Manipulation Attack

Attacker tries to manipulate the vol oracle to reduce VolPremium:
- Vol oracle uses 4-hour realized vol from on-chain price history
- To reduce vol, attacker would need to create artificial stability in prices for hours
- Cost: prohibitively high on a liquid market
- Detection: sudden low vol after sustained high vol is a statistical anomaly → protocol can flag and revert to last known valid vol estimate

Alternatively, attacker inflates vol to spike funding and force liquidations:
- Oracle uses median of multiple data points, reducing manipulation
- Funding cap prevents runaway costs even if vol is inflated
- Residual risk: during genuine low liquidity, a smaller capital base could manipulate vol more cheaply → the LiquidityAdjustment component already increases costs during this period, creating a natural defense

### Test 4: Low-Liquidity Period (Weekend, Asian Hours)

```
2 AM UTC Saturday:
  Liquidity: 40% of baseline
  Vol: normal
  OI: 55L/45S (modest imbalance)
  
OI_Component ≈ 0.10%/h
VolPremium ≈ 0.08%/h
LiquidityAdjustment ≈ 0.15%/h (1/0.4 - 1 = 1.5 × k_liq)

Total FR ≈ 0.33%/h → longs paying
```

Compare to current models during same conditions: funding might be 0.10%/h based only on OI. Adaptive model correctly prices the higher risk profile of weekend/off-hours positions.

---

## 10. Tradeoffs

### What the Adaptive Model Gains

| Gain | Mechanism |
|------|-----------|
| Better LP risk compensation | VolPremium charges for implicit short-vol exposure |
| Correct pricing during liquidity crises | LiquidityAdjustment fires during thin markets |
| Squeeze dampening | Velocity extension taxes momentum trades |
| Self-adjusting to market regime | No manual intervention needed across market conditions |

### What the Adaptive Model Sacrifices

| Cost | Explanation |
|------|-------------|
| Predictability | Traders cannot know exact funding before opening a position |
| Complexity | Harder to reason about, harder to audit for bugs |
| Parameter sensitivity | Wrong values of k_oi, k_vol, k_liq create bad outcomes; must be calibrated |
| Funding volatility | Funding itself becomes volatile, which is a new risk for funding-dependent strategies |

### The Calibration Problem

This is the hardest open question. The three scaling coefficients (k_oi, k_vol, k_liq) and the sensitivity parameters (δ) must be calibrated against historical data. But:

- Historical data from existing perp markets already reflects current simple funding models
- A new adaptive model changes trader behavior, which changes the data
- Calibration must be done on synthetic data or from TradFi analogues

One approach: launch with conservative parameters (low k values) and adjust upward through governance as data accumulates. The model works directionally even with sub-optimal parameters — the question is calibration efficiency, not correctness of direction.

### Comparison to Traditional Markets

Traditional futures use **basis** (futures price minus spot price) as the analog to funding. During backwardation (futures below spot), holders of futures receive a carry return. During contango, they pay.

Volatility surfaces in options markets are priced continuously and reflect the vol premium built into option prices. There is a well-developed theory (realized vol risk premium, variance swaps) for how volatility should be priced.

The adaptive perp model essentially re-creates this Vol pricing in a perpetual futures context. It's not a novel financial insight — it's applying established TradFi microstructure theory to a primitive that was designed without it.

---

## Summary

The current generation of perp exchanges uses a 1-dimensional funding model: price premium or OI imbalance drives funding. This leaves systematic risks unpriced:

- LPs in peer-to-pool models bear vol risk that isn't compensated
- Thin liquidity periods create unpriced liquidation risk
- Squeeze dynamics aren't countered by rising costs on the dominant side

The adaptive funding rate model adds two additional dimensions (volatility, liquidity) to funding, creating a richer mechanism that prices risk more accurately across market regimes. The core insight: **a perpetual futures position is not just a directional bet — it embeds volatility and liquidity risk. Funding should reflect all three.**

The hard problems are calibration (what are the right parameter values?) and trader experience (can traders reason about dynamic funding?). These are engineering and UX problems, not fundamental design problems.
