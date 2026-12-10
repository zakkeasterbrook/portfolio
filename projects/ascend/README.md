# Ascend

**Status: Working prototype (Solana Devnet only)** · Source not public · Evidence: self-reported milestones, February 2026

## Objective
A token launch web application with a modern interface and automated token creation.

## Stack
Next.js (App Router), TypeScript, Tailwind CSS, Solana, Phantom wallet, SPL tokens, Supabase, Vercel.

## Working at the February 2026 milestone
Phantom wallet connection; real SPL token minting on Solana Devnet; a 0.1 SOL treasury fee; mint-authority revocation; a launch registry in Supabase; market and token analytics pages; deployment on Vercel.

## Not implemented at that milestone
Liquidity pools, live pricing, swaps, bonding-curve execution and token trading. Anchor programs, a token factory, liquidity graduation and holder tracking were architecture exploration only.

```mermaid
flowchart LR
  U[User + Phantom wallet] --> A[Next.js app]
  A --> M[Mint SPL token on Devnet]
  A --> Fee[0.1 SOL treasury fee]
  M --> Rev[Revoke mint authority]
  A --> DB[(Launch registry)]
  DB --> P[Market and analytics pages]
```

Devnet tokens have no monetary value. This is not a trading or investment product.
