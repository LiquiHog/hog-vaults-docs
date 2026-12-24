# Depositing

When you **deposit**, you add tokens to a basket and get [LP tokens](06-lp-tokens.md) back. They show what share of the basket you own. The tokens you add become **liquidity**: tokens that are there for others to trade.

There are two ways to deposit. Which one you choose decides whether you pay a fee.

![Two deposits side by side. On the left, an even deposit of ALGO, USDC and BTC in the basket's own proportions goes straight in with no fee. On the right, a deposit of only ALGO: half of it is swapped into USDC and BTC first, and only that swapped half pays the fee. Both end with LP tokens.](assets/even-vs-uneven.svg)

## Even deposit: no fee

You add every token in the basket, in the same proportions the basket holds right now.

- **There is no basket fee.** You don't change the basket's balance, so there is nothing to pay for.
- **The amounts are a maximum.** If the mix shifts a little before your deposit goes through, the basket takes what it needs and you keep the rest.

## One token, or any mix: fee on the swapped part

You can also deposit a single token, or any amounts you like.

The basket swaps part of what you bring into its other tokens, then makes an even deposit with the result. It is one step for you.

- **Only the swapped part pays the fee.** The rest goes in free.
- **The more uneven your deposit, the more is swapped.** One token on its own is the most uneven.

The [example basket](example-basket.md#depositing-one-token) shows what a $1,000 deposit of one token gets you.

## After you deposit

You own a share of **every** token in the basket, not only the ones you brought.

- There is no set minimum or maximum. A deposit so tiny that it would earn no LP tokens is refused.
- There is no lock-up. You can withdraw whenever you like.

## Before your first deposit

On Algorand, your wallet has to accept a token before it can receive it. This is called **opting in**. Your wallet needs to opt in to the basket's LP token before your first deposit.

Algorand sets aside 0.1 ALGO in your wallet for each token it accepts. You get it back if you remove the token later.

## Always deposit through the app

Never send tokens straight to a basket's address. They would count as a gift to everyone in the basket, and nobody could return them to you.

---

**Words on this page:** [deposit](12-glossary.md#deposit) · [liquidity](12-glossary.md#liquidity) · [even deposit](12-glossary.md#even-deposit) · [opt in](12-glossary.md#opt-in) · [LP token](12-glossary.md#lp-token)

[← Previous: Swap fees](03-swap-fees.md) · [Contents](../README.md) · [Next: Withdrawing →](05-withdrawing.md)
