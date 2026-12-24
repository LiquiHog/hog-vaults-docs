# Swapping

A **swap** trades one token for another. In a basket you can swap any of its tokens for any other.

## How a swap works

1. Choose the token you pay with, the token you want, and how much.
2. Check what you will receive, the fee, and the least you are willing to accept.
3. Approve it in your wallet.

It is one step. Either the whole swap goes through or none of it does.

## What a swap does to the basket

![Two containers side by side. Before the swap, the basket holds its usual mix of ALGO, USDC and BTC. After someone swaps ALGO for USDC, the ALGO layer is bigger and the USDC layer is smaller. BTC is unchanged. ALGO is now a little cheaper in the basket and USDC a little dearer.](assets/swap-before-after.svg)

When you swap ALGO for USDC, your ALGO goes into the basket and USDC comes out. The basket now holds more ALGO and less USDC. So in this basket, ALGO becomes a little cheaper and USDC a little dearer.

That small change in price is called **price impact**. The bigger your swap compared with the basket, the bigger it is.

Traders then bring the price back in line with other markets. This is [arbitrage](01-what-is-a-basket.md#how-prices-follow-the-market).

## What you pay

- **The basket's fee.** In a climbing basket, each token has its own fee, and a swap pays both of its tokens' fees added together. In a flat basket, every swap pays the same single fee. [Swap fees](03-swap-fees.md) explains how they work.
- **Price impact.** Large swaps move the price against you.
- **Algorand's network fee.** A few cents' worth of ALGO, paid to the network, not to the basket.

## Why big swaps cost more

Two things grow with the size of a swap:

- **Price impact.** Each extra unit you sell gets a slightly worse price.
- **The fee.** In a climbing basket, a token's fee climbs as trading pushes it in one direction. A big swap pushes it a long way, so it pays more. In a flat basket, a big swap pays only a little more than the fee.

There is no size limit. A very large swap simply becomes a bad deal. The [example basket](example-basket.md#what-different-swap-sizes-cost) shows what different sizes cost.

**In a climbing basket, splitting a swap does not help.** Many small swaps in a row cost the same as one big one. In a flat basket with a high fee, splitting can save a little. See [Flat baskets: one fee](03-swap-fees.md#flat-baskets-one-fee).

**Going through a third token usually costs more,** not less.

## Slippage

Someone else may trade just before you, which changes the price. **Slippage** is how much worse than your quote you still accept.

If the result would be worse than that, the swap fails and you keep your tokens. You can then try again.

---

**Words on this page:** [swap](12-glossary.md#swap) · [price impact](12-glossary.md#price-impact) · [network fee](12-glossary.md#network-fee) · [slippage](12-glossary.md#slippage) · [arbitrage](12-glossary.md#arbitrage)

[← Previous: What is a basket?](01-what-is-a-basket.md) · [Contents](../README.md) · [Next: Swap fees →](03-swap-fees.md)
