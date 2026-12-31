# Protocol Documentation

Public technical and commercial documentation for the DeFi payment protocol built for Chilean and LatAm markets.

**🇬🇧 Full English translations of every document in this repo are available under [`/en`](en/README.md).** The files below are the original working versions (mixed Spanish/English); `/en` is a clean, fully English mirror of the same content.

**Try it:** the simplified app is live at **https://greyvalley.xyz/app** (Swap, Lend/Borrow, Vaults, Portfolio and Riverside, the business area); the business program (GV District) is at **https://greyvalley.xyz/distrito**. Early-stage public software: no external users yet, use small amounts.

---

## What is this?

A DeFi protocol that connects Chilean fiat (CLP) to on-chain liquidity, enabling:
- **International payments** at 0.66% vs 2.5–3.5% SWIFT
- **Yield on stablecoins** via the corredor liquidity pool
- **Cross-border corredor** Chile ↔ USD ↔ EUR ↔ LatAm destinations
- **Institutional-grade compliance** under Ley Fintech 21.521 + Ley 21.719

The core stack: WebAssembly canisters on a distributed blockchain network with ~2 second finality, native Ethereum signing (no bridges), and native HTTPS Outcalls (no oracles).

---

## Documentation Index

### Architecture
| Document | What's inside |
|----------|--------------|
| [Technical Overview](architecture/tech-overview.md) | Full stack comparison, consensus mechanics, tECDSA, HTTPS Outcalls, data privacy (Ley 21.719) |
| [Corredor Mechanics](architecture/corredor-mechanics.md) | How the payment corridor works, SWIFT comparison, Koywe bridge architecture, partner model |
| [Engineer Pitch](architecture/engineer-pitch.md) | Current code state, deployment instructions, LatAm market positioning |

### Product
| Document | What's inside |
|----------|--------------|
| [GreyValley in 3 minutes](product/overview.md) | What the simplified app does, who it is for and what it is not |

### Finance
| Document | What's inside |
|----------|--------------|
| [Tokenomics](finance/tokenomics.md) | PXRM supply, distribution, vesting, APR model (§2), epoch tiers, fee split |
| [Genesis Round](finance/genesis-round.md) | Co-founder program, tiers, captation scenarios, pool sizing |

### Legal
| Document | What's inside |
|----------|--------------|
| [Regulatory Framework](legal/regulatory.md) | CMF sandbox (Art. 90 Ley 21.521), SFA-Sandbox integration, compliance roadmap |
| [SFA Integration](legal/sfa-integration.md) | Complete open finance API reference (PISP/AISP/FAPI 2.0) |

### Partnerships
| Document | What's inside |
|----------|--------------|
| [Market-maker guide](partnerships/market-maker-guide.md) | Commercial summary of the corridor partner model, no technical jargon |
| [ODL Agreement Template](partnerships/odl-agreement.md) | Conditional ODL Service Agreement — for prospective ODL corridor partners |

### Testing
| Document | What's inside |
|----------|--------------|
| [Tester Guide](testing/tester-guide.md) | Real, honest pre-launch testing guide — what's confirmed working, what's a known real bug, how to report findings |

---

## Current Status

The protocol is **live on mainnet** with the following components operational:
- PXRM token ledger (ICRC-1/ICRC-2, ~5M supply — deflationary model; see Tokenomics for the 2026-08-30 correction: a small welcome-fund mint means supply is no longer strictly fixed)
- Protocol backend (vaults, yield calculation, staking)
- Frontend (React PWA, accessible from mobile browser)
- Oracle (price feeds every 300s)
- CDP (collateralized debt, vUSD mint live)
- Fee splitter, API gateway, staking canister

In development: Koywe on/off-ramp bridge, sCLP corridor (pending CMF approval), governance canister activation.

> ⚠️ **Correction (2026-10-22, verified on-chain).** Two lines above are out of date:
> - **Oracle:** it no longer refreshes every 300 s. Each asset has its own timestamp (ICP, BTC and ETH from Internet Computer's XRC; LINK from CoinGecko; CLP and EUR from mindicador.cl with a fallback). During testing it refreshes every few hours and on demand: every contract that uses a price rejects one older than 25 minutes and asks the oracle for a new one first.
> - **CDP:** minting new vUSD is switched off (`vusdMint = false`). The fiat corridor and sCLP are off too (`bridge = false`), with no fiat partner connected; governance is deployed in `Sandbox` status.
>
> Also live since the last update, in the simplified app (`/app`):
> - **Lend / Borrow:** a ckUSDC credit pool against ckBTC or ckETH. It is permissionless and has no legal opinion yet; see `legal/regulatory.md` §13.
> - **ICPSwap route fee:** GreyValley charges 0.22% when a swap is routed through ICPSwap, half of it for the referring partner (since 2026-10-16).
> - **Limit and Auto orders:** limit orders and recurring purchases through the `limit_orders` canister.
>
> Details: `product/overview.md`.
>
> ⚠️ **Correction (2026-12-26, verified on-chain).** The `vusdMint` and `bridge` flags above are informational: no
> contract checks them. The CDP has stayed open (only the founder has used it); since 2026-12-23 new collateral is
> capped (ICP up to 200 ICP in total, PXRM blocked) and there are no open CDPs. The fiat corridor is stopped by the
> `governance` canister (`is_operational = false`); the backend flag now reads `bridge = true` and only changes labels.
> The ICPSwap route, and its 0.22% fee, has been paused since 2026-12-02, when ICPSwap went withdraw-only. New since
> October: deposits from Ethereum into the CLP/USD corridor (ckUSDC side), withdrawals to Ethereum through
> `bridge_canister` (with a fee), BTC/SOL/ETH in and out through DFINITY's minters, and ICP as Lend collateral.
> Details: `legal/regulatory.md` §13.1.
>
> ⚠️ **Correction (2026-12-30, checked in the code and on-chain).** The 2026-12-26 note above about the flags was
> wrong: both are enforced. With `vusdMint = false`, `cdp.open_cdp` refuses to open a CDP, so **no new vUSD can be
> minted**. With `bridge = false`, `api_gateway` `/v1/payments` answers 503; the corridor engine is also stopped by
> `governance` (`is_operational = false`). Both flags read `false` today.

---

## Contact

Philippe Ducasse La Rivera — Founder  
Contact via GitHub issues on this repository, or through official GreyValley Protocol channels.

For ODL partnership inquiries, see the [ODL Agreement Template](partnerships/odl-agreement.md).

---

*2026-09-18 · Real corridor fee: 0.66% (66 bps, verified on-chain via getFeeBps on the corridor canister; previously 0.22%, 0.20%, and 0.5% in earlier versions) · Broken link to "APR Model" fixed — that content lives in Tokenomics §2, it never existed as a separate file · Protocol documentation is updated as the codebase evolves.*
