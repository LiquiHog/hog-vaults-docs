# What is a vault?

A vault is a shared jar of tokens on Algorand. It holds two to eight different tokens, and you can use it in two ways:

- **Swap:** trade one of its tokens for another.
- **Deposit:** add tokens and own a share of everything in the jar. Every swap pays a small fee, and most of that fee goes to the people who deposited.

> **Token:** a digital asset on Algorand, such as ALGO or USDC.

## Each token has a set share

![A jar split into three layers by value: ALGO fills half, USDC 30 percent and BTC 20 percent. In a vault worth $100,000 that is $50,000 of ALGO, $30,000 of USDC and $20,000 of BTC.](assets/vault-jar.svg)

Every vault has a **weight** for each of its tokens. The weight says how much of the vault's value that token should make up.

In our [example vault](example-vault.md), ALGO is 50% of the value, USDC is 30% and BTC is 20%. If the vault is worth $100,000, it holds $50,000 of ALGO, $30,000 of USDC and $20,000 of BTC.

The weights are set when the vault is made, and they never change.

## Where the price comes from

A vault does not look up prices anywhere. It works them out from what it holds and from the weights.

**Example:** the vault holds 200,000 ALGO at a weight of 50%, and 30,000 USDC at 30%. Divide each amount by its weight and you get 4,000 ALGO against 1,000 USDC. So in this vault, 1 ALGO costs 0.25 USDC.

When someone swaps ALGO into the vault, the vault holds more ALGO, so ALGO becomes a little cheaper there.

## How prices follow the market

If a vault's price is different from other markets, traders can buy where it is cheap and sell where it is dear. They keep doing that until the gap is gone. This is called **arbitrage**.

Arbitrage keeps a vault's prices close to the rest of the market. It also keeps each token near its weight.

**Example:** ALGO rises 20% everywhere. ALGO in the vault is now cheap compared with outside, so traders buy it from the vault until the price matches. When they stop, the vault's value is split 50 / 30 / 20 again.

## Your receipt: the LP token

When you deposit, you get **LP tokens** in return. LP stands for "liquidity provider": someone who puts tokens in a vault so others can trade.

LP tokens are your receipt. If you own 10% of a vault's LP tokens, you own 10% of everything in it. You can keep them, send them to someone else, or hand them back to the vault for your share. [Depositing](04-depositing.md) explains how.

## Nobody can change the rules

A vault is a program on the Algorand blockchain. Once it is made, nobody can change its rules or its settings, not even LiquiHog.

The platform can do only two things with a vault: close it once it is empty, and turn ALGO staking on or off.

---

**Words on this page:** [token](12-glossary.md#token) · [weight](12-glossary.md#weight) · [arbitrage](12-glossary.md#arbitrage) · [LP token](12-glossary.md#lp-token)

[Contents](../README.md) · [Next: Swapping →](02-swapping.md)
