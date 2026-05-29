---
title: "What You're Actually Trading: Bitcoin's Technical Foundation"
chapter: 2
topic: "Crypto Trading"
date: 2026-05-29
tags:
  - crash-course
  - crypto-trading
chunk_id: 02-bitcoin-mechanics
generator: ai-topic-digest
post_processed: codex-style-review
source_manifest: ../manifest.yaml
---

# What You're Actually Trading: Bitcoin's Technical Foundation
## The Transaction: What Actually Moves

Bitcoin has no accounts. There is no ledger entry saying "Alice owns 1.5 BTC." Instead, the system tracks *unspent transaction outputs* (UTXOs). When Alice receives bitcoin, a transaction output gets locked to her public key. When she spends it, she constructs a new transaction that references that previous output as an input, proves she controls it by attaching a cryptographic signature, and creates new outputs locked to the recipient's address. The difference between input value and output value is implicitly the miner fee; there is no fee field, just the surplus.

Every payment is traceable back through a chain of prior transactions to the coinbase transaction where those coins were first mined. On-chain analytics firms exploit this property. "Tainted" coins, those that have passed through mixers, hacks, or sanctioned addresses, carry their history with them. Exchanges that run blockchain analytics will flag or freeze deposits based on this ancestry, which matters when moving large amounts from cold storage.

## How a Transaction Reaches the Network

Bitcoin runs a peer-to-peer gossip network: when your wallet broadcasts a transaction, it sends it to a handful of connected nodes. Each node independently validates the transaction, checking that the referenced inputs exist and are unspent, that the signature is valid, and that the fee meets the node's local minimum. If it passes, the node relays it to its own peers. Within a few seconds, a well-formed transaction with a reasonable fee has reached most of the network.

The mempool is where valid but unconfirmed transactions wait. Each node maintains its own mempool. During periods of high demand the mempool fills and fee rates spike as senders compete to get into the next block. The fee is denominated in satoshis per virtual byte (sat/vB) of transaction size, and the market for block space is a real-time auction. A transaction with too low a fee can sit in the mempool for hours or get dropped entirely if mempools overflow. If you're moving funds on-chain and need confirmation within a specific window, such as to meet a withdrawal deadline, you must monitor fee conditions and set the fee accordingly.

## Mining: Probabilistic Commitment

Every ten minutes on average, one participant in a global competition wins the right to append the next block to the blockchain. The competition is Proof-of-Work: miners take the candidate block header, which includes the hash of the previous block, a Merkle root of all included transactions, a timestamp, a difficulty target, and a nonce, and hash it with SHA-256. The goal is to find a nonce such that the resulting hash is numerically smaller than the current difficulty target.

There's no shortcut. The network adjusts difficulty every 2,016 blocks (approximately two weeks) so that regardless of total hash power, a valid block appears roughly every ten minutes. Verification is cheap; finding the solution is expensive. When a miner finds a valid nonce, other nodes verify it independently and, if valid, add it to their chain and start building on top of it.

## The Blockchain's Security Model

Each block header contains the hash of the previous block. To alter a historical transaction, you'd have to recompute that block's hash, then every subsequent block, while outpacing the rest of the network extending the honest chain. A 51% attack, controlling more than half the network's hash rate, makes this feasible for recent blocks. The probability of a successful rewrite decreases exponentially with each confirmation. The conventional six-confirmation rule for large transactions reflects this: after six blocks (roughly an hour), the computational cost of rewriting that history is prohibitive against Bitcoin mainnet. Smaller proof-of-work altcoins have been 51%-attacked successfully because their hash rate is orders of magnitude lower.

Finality is probabilistic, not instant. After one confirmation you have reasonable assurance; after six, strong assurance. Exchanges typically require one to three confirmations before crediting a deposit; large OTC desks sometimes wait for more. The ten-minute block time is a deliberate security margin that gives the network time to reach consensus before the next block is found.

## Forks and What They Mean for Price

When two miners find a valid block at roughly the same height simultaneously, the chain branches. The resolution rule is simple: nodes always extend the chain with the most accumulated proof-of-work. When the next block is found on one branch, nodes on the other reorganize, switching to the longer chain, with orphaned transactions returning to the mempool.

Hard forks, where consensus rules themselves change, split the network into two incompatible chains. Anyone holding Bitcoin at the fork height automatically holds coins on both chains. Upcoming hard forks create predictable volatility patterns: accumulation before the snapshot, distribution after airdrop claims.

## Limitations That Create Trading Opportunities

Bitcoin's base-layer throughput is constrained by block size and the ten-minute interval, yielding roughly three to seven transactions per second. The base layer deliberately keeps throughput scarce because storing the entire UTXO set is what enables trustless node operation. When demand spikes, fees spike. Scaling is pushed to upper layers (Lightning Network) and to other chains.

Rising mempool depth and fee rates indicate on-chain congestion and usually correlate with elevated demand. A sudden clearance of the mempool can signal that a demand shock has passed or that a large miner is prioritizing low-fee transactions. On-chain data, UTXO age, exchange inflows and outflows, mempool depth, and miner fee revenue as a fraction of block reward, form a layer of market intelligence invisible to traders who treat Bitcoin as just another ticker.

The block subsidy halves every 210,000 blocks, cutting daily new-coin issuance in half and removing a persistent sell-side supply source (miners must sell a portion of rewards to cover electricity costs). Prior halving cycles have preceded significant price appreciation, though lag and magnitude have varied and causation is debated. The supply mechanics are mathematically certain; unlike almost every other asset, you can compute Bitcoin's future issuance schedule to the satoshi.
