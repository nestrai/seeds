---
title: "Transaction Mechanics, Fees, and Settlement Finality"
chapter: 7
topic: "Crypto Trading"
date: 2026-05-29
tags:
  - crash-course
  - crypto-trading
chunk_id: 07-transaction-mechanics-and-settlement
generator: ai-topic-digest
post_processed: codex-style-review
source_manifest: ../manifest.yaml
---

# Transaction Mechanics, Fees, and Settlement Finality
## How Bitcoin Transactions Actually Work

When you send bitcoin, no coin physically moves. What happens is a state transition in a global database.

Bitcoin tracks ownership through the **UTXO** (Unspent Transaction Output) model. Every transaction consumes one or more UTXOs and produces new ones. A UTXO is indivisible; you cannot spend half of one. If you hold a single UTXO worth 0.5 BTC and want to pay 0.1 BTC, your transaction must consume the entire 0.5 BTC UTXO and produce two outputs: 0.1 BTC to the recipient and roughly 0.4 BTC back to yourself as change, minus fees. Wallet balances are computed client-side by summing UTXOs the wallet controls.

A transaction contains a list of **inputs** (each referencing a prior UTXO by transaction ID and output index, plus a cryptographic witness proving you can spend it) and a list of **outputs** (each specifying an amount in satoshis and a locking script defining conditions for the next spender). The fee is implicit: the difference between total input value and total output value. You do not declare a fee; you leave satoshis unallocated and the miner who includes the transaction claims them.

UTXO selection matters for traders. A wallet holding many small UTXOs produces larger transactions than one holding a few large ones, meaning higher absolute fees for the same economic value transferred. Exchanges and high-volume traders consolidate UTXOs during low-fee periods for this reason.

## The Fee Market: Auctions, Not Fixed Costs

Bitcoin block space is finite: roughly 1.5–4 MB per block (depending on transaction types and SegWit weight), produced approximately every ten minutes. Miners order their mempool by fee density, satoshis per virtual byte (sat/vB), and fill blocks greedily. The result is a dynamic fee auction.

When demand spikes during market panic, a popular mint, or a halving event, the mempool backlog can swell to tens of thousands of transactions and fees can jump two orders of magnitude in minutes. A transaction broadcast at 5 sat/vB during a quiet period might sit unconfirmed for days if congestion hits before it is mined.

Fee strategy depends on urgency:

- **High-urgency** (closing a position, responding to liquidation risk): target the next one to two blocks using a fee estimator (`estimatesmartfee` parameterized by target block count). Overpaying modestly is rational; the cost of a missed trade almost always exceeds the fee overage.
- **Low-urgency** (UTXO consolidation, moving to cold storage): target a 6–24 block window. Fees are typically 50–80% lower than top-of-mempool rates.
- **Replace-by-Fee (RBF)**: mark transactions as RBF-signaling on broadcast so you can bump the fee later if the original is too low. Not all wallets and services honor RBF, but for self-custody it is the standard escape hatch for stuck transactions.

Ethereum's fee market differs. Post-EIP-1559, each block has a **base fee** algorithmically adjusted to target 50% block utilization; it is burned, not paid to validators. Users add an optional **priority fee** (tip) to incentivize faster inclusion. The base fee cannot more than double in a single block, making short-term estimation somewhat easier than Bitcoin's pure auction. Under heavy load, however, base fees compound across consecutive blocks and the competitive tip rises independently.

Gas estimation compounds with gas price. A complex DeFi operation consuming 300,000 gas at 50 gwei base fee plus 2 gwei tip costs 0.0156 ETH in fees. Arbitrage only works when the spread exceeds the all-in transaction cost.

## Finality: Probabilistic, Not Instant

Once a transaction is included in a block, a single confirmation exists. Forks are possible: two miners can simultaneously produce valid blocks, and the probability of a confirmed transaction being reversed falls exponentially with each subsequent block. For Bitcoin this probability becomes negligible (well under one in a million) after six confirmations, roughly an hour. For Ethereum, three confirmations are generally considered safe for moderate values given its faster block times and different fork-choice rule.

Finality is therefore a policy decision. Exchanges choose their own confirmation thresholds based on risk tolerance and deposit size: lower thresholds for small amounts, higher for large sums. There is no instant finality at the base layer, only deepening improbability of reversal.

Once sufficiently confirmed, a transaction is **irreversible**. There is no chargeback, no dispute resolution, no clearing house. A transaction sent to a wrong address or with incorrectly constructed outputs cannot be recalled.

## Layer 2: Speed at Different Trust Assumptions

A **Lightning Network** channel is opened with an on-chain transaction locking funds into a 2-of-2 multisig output. Once open, both parties exchange signed balance updates, cryptographic IOUs, at network speed without broadcasting to the base chain. The safety mechanism is the **revocation key**: each update invalidates the previous state, and if a counterparty broadcasts an old favorable balance, the other party can claim all channel funds via a penalty transaction. Enforcement is on-chain; the response window is defined by the channel's timelock parameter.

Routing across Lightning uses multi-hop paths with small forwarding fees, enforced atomically by hash time-locked contracts (HTLCs): payment succeeds or fails cleanly, with no partial settlement.

Tradeoffs relevant to trading:

- **Liquidity is directional.** Outbound capacity is what you can send; inbound is what you can receive. High-volume traders must manage channel balances actively or pay routing nodes to rebalance.
- **Counterparty liveness is required.** Both parties must be online. This is manageable for automated systems; it is a burden for infrequent flows.
- **Custodial vs. non-custodial Lightning**: custodial Lightning (used by many consumer wallets and exchanges) re-introduces counterparty risk. For trading infrastructure, non-custodial or verifiable-state hosted nodes are appropriate.
- **Settlement finality**: a Lightning payment is only finally settled when the channel closes on-chain, subject to the same base-layer confirmation requirements. Intermediate updates are final between the two parties, but the capital is only fully liquid after on-chain settlement.

## Choosing the Right Settlement Layer

For most active trading, including exchange order books, margin positions, and DeFi protocols, on-chain base-layer transactions are the settlement mechanism. The decision is when to settle and at what fee rate. Batching multiple withdrawals into single transactions (one input, many outputs) reduces per-transfer cost substantially and is standard exchange practice.

Lightning is appropriate for high-frequency, low-value bilateral flows: streaming payments, remittances, micropayments. It is not appropriate for large transfers where on-chain security justifies the wait and fee, for infrequent transactions where channel management overhead exceeds base-layer fees, or where counterparty liveness cannot be guaranteed.

Ethereum rollups (Arbitrum, Optimism, Base) offer a further tradeoff: batch settlement on L1 with faster and cheaper individual transactions, plus either optimistic finality (a challenge window of days before an L1 withdrawal is final) or ZK finality (mathematically proven, finalized quickly). For DeFi trading, knowing whether a rollup is optimistic or ZK-based, and what the withdrawal delay means for capital efficiency, is a first-order operational consideration.

On-chain transactions are irreversible once sufficiently deep, fees respond to mempool demand in real time, and Layer 2 systems trade base-layer security for throughput and cost. The underlying capital always settles through the base chain eventually.
