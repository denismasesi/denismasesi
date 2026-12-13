# Denis Masesi

**Quantitative Researcher & Smart Contract Security Researcher**  
Founder, **Reentracy Labs**

I spend my days modeling quantitative risk and market microstructure, and my evenings studying the smart contracts behind DeFi protocols. I’m drawn to the moments when a financial model meets the constraints of the EVM. A price arrives late, a calculation rounds down, or liquidity disappears just when a position needs to be closed.

In both fields, I start with the same question. **Which assumptions have to hold for the result to be trustworthy?**

## Current Focus

- **Quantitative research** — Statistical arbitrage, volatility modeling, and systematic replication of empirical finance papers. I’m particularly interested in how much of a reported result survives transaction costs, execution delays, and changes in market conditions.
- **Smart contract security** — Solidity, EVM internals, and the economic rules behind automated market makers, lending pools, and ERC-4626 vaults. I’m developing my review skills through independent study and preparing to participate in public bug bounty programs.
- **Reentracy Labs** — I’m building an independent security research and protocol auditing practice with a focus on the financial assumptions embedded in smart contracts.

## Research & Track Record

I keep my public study notes separate from formal findings. My current starting point is [**denismasesi/learn**](https://github.com/denismasesi/learn).

| Research area | Questions I’m working on | Current work |
| --- | --- | --- |
| Quantitative finance | How much of a trading signal survives realistic execution costs? | Paper replication and sensitivity analysis |
| DeFi accounting | When a vault converts assets into shares, who receives the rounding difference? | [Security study notes](https://github.com/denismasesi/learn) |
| Protocol risk | How does a lending market value collateral when its price feed falls behind the market? | Oracle assumptions and liquidation mechanics |
| EVM internals | How do storage layout and call context affect what a contract can change? | Solidity and EVM exercises |

<!-- Add direct links to public replications and personal bounty profiles as they become available. For each published finding, include the date, protocol, your contribution and the public report. -->

## Methodology & Tooling

### Quantitative modeling

When I replicate a paper, I start with the authors’ assumptions and try to reproduce one central result. Then I change one assumption at a time. If a small change in execution timing explains most of the return, that tells me more about the strategy than the headline performance figure alone.

**Tools and methods** · Python, NumPy, SciPy, statistical modeling, stochastic calculus, and backtesting.

### Smart contract auditing

I start with the protocol’s accounting. Who owns the assets, who can move them, and what should each participant be able to claim? I write those expectations down before tracing how the contract updates balances.

For example, a vault can account for every unit it holds and still pay two equal shareholders different amounts. That’s why I look at both the total balance and the outcome for each participant.

**Tools and methods** · Solidity, Yul, Foundry for fuzzing and invariant testing, Slither for static analysis, and Halmos for symbolic testing.

---

I’m open to security research collaborations, private protocol reviews, and conversations about quantitative finance and DeFi risk. [Reach me on X](https://x.com/denismasesi).
