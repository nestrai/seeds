# Social Signal Extraction

Crypto is the most narrative-driven liquid market in existence. Reddit, Twitter (X), Discord, Telegram, and Farcaster generate the social layer that drives short-horizon price formation in a way no other asset class experiences. Social signal can be edge. Social signal can also be the most reliable contrarian indicator available. Distinguishing the two is the work.

## The Mackay-Wu frame: attention is reflexive

Mackay's "Extraordinary Popular Delusions" and Wu's "Attention Factory" describe the same mechanic from different angles: at scale, attention is not a neutral observation of price -- it co-moves with it and amplifies it. Rising price draws attention, which draws capital, which raises price, which draws more attention. The dynamic is self-reinforcing on the way up and self-reinforcing on the way down.

The practical implication is that social signal is leading at the beginning of a trend and lagging at the end. Reading the same metric (mention volume, sentiment polarity) at different phases of a cycle produces opposite-direction trades.

Distinguishing phases requires structural context that the social data alone cannot provide:

- Price-vs-attention divergence (price rising faster than mention volume = early; mention volume rising faster than price = late).
- Sentiment dispersion (high agreement = late-cycle; high disagreement = early).
- New-account participation (retail accounts under 6 months old as a fraction of active commenters = late-cycle indicator).

A single sentiment reading without phase context is not actionable.

## Reddit as a lagging retail thermometer

Reddit posts on r/CryptoCurrency, r/Bitcoin, and asset-specific subreddits historically lag price by hours to days. The mechanic: retail participants read price moves, form an opinion, then post. The opinion is formed by the price.

This makes Reddit useful as a capitulation indicator and as a euphoria indicator, both with the same property: when Reddit consensus is strongly one-directional, the move that caused that consensus is already mature.

- **r/CryptoCurrency front-page panic during a drawdown.** Historically associated with local lows, not local highs. The move that scared retail has already happened. Selling into Reddit panic is the late move.
- **r/CryptoCurrency front-page euphoria during a rally.** Historically associated with intermediate tops. The move that excited retail has already happened. Buying into Reddit euphoria is the late move.

Both readings are statistical tendencies, not deterministic signals. They become actionable only when combined with regime context and a kill criterion ("if Reddit shifts again within 48h, the read was wrong and the thesis is on hold").

## Twitter/X: faster, noisier, more gameable

Twitter is faster than Reddit and more directly influential on intraday price formation. It is also extensively gamed: paid promoters, coordinated narratives, bot amplification, and inner-circle pump rotations are all measurable on the platform.

The discipline:

- **Follower count is not credibility.** Look at the engagement pattern: organic accounts have variable engagement; bought/bot networks show suspiciously consistent reply velocity.
- **"KOL" (key opinion leader) sentiment is contrarian-at-extremes.** When the same five accounts agree on a directional call, the trade has often already played out by the time the consensus is visible.
- **Topic spikes precede price spikes by minutes to hours during fast moves, by days to weeks during slow ones.** This is regime-dependent.

Sentiment scrapers for crypto Twitter exist (LunarCrush, Santiment social metrics) and produce structured volume and sentiment time series. Treat the aggregate metric as the signal -- individual tweets are noise.

## The "this time is different" filter

Shiller's bubble framework identifies a recurring social pattern at speculative tops: the narrative shifts from "this asset has X cash flow" or "this asset has Y network effect" to "this asset is fundamentally different from prior cycles." When social discourse on a crypto asset moves toward exceptionalism ("this halving cycle is different," "this is the institutional adoption cycle," "the macro setup is unique"), the late-cycle signal is firing.

This does not mean the call is wrong. It means the case has become consensus. Consensus is what you trade against, not with.

The dual filter at the bottom: when social discourse converges on "crypto is dead," "it was always a Ponzi," "the cycle is broken this time" -- the same exceptionalism pattern is firing in reverse. Capitulation narratives historically mark cycle lows because the conviction sellers have already sold.

## Extracting an actionable signal

The way to use social data:

1. **Track aggregates, not individual posts.** Mention volume, sentiment polarity, and dispersion over a defined window from a defined source set.
2. **Combine with price.** Sentiment-price divergence (price rising, sentiment flat or falling) is more informative than either in isolation.
3. **Phase-classify.** Where in the cycle does the social pattern locate the asset (early adoption, mid-cycle consolidation, euphoria, capitulation)?
4. **Use as a sizing modifier, not an entry trigger.** Late-cycle euphoria reduces position size on long ideas. Late-cycle capitulation supports larger position size on contrarian long ideas with structural backing.

A recommendation that uses "Reddit is bullish" or "Twitter is bearish" as the load-bearing reasoning is rejected. The reasoning has to be conditional and phase-aware.

## What this rule rejects

- Recommendations citing a single tweet, a single Reddit thread, or a single Telegram post as evidence.
- Recommendations that interpret social sentiment as the lead indicator without addressing the phase question.
- Recommendations that cite "the community thinks" or "everyone is saying" without naming the source set and the metric.
- Recommendations that take a directional call in the direction of consensus euphoria or consensus capitulation without addressing why the consensus is correct here -- the consensus position is statistically the wrong one at extremes.
