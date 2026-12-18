---
name: rubin-trade
description: >
  Trade perpetual futures on Rubin (rubin.trade), the perps DEX on Rubin Chain — market
  data, portfolio, orders with TP/SL brackets, funding, fees, leaderboard, referrals, testnet
  faucet — plus buying USDC/USDT for rubles (SBP QR code), KYC status and the Rubin Card
  (price, Apple Pay / Google Pay, balance). Connects the agent to the official Rubin MCP
  server instead of raw REST calls. Use when the user mentions Rubin, rubin.trade or Rubin
  Chain, wants an AI agent to trade or monitor perpetuals, check positions/PnL/balance, buy
  crypto for rubles, check verification, asks about the Rubin card, get testnet funds, or
  asks how to connect the Rubin MCP connector.
license: MIT
metadata:
  author: rubin-trade
  version: "1.5.0"
---

# Trading on Rubin (rubin.trade)

Rubin is a decentralized perpetual futures exchange on Rubin Chain, a sovereign
proof-of-stake chain with EVM support. Full documentation: **https://docs.rubin.trade**

## Rule 1 — use the MCP server, not raw REST

All trading and account work goes through the official MCP server. Do **not** hand-roll
requests to the Indexer REST API or the faucet when the MCP connection is available — the
MCP server signs transactions with a scoped on-chain key, verifies fills, and enforces
safety limits that raw REST cannot.

| Network | MCP endpoint (Streamable HTTP) | Web app |
|---|---|---|
| Testnet | `https://mcp.testnet.rubin.trade/mcp` | https://testnet.rubin.trade |
| Mainnet | `https://mcp.mainnet.rubin.trade/mcp` | https://rubin.trade |

If the MCP server is **not** connected yet, help the user connect it — see
[references/connect.md](references/connect.md). Quick versions:

- **claude.ai / Claude Desktop / ChatGPT**: add a custom connector with the MCP URL above;
  OAuth flow opens the Rubin web app, the user picks a wallet and approves a scoped
  trading key. No keys are ever typed into the chat.
- **Claude Code**: `claude mcp add --transport http rubin https://mcp.testnet.rubin.trade/mcp`
  (then authenticate via `/mcp`).
- **Headless / API**: pass `Authorization: Bearer <base64 credential>` obtained from the
  web app's Trading Keys dialog.

## First calls

1. `whoami` — always call first. Returns the bound account, mode (trade vs read-only),
   on-chain scope, operator limits, deposit URL, server version.
2. `list_markets` — discover tickers before quoting or trading anything.

The session is bound to **one** account, fixed at authorization time. It cannot create
wallets, import or reveal mnemonics/private keys, or switch accounts. To trade from
another wallet the user re-authorizes the connector from that wallet in the web app.
Never invent an address, mnemonic, or key.

## Addresses: always both forms, EVM included

Every Rubin Chain account has two representations of the **same 20 bytes**:

- EVM form: `0x…` (hex)
- Native form: `rit1…` (bech32)

When telling the user their address, **always give both forms** (both come from `whoami`).
Deposits from EVM wallets, block explorers, and EVM tooling use the `0x` form;
chain-native tooling uses `rit1`. The Indexer REST API and the testnet faucet accept
address parameters in **either** form — `0x` is re-encoded to `rit1` server-side, and on
the faucet both forms share one rate-limit counter. Converting yourself is a mechanical
bech32 re-encode of the same bytes: `toBech32('rit', fromHex(hex.slice(2)))`.

The chain accepts EVM (EIP-712) signatures: trading keys can be authorized from an EVM
wallet signature (`RubinTransaction:ApproveAgent`), and an EVM JSON-RPC endpoint is
available (`https://evm-rpc.rubin.trade`, testnet: `https://evm-rpc.testnet.rubin.trade`).

## Trading semantics (what trips agents up)

- **Prefer GTT limit orders.** Stateful order rate limit: **2 per block, 20 per 100
  blocks** — pace placements.
- A "market" order executes as an **IOC limit capped at oracle ± `slippageBps`**
  (default 500), bound mirrored by side. If the confirmation says `unfilled` or
  `partially_filled`, **retry with a larger `slippageBps`** — never conclude "can't close".
- Trust `confirmation.outcome` (`filled / partially_filled / resting / unfilled /
  pending`), not broadcast `code: 0`. `pending` = indexer lag; re-check shortly.
- A filled order leaves **no open order** — it becomes a position. To answer "what's
  open?", call `get_portfolio` (positions + orders + margin risk in one call).
- Liquidation prices from `get_position_risk` are estimates (cross-margin); the hard
  number is `maintenanceMarginBufferUsd`.
- Bulk irreversible actions (`close_all_positions`) — confirm with the user first.

## Funds: wallet vs subaccount

USDC lands in the **wallet** (bank balance); only **subaccount** collateral backs trading.
"I deposited but balance is 0" → `get_funding_status`, then `deposit_to_subaccount`.
Always leave **$0.95** in the wallet for gas (orders themselves are fee-free); if the
wallet drops to ≤ $0.55, `top_up_gas` restores the reserve. A low balance is **never**
an auth problem — do not suggest re-authorizing.

## Testnet funds (faucet)

Preferred: the user opens the deposit flow in the web app (`whoami.depositUrl`) — it
includes the testnet faucet for the connected account. For scripts/CI there is a public
REST faucet (testnet only, rate-limited ~1 request/hour per address per denom; the
address is accepted in either form — `rit1…` or `0x…`, both share one rate-limit
counter):

```
POST https://faucet.testnet.rubin.trade/faucet/tokens        {"address":"rit1… or 0x…"}   # test USDC
POST https://faucet.testnet.rubin.trade/faucet/native-token  {"address":"rit1… or 0x…"}   # gas token
```

## Buying USDC/USDT for rubles (onramp)

1. `get_onramp_status` — is the account verified with a provider (level ≥ 3), which
   provider, limits. Not verified → give the user `nextStep.url` (web app `/onramp`): phone, contacts
   and Gosuslugi/passport onboarding happen only in the web app, never in chat.
2. `get_onramp_rate` — current RUB price per coin; converts `amountRub` → coins or
   `amount` → rubles. Rates are indicative until the order is created (discounts apply then).
3. `buy_crypto_rub` — exactly one of `amount` (coins) or `amountRub`. **Confirm the sum with
   the user first.** Returns the order and an **SBP QR code image** plus the payment link —
   show both; the user scans the QR in their bank app. An unpaid order already open is
   returned instead of creating a second one.
4. `get_onramp_order` — status of the order (or the last ones); coins are credited to the
   wallet after payment.

## KYC (identity verification)

`get_kyc_status` reports `none / pending / approved / rejected` (+ reason). `start_kyc`
returns the link to the verification form in the web app (`/kyc`) and what to prepare.
**Never ask for passport data, document photos or selfies in the chat** — documents are
encrypted in the browser and uploaded only through the form.

## Rubin Card

`get_card_offers` — card tariffs: price in USDC, fees, which coins pay for it, whether it
works with **Apple Pay / Google Pay** and online payments, how to order (web app `/card`,
KYC required). `get_my_cards` — the user's cards, status and balances (no card number or
CVC — the session never sees them). Ordering, topping up and paying are done in the web app.

## Read-only REST fallback

Public market data only, when MCP is unavailable. Base URLs:
`https://indexer.testnet.rubin.trade/v4` / `https://indexer.mainnet.rubin.trade/v4`
(Swagger UI at `/docs`). Anything involving the user's account or orders still requires
the MCP connection. Full API reference: https://docs.rubin.trade

## Going deeper

- [references/tools.md](references/tools.md) — all MCP tools + guided prompts.
- [references/connect.md](references/connect.md) — connection matrix, credential format,
  OAuth flow, key scopes, EVM agent keys.
