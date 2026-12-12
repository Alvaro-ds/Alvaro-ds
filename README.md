<h1 align="center">Álvaro Dapena Salinas</h1>

<p align="center">
  <b>Creator of <a href="https://github.com/Alvaro-ds/stablestatus">StableStatus</a> · Blockchain Developer</b><br/>
  Smart contracts, DeFi protocols and regulatory data for stablecoins under EU MiCA<br/>
  Telematics Engineering student
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white" alt="Solidity"/>
  <img src="https://img.shields.io/badge/Foundry-1C1C1C?logo=ethereum&logoColor=white" alt="Foundry"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/OpenZeppelin-4E5EE4?logo=openzeppelin&logoColor=white" alt="OpenZeppelin"/>
</p>

---

## 🛡️ StableStatus — my main project

**[StableStatus](https://github.com/Alvaro-ds/stablestatus)** tracks the regulatory status of stablecoin issuers under the EU's **Markets in Crypto-Assets Regulation (MiCA)**.

On 8 October 2026 ESMA made it clear that crypto-asset service providers (exchanges, wallets, brokers) must stop offering non-compliant stablecoins, with a hard deadline of **8 January 2027**. To comply they have to know, token by token and chain by chain, whether each stablecoin is covered by a valid MiCA authorisation. The official ESMA register doesn't answer that on its own: it lists no contract addresses, most EMT white papers have no DTI code, the same ticker can belong to different issuers, and bridged tokens don't appear at all.

StableStatus closes that gap:

- **Daily automated ingest** of the ESMA interim MiCA register (EMT + ART), with tests run before every ingest.
- **Cross-checks against GLEIF, EBA and DNB** to verify LEIs and e-money licences (L1/L2 checks).
- **Full change history** (append-only), human-readable changelog, and GitHub issue alerts for critical events such as withdrawals or delistings.
- **Open data** (CC BY 4.0) and open code (MIT). Coming next: contract addresses per chain, a REST API + SDK, and a web dashboard.

> Built for CASPs that need sourced, auditable MiCA status data before the January 2027 deadline.

---

## ⭐ Featured projects

These are my own projects, designed and built from scratch.

| Project | What it is | Stack |
|---|---|---|
| **[StableStatus](https://github.com/Alvaro-ds/stablestatus)** | MiCA regulatory status data for stablecoin issuers, with a daily ingest pipeline from ESMA, GLEIF, EBA and DNB | TypeScript · GitHub Actions |
| **[GovFi](https://github.com/Alvaro-ds/GovFi)** | Full DeFi governance stack: x·y=k AMM, yield farming that mints a governance token, on-chain DAO with timelock and treasury. **168 tests** (unit, fuzz, invariant, integration) | Solidity · Foundry · OpenZeppelin |
| **[LP Membership Club](https://github.com/Alvaro-ds/LP-Membership-Club)** | Liquidity on a Uniswap V2 pair (WETH–USDC) with tiered membership NFTs that boost rewards, plus an NFT marketplace. Fork tests and an invariant suite | Solidity · Foundry · Uniswap V2 |
| **[NFT Staking Membership](https://github.com/Alvaro-ds/MembershipNFTStakingApp)** | ERC-20 + ERC-721 + staking, where holding the NFT unlocks staking and multiplies ETH rewards. NFT deployed on Arbitrum | Solidity · Foundry |

**What I focus on:** secure smart contract design (CEI, reentrancy guards, flash-loan-resistant voting, inflation and donation attack defences), thorough testing with Foundry (fuzz + invariants), and turning messy regulatory data into something machines can use.

---

## 📚 Blockchain Accelerator coursework

Repositories prefixed with **`blockchain-accelerator-`** are exercises from a blockchain development course. **They were built following an instructor's guidance**, so they show what I've learned rather than original designs.

<details>
<summary><b>See the full list (19 repos)</b></summary>

<br/>

| Area | Repositories |
|---|---|
| **DeFi** | [LendingAndBorrowing](https://github.com/Alvaro-ds/blockchain-accelerator-LendingAndBorrowing) · [LiquidityPool](https://github.com/Alvaro-ds/blockchain-accelerator-LiquidityPool) · [YieldFarmingPool](https://github.com/Alvaro-ds/blockchain-accelerator-YieldFarmingPool) · [SwapApp](https://github.com/Alvaro-ds/blockchain-accelerator-SwapApp) · [StakingApp](https://github.com/Alvaro-ds/blockchain-accelerator-StakingApp) · [Presale](https://github.com/Alvaro-ds/blockchain-accelerator-Presale) |
| **Governance** | [DAO](https://github.com/Alvaro-ds/blockchain-accelerator-DAO) |
| **NFTs** | [NFT](https://github.com/Alvaro-ds/blockchain-accelerator-NFT) · [NFTMarketplace](https://github.com/Alvaro-ds/blockchain-accelerator-NFTMarketplace) |
| **Security** | [Reentrancy](https://github.com/Alvaro-ds/blockchain-accelerator-Reentrancy) · [codeAndDecode](https://github.com/Alvaro-ds/blockchain-accelerator-codeAndDecode) |
| **Solidity fundamentals** | [CryptoBank](https://github.com/Alvaro-ds/blockchain-accelerator-CryptoBank) · [ConnectedSC](https://github.com/Alvaro-ds/blockchain-accelerator-ConnectedSC) · [PayableFunctions](https://github.com/Alvaro-ds/blockchain-accelerator-PayableFunctions) · [RequireTest](https://github.com/Alvaro-ds/blockchain-accelerator-RequireTest) · [TestContract](https://github.com/Alvaro-ds/blockchain-accelerator-TestContract) · [CryptoReal](https://github.com/Alvaro-ds/blockchain-accelerator-CryptoReal) · [calculator](https://github.com/Alvaro-ds/blockchain-accelerator-calculator) · [CalculatorFoundry](https://github.com/Alvaro-ds/blockchain-accelerator-CalculatorFoundry) |

</details>

<details>
<summary><b>Early experiments</b></summary>

<br/>

[TokenCryptoBank](https://github.com/Alvaro-ds/TokenCryptoBank) · [RewardToken-ERC20](https://github.com/Alvaro-ds/RewardToken-ERC20) · [escrow-smart-contract](https://github.com/Alvaro-ds/escrow-smart-contract) · [b2b-satablecoin-payment](https://github.com/Alvaro-ds/b2b-satablecoin-payment) · [crypto-payments-dashboard](https://github.com/Alvaro-ds/crypto-payments-dashboard)

</details>

---

## 🛠️ Tech stack

- **Smart contracts:** Solidity, Foundry (forge, fuzz and invariant testing), OpenZeppelin, Uniswap V2
- **Tooling:** TypeScript, Node.js, pnpm, GitHub Actions
- **Networks:** Ethereum, Arbitrum

---

<p align="center">
  <i>Open to collaborations on DeFi, smart contract security and MiCA compliance tooling.</i>
</p>
