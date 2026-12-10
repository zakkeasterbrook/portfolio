# AtomChain

**Status: Working prototype (local)** · Language: Python · Source not public · Evidence: self-reported milestone

## Objective
A custom blockchain prototype that processes signed transactions, maintains account balances, produces blocks and can support application-specific functionality.

## Implemented (per project records)
Python implementation with a command-line interface, Ed25519 wallet generation, transaction creation, signing and verification, account nonces, transaction submission, a mempool, block production with validator signatures, state and transaction roots, and block finalization.

## Designed, not claimed as implemented
Escrow, asset and marketplace instructions, FastAPI RPC layer, SQLite persistence, multi-validator networks, smart-contract execution, NFT functionality, a Next.js dashboard, WebAssembly contracts, Rust optimization.

## Architecture
```mermaid
flowchart LR
  W[Wallet: Ed25519 keypair] --> T[Signed transaction]
  T --> M[Mempool]
  M --> B[Block producer]
  B --> V[Validator signature]
  V --> F[Finalized block]
  F --> S[(State: balances, nonces)]
  F --> R[State root and transaction root]
```

## Verified milestone: 30 April 2026
A local run: generate Alice and Bob wallets, fund Alice, create and sign a transfer, submit it, produce and finalize block 1, then verify state.

| Check | Recorded result |
|:--|:--|
| Alice balance | 94,999 |
| Bob balance | 5,000 |
| Alice nonce | 1 |

Because the source is not published, this result is a self-reported milestone and cannot be re-run from this portfolio.
