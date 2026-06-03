# Case Study 2: Tokenized Stocks as DeFi Collateral

**Theme:** Capital Market Convergence  
**Research Question:** How can tokenized equities become productive assets in DeFi?

---

## Table of Contents

1. [The Opportunity and Why It's Hard](#1-the-opportunity-and-why-its-hard)
2. [The RWA Landscape](#2-the-rwa-landscape)
3. [Core Problems to Solve](#3-core-problems-to-solve)
4. [Collateral Framework](#4-collateral-framework)
5. [Oracle Design for Equity Collateral](#5-oracle-design-for-equity-collateral)
6. [Liquidation Engine Design](#6-liquidation-engine-design)
7. [Corporate Actions Handling](#7-corporate-actions-handling)
8. [Risk Matrix](#8-risk-matrix)
9. [User Flows](#9-user-flows)
10. [Tradeoffs](#10-tradeoffs)

---

## 1. The Opportunity and Why It's Hard

**The opportunity:** Global equity market cap is approximately $100T. DeFi's total TVL has peaked around $180B. If even 1% of equity market cap could be productively deployed as DeFi collateral, it would represent a 5x increase in available collateral. More importantly, it would allow equity holders to access liquidity without selling — a core use case for wealthy holders of concentrated stock positions who currently must use TradFi prime brokerage (minimums: $5M+, fees: significant).

**The core difficulty:** Equities are not like crypto.

| Property | Crypto (ETH) | Equities (NVDA) |
|----------|-------------|-----------------|
| Trades | 24/7 | Market hours only |
| Price feed | Continuous | Continuous during hours, stale after close |
| Dividends | N/A (mostly) | Quarterly cash distributions |
| Corporate actions | N/A | Splits, reverse splits, mergers, delistings |
| Settlement | Immediate on-chain | T+1 (improving) or T+2 |
| Custody | Self-custody possible | Requires regulated custodian |
| Jurisdiction risk | Protocol risk | Regulatory/legal risk |

Each of these differences is a potential failure mode for a naïve collateral design.

---

## 2. The RWA Landscape

### Current Tokenized Equity Projects

**Backed Finance (bSTOCKS)**  
- Issues ERC-20 tokens backed 1:1 by real shares held at a Swiss custodian
- KYC/AML required; not permissionless
- Primarily used for OTC settlement, not yet DeFi-integrated
- No dividend distribution mechanism on-chain

**Ondo Finance (OUSG, USDY)**  
- Focus on tokenized Treasuries and money market funds, not equities
- Has built the compliance and custody layer but hasn't tackled equity volatility problems

**Dinari (dShares)**  
- Issues fractional tokenized shares with SEC-compliant framework
- Active on Base/Arbitrum
- Working on DeFi integrations, but collateral framework is nascent

**Mirror Protocol (Terra — post-mortem)**  
- Created "synthetic" tokenized stocks via oracle price feeds, no actual share backing
- Worked during bull market; failed completely during LUNA collapse because collateral (UST/LUNA) was correlated with everything
- Critical lesson: **synthetic exposure without real backing collapses when oracle/backing asset correlation breaks**

### What's Missing

The current ecosystem has solved the custody and issuance layer (regulated custodian holds shares, protocol issues tokens). What hasn't been solved:

1. A robust oracle design for after-hours and market-closed states
2. A collateral framework that accounts for equity-specific risks
3. A liquidation engine that can handle stale prices and gapped opens
4. Corporate action handling that doesn't require manual protocol intervention

---

## 3. Core Problems to Solve

### Problem 1: Market Hours Mismatch

DeFi runs 24/7. NYSE/NASDAQ are open 9:30 AM–4:00 PM ET on weekdays, closed weekends and holidays. This creates 65%+ of calendar time where the "true" price of equity collateral is unknown.

During market-closed hours:
- Futures markets provide some signal (S&P 500 futures trade nearly 24/7)
- Options implied vol gives a range of expected outcomes
- Individual stock prices are genuinely unobservable except via ADRs or dark pools

**Risk:** A major earnings miss or macro event occurs after close. The stock will gap down at open. If a DeFi protocol is marking collateral at the last close price, it may continue extending credit at a price that will be 20% lower in 9 hours.

### Problem 2: Oracle Updates After-Hours

Even if we accept that we can't know the exact price, we need a principled model for:
- What value to assign collateral during market-closed hours
- How to handle known catalysts (earnings, Fed decisions) that occur outside market hours
- How aggressively to haircut the last-known price as time-since-last-trade increases

### Problem 3: Dividend Distribution

Shareholders of NVDA receive quarterly dividends. If tokenized NVDA is used as DeFi collateral:
- Who receives the dividend? The custodian? The token holder? The protocol?
- If the token holder receives dividends while their tokens are locked as collateral, the mechanism is complex
- If dividends are not passed through, the token has lower economic value than the underlying share

### Problem 4: Stock Splits

NVDA split 10:1 in June 2024. If a user holds 1 tokenized NVDA token at $1,200 pre-split, they should hold 10 tokens at $120 post-split. This requires:
- Oracle detection of the split event
- Token supply adjustment or token migration
- Collateral value calculation update across all active positions

### Problem 5: Delisting Risk

Companies get delisted (bankruptcy, going private, regulatory issues). A delisted equity:
- Has uncertain or zero value
- May have no liquid market for liquidators to reference
- Requires emergency wind-down of all collateral positions

---

## 4. Collateral Framework

### Asset Tier Classification

Not all stocks are equally suitable as DeFi collateral. VALP introduced dynamic LTV; here we define static tiers that determine baseline parameters.

**Tier 1 — Core Large Cap**  
*Criteria:* Market cap > $200B, average daily volume > $1B, S&P 500 constituent, options market depth > $500M open interest  
*Examples:* AAPL, MSFT, NVDA, GOOGL, AMZN  
*Base LTV:* 70%  
*Rationale:* Deep liquid markets, strong price discovery, predictable corporate action cadence, global liquidity even in stress

**Tier 2 — Large Cap**  
*Criteria:* Market cap $20B–$200B, ADV > $200M, listed on major exchange  
*Examples:* AMD, TSLA, META, JPM  
*Base LTV:* 55%  
*Rationale:* Still liquid but more volatile, less predictable. TSLA is a special case — high vol justifies lower LTV despite large cap.

**Tier 3 — Mid/Small Cap**  
*Criteria:* Market cap $500M–$20B  
*Examples:* Most S&P 400/600 constituents  
*Base LTV:* 35%  
*Rationale:* Genuine liquidity risk during stress. Liquidation slippage could be severe. Only sophisticated users should use these.

**Tier 4 — Ineligible (for now)**  
- Market cap < $500M
- Foreign-listed without US ADR
- Recent IPO (< 2 years)
- Companies under SEC investigation or facing material litigation

### Collateral Value During Market Hours

During market hours (9:30 AM–4:00 PM ET):

```
CollateralValue = TokenBalance × PriceFeed × (1 - SlippageHaircut)
```

Where:
- `PriceFeed` = NBBO midpoint from a regulated market data provider, delivered via Chainlink or similar
- `SlippageHaircut` = estimated liquidation slippage based on position size vs. ADV

```
SlippageHaircut = max(0.01, 0.15 × (PositionValue / ADV))
```

A position equal to 1% of ADV has a 0.15% haircut. A position equal to 10% of ADV has a 1.5% haircut. This scales continuously with position size to disincentivize very large positions in less-liquid names.

---

## 5. Oracle Design for Equity Collateral

This is the hardest problem. The solution has three modes.

### Mode 1: Market Open (9:30 AM–4:00 PM ET)

- Use real-time NBBO midpoint delivered by Chainlink oracle updated every 60 seconds
- Cross-reference against consolidated tape data for manipulation detection
- If oracle is stale >5 minutes → switch to Mode 2 conservatively

### Mode 2: After-Hours / Pre-Market (4:00 PM–9:30 AM ET, includes weekends)

The protocol cannot know the exact current price but can establish bounds:

```
After-Hours Price Estimate = Last Close Price × After-Hours Adjustment Factor
```

```
After-Hours Adjustment Factor = 1 - α × Hours_Since_Close - β × Earnings_Flag - γ × Macro_Event_Flag
```

Where:
- `α = 0.003` per hour (0.3% haircut per hour since last close, up to 8% max overnight)
- `Earnings_Flag = 1` if earnings are due within 7 days (adds 5% haircut due to jump risk)
- `Macro_Event_Flag = 1` if major scheduled macro event in next 24 hours (Fed meeting, CPI, etc.) (adds 2% haircut)

**Maximum after-hours haircut: 15%**

This means:
- NVDA at $1,000 at close on a normal Tuesday → valued at ~$977 at midnight (2.3% haircut for 8 hours)
- NVDA at $1,000 before earnings → valued at ~$927 (5% earnings premium + overnight haircut)

This is conservative but appropriate. If a user needs maximum borrowing capacity, they should borrow during market hours.

### Mode 3: Gapped Open Detection

At market open, the protocol compares the opening price to the last close:

```
Gap = (Open Price - Last Close) / Last Close
```

If Gap < -10% (sudden large gap down):
- **Suspend new borrows** against that collateral for 1 hour
- **Initiate liquidation monitoring**: check all positions against new price; flag unhealthy positions
- **Give liquidators 30 minutes** to submit liquidations before automated backstop

Rationale: A forced liquidation into a gapped-down market with thin liquidity is the worst possible outcome. A brief pause lets the market stabilize and liquidators compete before the backstop mechanism triggers.

### Why Not Synthetic Prices?

Mirror Protocol tried using oracle prices without actual backing. The problem: when the oracle price diverges from reality (market stress, oracle lag, manipulation), the protocol extends credit based on a fictional price. The actual collateral — when liquidated — is worth less.

VALP insists: **the oracle is only as reliable as the underlying market it reflects. If the market is closed, we don't know the price — we should behave accordingly.**

---

## 6. Liquidation Engine Design

### Standard DeFi Liquidation (Reference)

In Aave/Compound, when Health Factor < 1:
1. Anyone can call `liquidate(user, collateralAsset, debtAsset, amount)`
2. Liquidator repays up to 50% of debt
3. Receives collateral + liquidation bonus
4. Health factor rises above 1 → done

This works for crypto because:
- Liquidators can source liquidity on DEXs 24/7
- Price is always discoverable
- Liquidation can complete in one block

For tokenized equities, this fails at step 3: **liquidators cannot sell the equity collateral on a DEX during market-closed hours.** There is no Uniswap pool for tokenized NVDA with sufficient depth.

### VALP Equity Liquidation Engine

The liquidation process has different behavior based on market state:

**During Market Hours:**

1. Unhealthy position detected (Health Factor < 1)
2. Dutch auction: liquidation bonus starts at 5%, increases 1% per 5 minutes (up to 15% max)
3. Liquidator repays debt, receives tokenized equity at discount
4. Liquidator sells equity either:
   - To another DeFi buyer (secondary market)
   - Via custodian redemption → broker sale → proceeds returned on-chain (T+1 or T+2 settlement)

**During Market-Closed Hours:**

1. Unhealthy position detected
2. Position is **flagged, not immediately liquidated**
3. Borrower is notified: "Your position will be liquidated at market open if not corrected"
4. Borrower has until market open to add collateral or repay debt
5. At market open: if still unhealthy, Dutch auction commences immediately

**Rationale for delay:** Forcing liquidation at a stale after-hours price would:
- Potentially liquidate positions that would be healthy at the actual opening price
- Create bad debt if the stale price is above the real opening price
- Benefit liquidators who can front-run the open with a pre-positioned redemption

The 8-hour after-hours haircut plus the standard buffer means that a position must be significantly underwater to be flagged during off-hours — it's not a marginal case.

### Liquidation Settlement

When a liquidator receives tokenized equity and wants to exit:
- **On-chain secondary market:** If liquidity exists in a permissioned pool
- **Custodian redemption:** Liquidator sends tokens to custodian → custodian sells underlying shares → proceeds arrive on-chain after T+1/T+2 settlement

The T+1/T+2 settlement lag creates a **bridge risk**: between when the liquidation occurs and when the liquidator receives USD, equity prices can move further. Liquidators price this into their bid. The protocol should not assume instant settlement.

---

## 7. Corporate Actions Handling

### Dividends

**Preferred model: Dividend Accumulation, Not Distribution**

When the custodian receives a cash dividend:
- The dividend is not immediately distributed to token holders
- Instead, it's accumulated in a **Dividend Reserve** contract
- Token holders can claim their accrued dividends at any time
- If tokens are locked as collateral, dividends continue to accrue (claimable after unlocking)

This approach avoids:
- On-chain distributions to millions of addresses (gas)
- Dividend timing complexity (record date vs. payment date)
- Collateral value discontinuities at dividend dates

**Dividend Yield as Collateral Adjustment:**  
High-dividend stocks (3%+ yield) should receive a slight LTV premium because the dividend stream represents additional economic value. This is complex to implement and probably deferred to v2.

### Stock Splits

When a 10:1 split is announced:
1. The protocol's oracle detects the corporate action via the data feed
2. A migration window opens: users with the old token can convert 1 → 10 new tokens
3. After the window, old tokens are deprecated and valued at 0 (burn mechanism)
4. All collateral positions must be migrated before the window closes (automated migration with user consent)

The difficult case: the split is announced during an active collateral position. The protocol must:
- Keep the position open
- Migrate the collateral tokens
- Revalue at the new per-share price

In practice, stock splits in large cap companies (the Tier 1 universe) are announced weeks in advance. The protocol has time to prepare.

### Delisting

This is the most severe corporate action. A delisting can be:
- **Involuntary (bankruptcy):** Stock goes to zero; collateral is worthless
- **Voluntary (going private):** Stock is bought at a premium; collateral is actually worth more
- **Exchange transfer:** No economic impact but operational complexity

**Protocol response to delisting announcement:**
1. Freeze new borrows against the asset immediately
2. Reduce LTV to 0% (no new borrowing power)
3. Give existing borrowers 30 days to unwind voluntarily
4. After 30 days: protocol initiates forced redemption via custodian and clears all positions

**Bankruptcy scenario (worst case):**
- Delisted at ~$0
- Bad debt accrues to protocol
- Safety reserve covers first loss
- Lenders bear residual bad debt proportionally

Mitigation: The Tier system and governance whitelisting process should catch deteriorating credits before bankruptcy. A company's progression from Tier 1 → Tier 2 → Tier 3 → Ineligible tracks its declining risk profile. Active monitoring of credit default swap spreads for whitelisted equities is a governance responsibility.

---

## 8. Risk Matrix

| Risk | Probability | Impact | Mitigation | Residual Risk |
|------|-------------|--------|------------|---------------|
| Gap-down open > 20% | Low (5–10% per year per stock) | High | After-hours haircut, market open suspension | Medium |
| Oracle staleness | Medium | High | Multi-source oracle, after-hours adjustment | Low |
| Custodian failure | Very low | Catastrophic | Regulated custodian with insurance, diversification | Low |
| Dividend mechanism exploit | Low | Medium | Dividend accumulation model, no on-chain distribution | Low |
| Stock split migration failure | Low | Medium | Automated migration with 30-day window | Low |
| Delisting (bankruptcy) | Very low per stock | High (per exposure) | Tier system, concentration limits | Medium |
| Regulatory action (tokenization banned) | Unknown | Catastrophic | Legal structure via regulated issuers (Backed, Dinari) | High — unmitigable |
| Liquidation settlement lag exploit | Medium | Medium | T+1/T+2 accounted for in bonus pricing | Low |
| Smart contract exploit on bridge | Medium | High | Audits, bug bounty, insurance | Medium |

### Concentration Limits

No single equity should constitute more than:
- 20% of total collateral TVL
- 10% for any single Tier 2 asset
- 5% for any single Tier 3 asset

This prevents a single delisting or corporate event from being a protocol-ending event.

---

## 9. User Flows

### Flow 1: Borrow USDC Against Tokenized NVDA

```
User holds 100 tokenized NVDA @ $1,200 = $120,000 collateral value
After-hours adjustment: $120,000 × 0.95 = $114,000 (earnings week, -5% flag)
Tier 1 LTV: 70%
Max borrow: $114,000 × 0.70 = $79,800 USDC

User borrows $60,000 USDC
Health Factor = $79,800 / $60,000 = 1.33 → Healthy
```

At market open, NVDA gaps down 8%:
```
New collateral value = $120,000 × 0.92 = $110,400
Max borrow at new price: $110,400 × 0.70 = $77,280
Health Factor = $77,280 / $60,000 = 1.29 → Still healthy
```

At market open, NVDA gaps down 25% (catastrophic earnings miss):
```
New collateral value = $120,000 × 0.75 = $90,000
Max borrow: $90,000 × 0.70 = $63,000
Health Factor = $63,000 / $60,000 = 1.05 → Borderline
Liquidation threshold hit → Dutch auction begins
```

The after-hours haircut didn't save this position because the gap was extreme. The user was warned at -5% earnings haircut but chose to maintain a levered position through earnings.

### Flow 2: Leveraged Long via Recursive Borrowing

```
User has 100 tokenized AAPL @ $200 = $20,000
Deposit as collateral, borrow $14,000 USDC (70% LTV)
Buy $14,000 more tokenized AAPL = 70 more shares
Deposit additional 70 shares, borrow $9,800 USDC
Buy 49 more shares...
```

Effective leverage: ~3.3x with full recursive loop. Risk: all positions move together; AAPL down 30% wipes the position.

The protocol should consider: should recursive loops with the same asset be capped? A 2x leverage cap on single-asset loops would reduce systemic risk. This is a governance decision.

---

## 10. Tradeoffs

### What Works

- Unlocks $100T+ of equity capital for DeFi use cases
- After-hours haircut framework handles the most dangerous failure mode conservatively
- Tier system channels liquidity to the most manageable assets
- Dividend accumulation avoids on-chain distribution complexity

### What's Hard

| Challenge | Why It's Hard |
|-----------|---------------|
| Custodian dependency | Protocol is as safe as its legal entity. Decentralization is compromised. |
| Market-hours UX | Users must understand why their borrowing power changes at 9:30 AM |
| T+1/T+2 settlement lag | Liquidators price in settlement risk — liquidation bonuses must be larger than pure crypto |
| Regulatory uncertainty | Tokenized equity is a regulated security in most jurisdictions. KYC/AML required. |
| Governance whitelisting | Deciding which stocks are eligible requires continuous active governance |

### The Regulatory Constraint Is Not a Technical Problem

Every other problem in this document is solvable with smart contract design. The regulatory constraint — that tokenized equities are securities, requiring KYC, licensed custodians, and jurisdiction-specific legal structures — cannot be engineered away.

This means tokenized equity as DeFi collateral will be:
- **Permissioned by design** (not permissionless like crypto collateral)
- **Geographically limited** (different legal structures per jurisdiction)
- **Custodian-dependent** (counterparty risk that doesn't exist in native crypto)

This doesn't make it a bad idea. It makes it a different idea — hybrid finance (HyFi) rather than pure DeFi. The capital efficiency gain justifies the compliance overhead for the right user segment.

---

## Summary

Tokenized equities can become productive DeFi collateral if the protocol is designed around the structural differences between equity and crypto markets. The key insights:

1. **After-hours is not a bug, it's a design constraint.** Build around it with principled haircuts.
2. **The oracle must know what it doesn't know.** During market-closed hours, widen uncertainty bounds rather than pretending to know the price.
3. **Liquidation for RWAs is not atomic.** T+1/T+2 settlement is a first-class protocol concern.
4. **Corporate actions are rare but catastrophic if unhandled.** Build the migration and wind-down machinery before launch.
5. **Regulatory structure determines who can use this.** The design is only as decentralized as its legal wrapper.
