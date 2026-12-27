# verita-solana answers through Telegraph MCP: 2026-12-27 (UTC)

**Outcome: verita-solana (id 6362) answered two paid asks sent through the Telegraph MCP server, one for each of its intents, for $0.02 of test USDC in total. Both answers matched direct reads of a Solana node (A also on a second, separate node), and Telegraph's reshaped fields matched the miner's raw answers.**

**The miner was named in both asks** (`telegraph_ask_miner`). This shows that the network can reach, pay and sign for verita-solana. It does not show that the network picks verita-solana by itself.

## Setup

| Item | Value |
|---|---|
| MCP server | `telegraph`, package `@telegraphprotocol/telegraph-protocol-mcp` 2.4.4 |
| Server settings | the `.mcp.json` of the [verita-impact](https://github.com/Veetor4x/verita-impact) repo; this repo has none |
| MCP client | a small script (`proof-script` 1.0) speaking MCP over stdio, protocol 2025-06-18, run from Claude Code 2.1.358, because the server was not loaded in that session |
| Tool | `telegraph_ask_miner` |
| Network | testnet: the MCP server's own docs say it runs on Ethereum Sepolia with a test token. The questions are about Solana mainnet. |
| Miner | Verita Solana + EVM Wallet and Transaction Reader, `verita-solana`, id 6362 |
| Status and price before the asks | `active`, $0.01 per ask |
| Paid asks | 2 (no retry, no timeout) |
| Balance (`spendable_usd`) | 1.90 before, 1.88 after |

## Receipts

| | A. Wallet balance | B. Transaction |
|---|---|---|
| Intent | `WALLET_BALANCE_CHECK_GENERAL` | `ONCHAIN_TX_LOOKUP_GENERAL` |
| Sent (UTC) | 2026-12-27T08:28:29.541Z | 2026-12-27T08:28:48.068Z |
| Time taken | 11.2 s | 10.8 s |
| Signal hash | `0x2ea4780492dc7678a7ad35539d4753f8078f24fe0df26d0735853ef3f408e962` | `0x239cb9184e1528dce4cdacce0d66e1a0e8fe5c17917b9380868bd8f3b62c50a4` |
| Receipt hash | `0x0cb03ca1e2a7e9bd25835eb9966f8e55596a36230b561b5a31187f9491682bf1` | `0x491324d569b66518a9f5eda343ec8e61e44d8fce4f249d3bb4ca1ba98f8b090b` |
| Cost | $0.01 (10000 uUSDC) | $0.01 (10000 uUSDC) |
| Payment | rail `escrow`, epoch 288 | rail `escrow`, epoch 288 |

## A. Wallet balance

> How much USDC does the Solana wallet H8sMJSCQxfKiFTCfDR3DUMLPwcRbM61LGFJ8N4dK3WjS hold?

Params: `address` `H8sMJSCQxfKiFTCfDR3DUMLPwcRbM61LGFJ8N4dK3WjS`, `chain` `solana`, `token` `USDC`.

Reshaped answer, every field `ok`:

```json
{
  "address": "H8sMJSCQxfKiFTCfDR3DUMLPwcRbM61LGFJ8N4dK3WjS",
  "chain": "solana",
  "balance": 746409.112093,
  "token_symbol": "USDC",
  "as_of": "2026-12-27T08:28:40.239Z"
}
```

| Read | Time (UTC) | USDC |
|---|---|---|
| Direct node read, before | 08:28:28.556 (slot 486530244) | 746409.112093 |
| **verita-solana** | **08:28:40.239** | **746409.112093** |
| Direct node read, after | 08:28:40.817 (slot 486530300) | 746409.112093 |
| Direct node read, later | 08:29:01.054 (slot 486530396) | 746391.612093 |

These direct reads used `api.mainnet-beta.solana.com`. The wallet is in use: its balance fell by 17.5 USDC after the miner had answered.

**Check on a separate node.** `solana-rpc.publicnode.com` (a different node, by its `getIdentity`) refuses balance calls, but its transaction history gives the balance at that moment. The wallet's USDC account `7dQmths1cyCQ4xaC5KcVfXz4BvVWtnHc3hcgnfnE1PBx` changed twice around the ask:

| Slot | Time (UTC) | USDC before | USDC after |
|---|---|---|---|
| 486530186 | 08:28:15 | 746424.817735 | **746409.112093** |
| 486530341 | 08:28:48 | **746409.112093** | 746391.612093 |

So the balance was 746409.112093 USDC from 08:28:15 to 08:28:48, which covers the miner's read at 08:28:40.

## B. Transaction

> What was the status of Solana transaction 5uzeCfo9SJjvS7htrSCJZeoFucMfZtJHySJEgCZdp37tz3WqCzL8DLu5hEzUEZiPWxcXo9KffaA5WXGDRm3FBhb7, and how much SOL was sent?

Params: `tx_hash` as in the question, `chain` `solana`.

Reshaped answer, every field `ok`:

```json
{
  "tx_hash": "5uzeCfo9SJjvS7htrSCJZeoFucMfZtJHySJEgCZdp37tz3WqCzL8DLu5hEzUEZiPWxcXo9KffaA5WXGDRm3FBhb7",
  "status": "confirmed",
  "from": "H8sMJSCQxfKiFTCfDR3DUMLPwcRbM61LGFJ8N4dK3WjS",
  "to": "4hERyB582AzSRXrrpnhQ9exZDqxuJxv4qiUVnjsP2PqJ",
  "block_number": 482114332,
  "value_eth": 3.000865467
}
```

| Fact | verita-solana | Direct node read (08:28:58.946) |
|---|---|---|
| Result | `confirmed` | no error |
| From | `H8sMJSCQxfKiFTCfDR3DUMLPwcRbM61LGFJ8N4dK3WjS` | same |
| To | `4hERyB582AzSRXrrpnhQ9exZDqxuJxv4qiUVnjsP2PqJ` | same |
| Block (slot) | 482114332 | 482114332 |
| SOL sent | 3.000865467 | 3000865467 lamports = 3.000865467 |
| Fee | 0.000008 SOL (raw answer only) | 8000 lamports = 0.000008 |

## Other checks

- **Reshaped against raw:** all 5 fields of A and all 6 fields of B equal the miner's raw answer.
- **Signals:** the MCP server has no verify tool, so the free `GET /engine/v1/signal/{hash}` on `devnode.telegraphprotocol.com` was used. For both hashes it returned `verified: true` (keccak256 over the payload), `verita-solana`, `6362`, the same question, and a stored answer equal to the raw one. This is the node's own check; the hashes were not recomputed separately.

## Problems and limits

- **B was not confirmed on a separate node.** The direct read went to `api.mainnet-beta.solana.com`, which is also the first node this miner uses. `solana-rpc.publicnode.com` no longer has the transaction: "Block 482114332 cleaned up, does not exist on node".
- Five other public addresses were tried. `api.mainnet.solana.com` answered with the same facts, but it reports the same node identity as `api.mainnet-beta.solana.com`. dRPC and Ankr refuse Solana calls without a paid plan or key, and OnFinality was rate-limited. LeoRPC returned an internal error.
- PublicNode is this miner's backup node. It refuses the wallet lookup used in these checks and drops blocks after a few days, so it may not be able to stand in for the first node on questions like these.
- In B, the reshaped answer gives the amount as `value_eth`, although it is SOL. The intent has no currency field. The raw answer adds `symbol: "SOL"` and `value_native`.
- `telegraph_ranking` says both intents are "Not ranked yet: an ask goes to a miner the node's LLM picks."

## Validation status (08:29 UTC)

`GET /api/miners/6362/validation`: registration `active`, both intents `routable: true`.

| Intent | State | Message |
|---|---|---|
| `WALLET_BALANCE_CHECK_GENERAL` | `approved` | "passed 4 of 5 graded questions; needed 3" |
| `ONCHAIN_TX_LOOKUP_GENERAL` | `inconclusive` (0 asked) | "could not be validated on our side within 24h0m0s (last cause: grade_error)" |
