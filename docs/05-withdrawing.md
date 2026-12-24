# Withdrawing

When you **withdraw**, you hand LP tokens back to the basket and receive tokens in return. As with depositing, there are two ways.

## Even share: no fee

You hand back LP tokens and receive the same share of every token in the basket.

- **There is no basket fee.**
- **Nothing that happens in the market can block it.** However busy or unusual trading gets, the even withdrawal stays open.

**Example:** if you hand back 10% of all the LP tokens, you get 10% of the ALGO, 10% of the USDC and 10% of the BTC.

## Chosen tokens: fee on the swapped part

You say which tokens you want, and how much of each.

The basket takes your even share, then swaps the tokens you didn't ask for into the ones you did. Only the swapped part pays the fee.

If the price moves before your withdrawal goes through, you may receive a little more or less than you asked for, but never less than your [slippage](02-swapping.md#slippage) allows.

The [example basket](example-basket.md#withdrawing) shows what taking out a single token costs.

## Which should I choose?

- **Even share:** when you are taking out a lot, or leaving in a hurry. It is free, and nothing in the market can block it.
- **Chosen tokens:** for smaller amounts, when you only want certain tokens.

## Your LP tokens are yours

LP tokens are normal Algorand tokens. You can keep them, send them to another wallet, or sell them. Whoever holds them can withdraw with them.

## After you withdraw everything

Your wallet still accepts the basket's LP token, with 0.1 ALGO set aside for it. If you remove the token from your wallet, you get that 0.1 ALGO back. To deposit in the same basket again later, your wallet has to [opt in](04-depositing.md#before-your-first-deposit) once more.

---

**Words on this page:** [withdraw](12-glossary.md#withdraw) · [even withdrawal](12-glossary.md#even-withdrawal) · [slippage](12-glossary.md#slippage) · [LP token](12-glossary.md#lp-token)

[← Previous: Depositing](04-depositing.md) · [Contents](../README.md) · [Next: LP tokens →](06-lp-tokens.md)
