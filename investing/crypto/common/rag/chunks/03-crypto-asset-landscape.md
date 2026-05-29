---
title: "The Crypto Asset Landscape: Bitcoin, Alts, and Stablecoins"
chapter: 3
topic: "Crypto Trading"
date: 2026-05-29
tags:
  - crash-course
  - crypto-trading
chunk_id: 03-crypto-asset-landscape
generator: ai-topic-digest
post_processed: codex-style-review
source_manifest: ../manifest.yaml
---

# The Crypto Asset Landscape: Bitcoin, Alts, and Stablecoins

Treating the crypto market as a single thing is the most common mistake new traders make. Bitcoin, an Ethereum DeFi token, and a fiat-backed stablecoin are not the same exposure. Each carries distinct technical architecture, different trust assumptions, and different failure modes.

## The Blockchain Trade-Off Space

A blockchain is a deliberately inefficient database: efficiency was sacrificed so that no single party controls the ledger. Every node independently validates every transaction and stores full state. More nodes means more censorship resistance, but also higher costs to participate. Every design decision that improves one dimension tends to degrade another.

**Throughput vs. decentralization.** Higher TPS requires either larger blocks or more frequent blocks. Both raise the cost of running a node. If only large operators can afford to run nodes, you get an oligopolistic validator set, a blockchain in name only. Many "high-performance" Layer 1 chains achieved their throughput numbers by accepting more centralization.

**Code expressivity vs. attack surface.** Smart contract platforms allow arbitrary on-chain computation, which expands the attack surface. Complex execution creates opportunities for validators to reorder transactions for profit, known as maximal extractable value (MEV). MEV pushes block construction toward specialization and centralization.

**Privacy vs. auditability.** Bitcoin's ledger is fully public: anyone can verify the exact supply and trace every transaction to genesis. A fully auditable chain makes undetected inflation bugs impossible. Privacy-focused chains sacrifice this guarantee.

When a project claims to improve on Bitcoin's base layer without trade-offs, treat that as a red flag.

## Proof-of-Work vs. Proof-of-Stake

The consensus mechanism, how the network agrees on transaction ordering, is the most consequential design decision a blockchain makes.

**Proof-of-work** requires miners to expend real-world energy to produce a valid block by solving a brute-force cryptographic puzzle. Difficulty adjusts automatically to keep block intervals predictable. The security property this buys is *unforgeable history*: rewriting a past transaction requires redoing all the computational work accumulated on top of it, an exponentially growing cost the deeper the transaction is buried. History is secured by cumulative energy expenditure, a physical, external fact that governance decisions cannot override.

**Proof-of-stake** replaces energy with collateral. Validators are chosen to produce blocks in proportion to locked-up coins. There is no external physical input; the system is self-referential. The existing coin holders determine ledger state, and ledger state determines the coin holders.

The specific failure mode: if a proof-of-stake network forks, there is no physics-based way to determine which chain is real. Resolution requires governance: trusted parties, social consensus, or centralized checkpoints. That is a meaningful reduction in trustlessness. Proof-of-stake also has a lower barrier to 51% attacks in practice, since acquiring stake is a financial transaction rather than a capital investment in physical infrastructure.

Bitcoin's security model is battle-tested at scale with a diversified global mining base. Smaller proof-of-work chains inherit the design but not the hash rate; several have suffered 51% attacks as a result. Proof-of-stake chains trade some security guarantees for lower energy costs and faster finality; that trade-off exists whether or not their marketing acknowledges it.

## Stablecoins: What You're Actually Holding

A stablecoin is a representation of fiat currency, almost always USD, running on a blockchain rail, not a crypto asset in the same sense as Bitcoin or Ether.

The standard fiat-collateralized model: you wire dollars to the issuer, the issuer mints equivalent tokens. To exit, you send tokens back, the issuer burns them and wires dollars. The issuer earns yield on reserves while the tokens pay zero, using the same margin model as a money market fund.

Genuine use cases: dollar accounts accessible without local banking infrastructure, unit of account and settlement layer for crypto trading and DeFi, and 24/7 settlement the traditional banking system cannot offer.

The risk structure differs from what casual holders assume. Every fiat-collateralized stablecoin has a centralized issuer that can freeze specific addresses and has done so under law enforcement requests. If reserves are not fully backed or the issuer is sanctioned, the peg collapses and redemption becomes impossible. Algorithmic stablecoins, backed by on-chain collateral or nothing at all rather than held dollars, are a categorically higher-risk product; Terra's UST collapse in 2022 is the reference case. The US government can shut down any dollar stablecoin by sanctioning the issuer or the bank holding reserves, since essentially all major stablecoins run on US banking infrastructure.

Stablecoins are useful tools, but they carry centralized counterparty risk on top of the chain they run on.

## Evaluating Altcoins by Incentive Structure

Most altcoins will eventually approach zero. The useful question is not "which alt will pump?" but "whose interests does this token serve, and how?"

**Founding structure.** Many projects pre-mine 20–40% of supply for founders and early investors before public participation. A large founder allocation means the people with the deepest knowledge of real prospects are holding coins they can sell into public demand. Ask: what does the vesting schedule look like, and what happens to price when lock-ups expire?

**What the token actually does.** Some tokens are required to pay transaction fees, creating genuine demand tied to network usage. Others are governance tokens that entitle holders to vote but generate no cash flows. Others are purely speculative. These are different bets with different expected values and failure modes.

**The validator set.** A chain with twelve known validators is an oligopoly. A chain where a foundation controls the software upgrade path has a governance chokehold regardless of how decentralized the validator set appears on paper. Technical decentralization and operational decentralization are not the same thing.

## A Practical Categorization

**Monetary assets** (Bitcoin, and to a lesser extent some proof-of-work chains): The thesis is scarcity and censorship resistance. Evaluate by hash rate, node decentralization, and protocol ossification, meaning the degree to which rules are locked in and unlikely to change.

**Platform/utility tokens** (Ethereum and other smart contract chains): The thesis is that network usage drives token demand. Evaluate by developer activity, total value locked in applications, MEV concentration, and whether the validator set is genuinely distributed.

**Stablecoins and yield instruments**: Not appreciation bets. Evaluate by issuer solvency, reserve audit quality, centralization risk, and regulatory exposure. Treat them as money market instruments.

Assets marketed as combining the best properties of all three deserve heightened scrutiny. The blockchain design space does not permit free lunches.
