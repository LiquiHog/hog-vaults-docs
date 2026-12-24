# What is a basket?

A basket is a shared collection of tokens on Algorand. It holds two to eight different tokens, and you can use it in two ways:

- **Swap:** trade one of its tokens for another.
- **Deposit:** add tokens and own a share of everything in it. Every swap pays a small fee, and most of that fee goes to the people who deposited.

> **Token:** a digital asset on Algorand, such as ALGO or USDC.

## Each token has a set share

![A container split into three layers by value: ALGO fills half, USDC 30 percent and BTC 20 percent. In a basket worth $100,000 that is $50,000 of ALGO, $30,000 of USDC and $20,000 of BTC.](assets/basket-jar.svg)

Every basket has a **weight** for each of its tokens. The weight says how much of the basket's value that token should make up.

In our [example basket](example-basket.md), ALGO is 50% of the value, USDC is 30% and BTC is 20%. If the basket is worth $100,000, it holds $50,000 of ALGO, $30,000 of USDC and $20,000 of BTC.

The weights are set when the basket is made, and they never change.

## Where the price comes from

A basket does not look up prices anywhere. It works them out from what it holds and from the weights.

**Example:** the basket holds 200,000 ALGO at a weight of 50%, and 30,000 USDC at 30%. Divide each amount by its weight and you get 4,000 ALGO against 1,000 USDC. So in this basket, 1 ALGO costs 0.25 USDC.

When someone swaps ALGO into the basket, the basket holds more ALGO, so ALGO becomes a little cheaper there.

## How prices follow the market

If a basket's price is different from other markets, traders can buy where it is cheap and sell where it is dear. They keep doing that until the gap is gone. This is called **arbitrage**.

Arbitrage keeps a basket's prices close to the rest of the market. It also keeps each token near its weight.

**Example:** ALGO rises 20% everywhere. ALGO in the basket is now cheap compared with outside, so traders buy it from the basket until the price matches. When they stop, the basket's value is split 50 / 30 / 20 again.

## Two kinds of basket

- **Climbing baskets.** Each token has its own fee, and that fee climbs when trading keeps pushing the token one way. This protects depositors if a token suddenly loses its value.
- **Flat baskets.** One fee for every swap, which never changes. They work like a regular pool, with no such protection.

Swapping, depositing and withdrawing work the same way in both. Flat baskets have their own list, separate from climbing baskets, so the two are never mixed up. [Swap fees](03-swap-fees.md) explains both kinds of fee.

## Your receipt: the LP token

When you deposit, you get **LP tokens** in return. LP stands for "liquidity provider": someone who puts tokens in a basket so others can trade.

LP tokens are your receipt. If you own 10% of a basket's LP tokens, you own 10% of everything in it. You can keep them, send them to someone else, or hand them back to the basket for your share. [Depositing](04-depositing.md) explains how.

## Nobody can change the rules

A basket is a program on the Algorand blockchain. Once it is made, nobody can change its rules or its settings, not even LiquiHog.

The platform can do only three things with a basket: remove it from LiquiHog's list, close it once it is empty, and turn ALGO staking on or off. A basket removed from the list keeps working, and its depositors can still withdraw.

---

**Words on this page:** [token](12-glossary.md#token) · [weight](12-glossary.md#weight) · [arbitrage](12-glossary.md#arbitrage) · [LP token](12-glossary.md#lp-token)

[Contents](../README.md) · [Next: Swapping →](02-swapping.md)
