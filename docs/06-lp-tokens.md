# LP tokens

**LP** stands for "liquidity provider": someone who deposits tokens in a basket so others can trade. **LP tokens** are the receipt you get for that deposit.

## What an LP token stands for

![A container of ALGO, USDC and BTC with a thin slice cut through every layer. The slice is labelled 10 percent of the LP tokens, which is 10 percent of every token in the basket: $5,000 of ALGO, $3,000 of USDC and $2,000 of BTC in a $100,000 basket.](assets/lp-share.svg)

Your LP tokens are a slice of the whole basket. If you own 10% of a basket's LP tokens, you own 10% of every token in it.

- **Your slice grows with fees.** Depositors' part of every fee stays in the basket, so each LP token is worth a little more over time.
- **Your slice follows the market.** If the basket's tokens rise or fall in price, so does your slice.
- **The number of LP tokens doesn't tell you their value.** What matters is your share of the basket.

LP tokens are normal Algorand tokens. You can keep them, send them, or sell them. Whoever holds them can [withdraw](05-withdrawing.md) with them.

## Reading an LP token's name

Every basket has its own LP token, with a name like **8T-LH-HV-C10-S1d**.

![The LP name 8T-LH-HV-C10-S1d split into its parts. 8T means 8 tokens. LH means LiquiHog. HV is the platform's code. C10 means climb 10, how fast fees rise. S1d means fees settle in 1 day. Below it, the symbol H8C10v1.](assets/lp-name.svg)

| Part | Means |
|---|---|
| **8T** | The basket holds 8 tokens |
| **LH** | LiquiHog |
| **HV** | The platform's code |
| **C10** | Its [climb](03-swap-fees.md#the-fee-climbs-when-a-token-is-pushed) is 10. A higher number means fees rise faster when a token is pushed |
| **S1d** | Its fees [settle](03-swap-fees.md#the-fee-settles-back) in 1 day. **m** is minutes, **h** is hours, **d** is days |

If the basket's tokens settle at different speeds, the name shows the shortest and the longest, as in **S1h-1d**.

The LP token's **symbol**, its short name, is built the same way: **H8C10v1** stands for HOG, 8 tokens and climb 10. The last part is a version number.

### Flat baskets

A flat basket's LP token shows its one fee instead of a climb and settle time. **4T-LH-HV-F0.05** means 4 tokens and a fee of 0.05% on every swap.

Its symbol is **H4Fv1**: HOG, 4 tokens, flat, and a version number.

## Nobody types these names

The basket writes its LP token's name and symbol itself, from its own settings. Nobody can give an LP token a misleading name.

The name doesn't list the basket's tokens. That's on purpose: anyone can create a token and call it "USDC". To know which tokens a basket really holds, check each token's ID number.

---

**Words on this page:** [LP token](12-glossary.md#lp-token) · [liquidity provider](12-glossary.md#liquidity-provider) · [climb](12-glossary.md#climb) · [settle time](12-glossary.md#settle-time) · [token ID](12-glossary.md#token-id)

[← Previous: Withdrawing](05-withdrawing.md) · [Contents](../README.md) · [Next: Earnings →](07-earnings.md)
