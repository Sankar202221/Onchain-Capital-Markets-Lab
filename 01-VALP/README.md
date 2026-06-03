# Case Study 1: Volatility-Adaptive Lending Protocol (VALP)

**Theme:** Credit Markets  
**Research Question:** Can lending protocols dynamically adapt risk parameters instead of relying on governance updates?

---

## Table of Contents

1. [The Problem with Static Risk Parameters](#1-the-problem-with-static-risk-parameters)
2. [How Existing Protocols Handle Risk](#2-how-existing-protocols-handle-risk)
3. [The VALP Framework](#3-the-valp-framework)
4. [Dynamic LTV Model](#4-dynamic-ltv-model)
5. [Dynamic Liquidation Thresholds](#5-dynamic-liquidation-thresholds)
6. [Risk-Adjusted Borrowing Power](#6-risk-adjusted-borrowing-power)
7. [Oracle-Driven Risk Management](#7-oracle-driven-risk-management)
8. [Black Swan Handling](#8-black-swan-handling)
9. [Stress Tests](#9-stress-tests)
10. [Tradeoffs](#10-tradeoffs)

---
## Reference Implementation

The Solidity prototype for VALP can be found here:

GitHub Repository:
https://github.com/Sankar202221/Volatile-Adaptive-lending-Protocol

The implementation is intended as an educational proof-of-concept and demonstrates:

- Dynamic LTV calculations
- Volatility-aware risk adjustments
- Liquidation threshold updates
- Oracle integration architecture

The codebase is not production-ready and has not undergone professional security audits.

```
## 1. The Problem with Static Risk Parameters

Current lending protocols (Aave, Compound, Morpho) set risk parameters — LTV, liquidation threshold, liquidation bonus — through governance. A parameter update follows roughly this path:

```
Market condition changes
        ↓
Risk team notices
        ↓
Governance proposal drafted (days)
        ↓
Community vote (3–14 days)
        ↓
Timelock (24–72 hours)
        ↓
Parameter updated
```

This creates a structural lag between actual market risk and protocol-encoded risk. During that lag, the protocol is either:

- **Over-conservative:** parameters set too tight relative to current market conditions, reducing capital efficiency
- **Under-conservative:** parameters still reflect calm market conditions during a volatility spike, creating insolvency risk

**The March 2020 example:** ETH dropped 43% in 24 hours. Protocols with 75% LTV on ETH had positions that should have been liquidated well before they were, because the liquidation engine wasn't designed for that speed of move. Maker accrued $8M in bad debt.

**The LUNA/UST collapse (May 2022):** Anchor's parameters assumed a degree of peg stability. When UST broke peg, over $1B in positions moved through a liquidation pipeline not sized for correlated depegs at speed.

The governance model isn't the right tool for real-time risk management. VALP asks: what if the protocol's risk parameters were a function of observable market state?

---

## 2. How Existing Protocols Handle Risk

### Aave v3

Aave v3 introduced several improvements over v2:
- **Supply/borrow caps** per asset (hard limits)
- **Isolation mode** for long-tail assets (can only borrow stablecoins)
- **E-mode** (high-efficiency mode for correlated assets)
- **Risk admins** — a sub-role that can reduce LTV/threshold without full governance vote

Risk parameters are still set statically. The improvement is in *architectural* risk isolation, not dynamic response. E-mode gets close to the VALP idea (it recognizes that ETH/stETH is lower risk than ETH/USDC) but it's a binary flag, not a continuous function.

### Compound v3 (Comet)

Compound v3 separated each market into isolated "Comet" contracts, each with a single borrowable asset. This reduces systemic contagion but still uses static risk parameters. The protocol governance controls `borrowCollateralFactor` for each asset.

### Euler v1 (Pre-exploit)

Euler introduced **reactive interest rate models** based on utilization, but collateral risk factors were still governance-controlled. The exploit (see Case Study 4) was not caused by dynamic parameters but by an accounting flaw — notable because Euler was pushing on the design frontier in other ways.

### What's Missing

None of these protocols close the feedback loop between observed volatility and collateral risk parameters. They all assume that the risk team and governance can stay ahead of market conditions. History shows this assumption is fragile.

---

## 3. The VALP Framework

VALP proposes a lending protocol where key risk parameters are functions of continuously observable market signals rather than governance-set constants.

### Core Principle

```
Risk parameters = f(market state, not governance opinion of market state)
```

The three parameters that VALP makes dynamic:

| Parameter | Static (current) | Dynamic (VALP) |
|-----------|-----------------|----------------|
| Loan-to-Value (LTV) | Fixed per asset | f(volatility, liquidity, correlation) |
| Liquidation Threshold | Fixed per asset | f(LTV, speed of price move) |
| Borrowing Power | Fixed per position | f(portfolio correlation, market regime) |

### What Stays Static

VALP does not make everything dynamic. Supply caps, borrow caps, and asset tier classifications remain governance-controlled. This limits the attack surface for oracle manipulation — an attacker cannot use dynamic parameters to drain the protocol, only to adjust their own borrowing power.

---

## 4. Dynamic LTV Model

### Definition

The **Loan-to-Value ratio** defines the maximum amount a user can borrow against a given collateral value.

```
MaxBorrow = CollateralValue × LTV
```

In VALP, LTV is computed as:

```
LTV(t) = BaseLTV × V_factor(t) × L_factor(t) × C_factor(t)
```

Where each factor is a multiplier ∈ (0, 1] that compresses LTV under adverse conditions.

### V_factor: Volatility Adjustment

```
V_factor(t) = max(LTV_floor/BaseLTV, 1 - k_v × σ_normalized(t))
```

Where:
- `σ_normalized(t)` = realized 7-day volatility normalized by a long-run baseline (e.g., 90-day vol)
- `k_v` = sensitivity coefficient (governance-set, e.g., 0.3)
- `LTV_floor` = minimum LTV that governance allows (e.g., 0.40 for ETH)

**Intuition:** When 7-day realized vol is 2x the 90-day baseline, the protocol treats the asset as if it's riskier than normal. An ETH position that would have 80% LTV in calm markets might drop to 65% LTV during a vol spike.

**Example:**
- BaseLTV(ETH) = 0.80
- 90-day baseline vol = 45% annualized
- Current 7-day vol = 90% annualized → σ_normalized = 2.0
- k_v = 0.30
- V_factor = max(0.40/0.80, 1 - 0.30 × (2.0 - 1.0)) = max(0.50, 0.70) = 0.70
- Effective LTV = 0.80 × 0.70 = 0.56

At double the normal volatility, ETH LTV compresses from 80% to 56%.

### L_factor: Liquidity Adjustment

```
L_factor(t) = min(1, DEX_Liquidity(t) / Liquidity_Baseline)
```

Where:
- `DEX_Liquidity(t)` = on-chain liquidity within ±2% of spot (from Uniswap v3 tick data or a dedicated liquidity oracle)
- `Liquidity_Baseline` = 30-day average liquidity at the same range

**Intuition:** Thin liquidity means liquidation slippage is high. If the DEX can only absorb $20M of ETH at ≤2% slippage (vs. a normal $100M), the protocol should be more conservative with LTV because liquidators cannot efficiently unwind positions.

### C_factor: Correlation Adjustment

For portfolios with multiple collateral assets:

```
C_factor = 1 - λ × (ρ_portfolio - ρ_baseline)
```

Where `ρ_portfolio` is the average pairwise correlation of collateral assets over the past 14 days. When all collateral assets are highly correlated (all DeFi tokens moving together), the portfolio offers less diversification than it appears to.

**Single-asset positions have C_factor = 1.0** (no portfolio adjustment needed).

---

## 5. Dynamic Liquidation Thresholds

### Separation from LTV

In standard protocols, the liquidation threshold (LT) is set ~5-10% above LTV to create a "safety buffer." In VALP, both are dynamic, but LT has its own additional adjustment:

```
LT(t) = min(LT_cap, LTV(t) + Buffer(t))
```

```
Buffer(t) = Buffer_base × (1 + k_speed × PriceVelocity(t))
```

Where:
- `PriceVelocity(t)` = rate of price decline over the past hour, normalized (0 = flat, 1 = -10% in 1 hour)
- `k_speed` = sensitivity to price velocity (e.g., 0.5)
- `Buffer_base` = minimum buffer in calm conditions (e.g., 0.05 = 5%)

**Intuition:** During a slow grind down, a 5% buffer gives liquidators plenty of time to act. During a fast crash, a 5% buffer may be eaten before the liquidation transaction confirms. VALP widens the buffer when price velocity is high.

### Liquidation Bonus

The liquidation bonus (the discount liquidators receive) is also dynamic:

```
LiqBonus(t) = LiqBonus_base + k_bonus × σ_normalized(t)
```

Higher volatility → larger liquidation bonus → stronger incentive for liquidators to participate despite higher gas and slippage risk.

**Risk:** A higher bonus increases the cost to the borrower (more collateral seized per unit of debt repaid). VALP caps this at `LiqBonus_max` = 15% to avoid punitive liquidations.

---

## 6. Risk-Adjusted Borrowing Power

### Portfolio Health Factor

VALP replaces the single-asset health factor with a portfolio-level risk score that accounts for correlation between collateral positions.

```
HealthScore = Σ(CollateralValue_i × LTV_i(t)) / TotalDebt
```

This is similar to Aave's health factor, but since LTV_i(t) is dynamic, the health score updates continuously without any user action.

### Borrowing Power Reduction Under Stress

When the protocol detects a systemic stress signal — defined as more than 30% of all collateral assets experiencing V_factor < 0.80 simultaneously — it activates **Borrow Compression Mode**:

- New borrows are restricted to 50% of normal borrowing power
- Existing positions are not touched (no forced deleveraging at protocol level)
- The mode lifts automatically when the condition clears

This is not a circuit breaker (which halts the protocol) — it's a soft restriction that slows leverage accumulation during the most dangerous periods.

---

## 7. Oracle-Driven Risk Management

### Oracle Requirements

VALP's dynamic parameters are only as good as the data feeding them. The protocol requires:

| Signal | Source | Frequency | Manipulation Resistance |
|--------|--------|-----------|------------------------|
| Spot price | Chainlink + Uniswap v3 TWAP | Per-block | Dual-source cross-check |
| Realized volatility | On-chain computation from price history | Every 4 hours | Stored rolling window |
| Liquidity depth | Uniswap v3 tick reader | Every 15 min | Multiple pool aggregation |
| Price velocity | On-chain from price feed deltas | Per-block | Windowed median |

### Oracle Manipulation Defense

The primary attack vector: an attacker manipulates the oracle to *increase* their LTV (oracle shows low vol → high LTV → borrow more than collateral is worth).

VALP defends against this by:

1. **Volatility floor:** V_factor can never exceed 1.0 (cannot make LTV higher than BaseLTV via oracle)
2. **Lagged volatility:** Volatility calculations use data from the past 7 days. An attacker would need to manipulate the oracle consistently for days — prohibitively expensive
3. **Dual oracle cross-check:** If Chainlink and TWAP diverge by >3%, the protocol uses the more conservative (lower) price for collateral valuation and the more conservative (higher) vol for risk parameters
4. **Governance floor on all dynamic parameters:** Governance sets `LTV_floor`, `LT_floor` — dynamic parameters cannot compress below these floors, preventing a manipulation that tanks LTV to zero and mass-liquidates users

---

## 8. Black Swan Handling

### Definition

A black swan for a lending protocol is any event where:
- Price moves faster than the liquidation pipeline can process
- Liquidators are unable or unwilling to participate (gas too high, DEX liquidity gone)
- Bad debt accrues to the protocol

### VALP's Three-Layer Defense

**Layer 1: Pre-emptive parameter compression (Continuous)**  
Dynamic LTV and LT tighten before a crash, not during. If vol has been rising for 3 days, LTV has been compressing for 3 days. Positions that become undercollateralized are liquidated while DEX liquidity still exists.

**Layer 2: Velocity circuit breaker (Reactive)**  
If ETH drops >15% in 1 hour:
- Borrowing is paused (new borrows only)
- LTV is snapped to `LTV_floor` immediately (not gradually)
- Liquidation bonus steps up to `LiqBonus_max` to maximize liquidator incentive
- Repayments remain open

**Layer 3: Bad debt socialization (Recovery)**  
If bad debt accrues despite layers 1 and 2:
- Bad debt is distributed proportionally to lenders in the affected pool (standard across most protocols)
- VALP additionally maintains a **Protocol Safety Reserve** funded by taking 10% of interest revenue during low-volatility periods (when risk is cheapest to bear)

### LUNA/UST Scenario Replay

Replay LUNA/UST collapse against VALP:

1. UST begins depegging → stablecoin volatility oracle signals elevated risk
2. V_factor for LUNA collateral begins compressing (LUNA/UST correlation high → C_factor also compresses)
3. Over 36 hours as LUNA enters death spiral, LTV has compressed from 0.50 to 0.35 → most positions already liquidated or users already deleveraged voluntarily
4. Final collapse (-99% in 48 hours) triggers velocity circuit breaker
5. Remaining positions are underwater — but exposure is smaller than it would have been under static parameters
6. Bad debt goes to Safety Reserve first, then lenders as last resort

**This doesn't prevent bad debt in a true black swan. It reduces the magnitude.**

---

## 9. Stress Tests

### Test 1: Gradual Bear Market (ETH -60% over 3 months)

| Week | ETH Price | V_factor | Effective LTV | Protocol Solvency |
|------|-----------|----------|---------------|-------------------|
| 0 | $3,000 | 1.00 | 80% | Healthy |
| 4 | $2,400 (-20%) | 0.88 | 70% | Healthy, some liquidations |
| 8 | $1,800 (-40%) | 0.78 | 62% | Manageable, steady liquidations |
| 12 | $1,200 (-60%) | 0.70 | 56% | Stressed but solvent |

**Result:** Dynamic LTV pre-emptively reduces exposure as the bear market develops. Liquidations are spread across 12 weeks rather than concentrated in a crash.

### Test 2: Flash Crash (ETH -30% in 1 hour)

- Velocity circuit breaker triggers at -15% mark
- Borrowing paused
- Remaining positions liquidated with elevated bonus
- Estimated bad debt: lower than static-parameter equivalent because:
  - Vol had been elevated for days before the crash (positions already partially compressed)
  - Circuit breaker paused new leverage accumulation mid-crash

### Test 3: Oracle Manipulation Attack

Attacker attempts to suppress volatility signal to inflate LTV:
- Attacks TWAP via large sustained position (expensive, multi-day)
- Chainlink divergence check catches the manipulation at day 2
- Protocol defaults to Chainlink price + elevated conservative vol estimate
- Attack is unprofitable: cost of TWAP manipulation > extra borrowing capacity gained

### Test 4: Liquidity Crisis Without Price Drop

Protocol at normal price, but Uniswap liquidity drops 80% (liquidity migration event):
- L_factor triggers → LTV compresses by ~20%
- New borrowing capacity reduced
- Existing positions not touched (no forced liquidation on liquidity alone)
- Liquidity recovers → LTV expands back over next few days

---

## 10. Tradeoffs

### What VALP gains vs. static parameter protocols

| Gain | Mechanism |
|------|-----------|
| Reduces bad debt during crashes | LTV already compressed before crash |
| Self-adjusting to market conditions | No governance lag |
| Liquidators better incentivized during high-risk periods | Dynamic bonus |
| Reduced systemic leverage accumulation before crashes | Borrow compression mode |

### What VALP sacrifices

| Cost | Explanation |
|------|-------------|
| Borrower UX complexity | Users must track dynamic LTV, not a fixed number |
| Oracle dependency increases | More attack surface (volatility, liquidity oracles) |
| Unpredictability | Users cannot know in advance exactly how much they can borrow next week |
| Potential for pro-cyclical liquidations | If V_factor compresses too fast during a crash, it can accelerate the liquidation cascade (partially mitigated by velocity circuit breaker pausing new borrows rather than forcing deleverage) |

### Open Problems

1. **Volatility bootstrapping:** New assets have no historical vol data. How do you set initial dynamic parameters?
2. **Cross-protocol contagion:** If multiple protocols adopt dynamic parameters simultaneously, a vol spike could cause synchronized LTV compression → synchronized liquidations → amplified crash (new systemic risk)
3. **MEV and dynamic parameters:** Searchers who can front-run parameter updates gain an edge. Does this create a new MEV category that harms regular users?

---

## Summary

VALP demonstrates that the governance-lag problem in lending protocols is solvable. By replacing static risk parameters with continuous functions of observable market signals, a lending protocol can be more capital-efficient in calm markets and more resilient in stressed ones — without waiting for a governance vote.

The core insight is that **the protocol's risk model should match market reality in real time, not in governance time.**

The hard open problems are oracle security, UX complexity, and the potential for dynamic parameters to introduce their own systemic risks through cross-protocol correlation. These are soluble engineering problems — they don't undermine the core design principle.
