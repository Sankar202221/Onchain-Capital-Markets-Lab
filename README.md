# DeFi Research Portfolio

A research series covering the full on-chain capital stack — from credit markets and real-world assets to trading infrastructure and protocol security. Each case study goes beyond description to propose original mechanisms, formalize risk models, and stress-test designs against real failure modes.

---

## Case Studies

| # | Title | Theme | Signal |
|---|-------|--------|--------|
| 1 | [Volatility-Adaptive Lending Protocol (VALP)](./01-VALP/README.md) | Credit Markets | Credit Market Designer |
| 2 | [Tokenized Stocks as DeFi Collateral](./02-tokenized-stocks-collateral/README.md) | Capital Market Convergence | RWA & On-Chain Capital Markets |
| 3 | [Adaptive Perpetual Exchange Design](./03-adaptive-perps/README.md) | Market Microstructure | Market Structure Researcher |
| 4 | [Exploit → Redesign Series](./04-exploit-redesign/README.md) | Security Through Economics | Protocol Risk Researcher |

---

## Why These Four

These case studies were selected because together they cover every major pillar of on-chain finance:

```
Credit (VALP) ──────────────────────────────► How capital is priced and allocated
RWAs (Tokenized Stocks) ────────────────────► How off-chain assets enter the stack
Perps (Adaptive Exchange) ──────────────────► How leverage and risk are structured
Security (Exploit → Redesign) ──────────────► How protocols fail and how to fix them
```

Each case study is structured as:
- **Research question** — the specific problem being solved
- **Existing models** — what protocols currently do and where they fall short
- **Proposed mechanism** — original design with formal notation where needed
- **Stress tests** — what breaks the design and under what conditions
- **Tradeoffs** — what is sacrificed to gain what

---

## Research Approach

Every design here starts from first principles rather than incremental modification of existing protocols. The research question is always: *what does an economically correct version of this system look like, ignoring legacy constraints?*

From there, tradeoffs are introduced to meet real-world constraints: oracle latency, gas costs, governance friction, liquidity fragmentation, and adversarial actors.

---

## Author

Independent DeFi researcher. Focus areas: credit market design, RWA integration, market microstructure, and protocol risk.
