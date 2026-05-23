# Primitives exposed by `@floatrouter/sdk`

This document answers the two questions that the [Arc Open Source Showcase](https://forms.gle/ok3Gr9zhmHnApvK48) brief asks every submission to address.

---

## 1 — What primitives does this repo expose?

Five composable building blocks any Arc builder can fork, import, or ship on top of:

### 1.1 `wrapAgent(agent, options)`

One-call yield middleware for any Circle Agent Wallet. Pass in a wallet, get back the same wallet with `park`, `withdraw`, `wrapPayment`, and `gatewayRecall` attached.

```ts
import { wrapAgent } from '@floatrouter/sdk';

const flo = wrapAgent(myAgent, { strategy: 'balanced', vault: 'USYC' });
const safePay = flo.wrapPayment(executePayment);
//  ↑ auto-recalls from USYC if liquid balance is short, then pays.
```

The 10-minute integration story for retrofitting yield onto an existing agent. Nothing else in the Arc ecosystem does this in one line.

### 1.2 `FloatClient` — the underlying orchestrator

If `wrapAgent` is too high-level, `FloatClient` exposes the raw primitives: `park(amount)`, `withdraw(amount)`, `requirePaymentBalance(amount)`. Useful for builders who want fine-grained control or are building their own decision engine on top.

### 1.3 `CircleCliAdapter` — Circle Agent Wallet CLI wrapper

A standalone, reusable Node.js wrapper for the Circle Agent Wallet CLI (`circle wallet *` commands). Handles subprocess management, JSON parsing, terms-acceptance gating, session-expiry detection, and HTTP fallback via `CIRCLE_API_KEY`.

**Useful even for projects that have nothing to do with yield** — any Arc app that wants to call the Circle CLI from Node can lift this file as-is.

### 1.4 `gatewayRecall(params)` — Circle Gateway cross-chain recall

A complete, working reference implementation of Circle Gateway's 6-step burn-attest-mint flow: build burn intent → sign EIP-712 typed data → POST to Gateway API → receive attestation → submit `gatewayMint` on destination chain → wait for confirmation.

This pattern is documented in Circle's docs but very few public codebases show the full client-side flow end-to-end. Forking this is the fastest way to add cross-chain USDC to any Arc app.

### 1.5 `FloatVault.sol` — reference vault contract

A minimal Solidity vault for USDC → USYC routing on Arc, deployed and verified at `0xfAe6a9D5b0835ca7e9B090eCe0f57C14899BeDA6` on Arc Testnet. Forkable as the starting point for any USDC-collateralized yield product.

---

## 2 — What does this add compared to the `circlefin/arc-*` reference repos?

The existing Arc reference codebases cover two specific flows:

| Repo | Layer |
|---|---|
| [`circlefin/arc-commerce`](https://github.com/circlefin/arc-commerce) | Checkout and commerce flows |
| [`circlefin/arc-p2p-payments`](https://github.com/circlefin/arc-p2p-payments) | Peer-to-peer USDC transfers |

`@floatrouter/sdk` covers the **layer in between**: what USDC does when it's *not* being spent — the idle moments between actions.

### Specific additions

- **Yield routing.** No other open codebase in the Arc ecosystem currently exposes a one-call yield wrapper for Circle Agent Wallets.
- **Cross-chain recall reference.** `gatewayRecall()` is the first open-source end-to-end Circle Gateway burn-attest-mint client implementation we're aware of.
- **Sub-5s recall on Arc.** The SDK's recall path uses direct `eth_getTransactionReceipt` polling rather than CLI subprocess calls, achieving recall confirmation in under five seconds end-to-end on Arc Testnet.
- **Strategy presets.** Three named liquid-reserve ratios (`aggressive` / `balanced` / `conservative`) so builders don't have to design their own threshold tuning before shipping.
- **Production-ready CLI wrapping.** The `CircleCliAdapter` handles edge cases — Terms gating, session expiry, HTTP 429 rate limits, transaction acceleration when stuck — that any Arc builder using the Circle CLI will eventually need.

### What `@floatrouter/sdk` does *not* try to be

- Not a commerce layer (use `arc-commerce`).
- Not a P2P transfer layer (use `arc-p2p-payments`).
- Not a custodial wallet system (Circle Agent Wallets handle that).
- Not an oracle or pricing layer (USYC is a Circle product with its own pricing surface).

The goal is to be a tightly-scoped primitive: *idle USDC → yield → recall*, nothing more.

---

## Companion projects (built on this SDK)

This SDK is the primitive. Two end-user-facing products built on top of it live in separate repos:

- **[`float-yield-router`](https://github.com/ronkenx9/float-yield-router)** — the managed orchestrator with RLAIF Critic, Second Brain ledger compiler, and audit-watcher human-in-the-loop strategy adaptation. Demo dashboard, deployed contracts, and live Arc Testnet integration.
- **[`ping`](https://github.com/ronkenx9/ping)** — an iMessage conversational agent that exposes the SDK as user-friendly capabilities (`park`, `recall`, `balance`, `yield`). The "consumer front-door" to FLOAT — no terminal required.

Both are independently forkable. Both prove the primitive is real.
