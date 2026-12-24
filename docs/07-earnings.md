# What depositors earn

People who deposit in a basket earn in two ways: from swap fees, and from ALGO staking rewards.

## Swap fees

Every swap pays a [fee](03-swap-fees.md), and it is split like this:

| Who | Share of each fee |
|---|---:|
| Depositors | 80% |
| The platform that runs HOG Baskets | 20% |

- **The depositors' 80% stays in the basket.** You don't need to claim it. It makes every LP token worth a little more.
- **The platform's 20% comes out of the fee.** Traders pay nothing extra for it. It is set aside in whichever token the trader paid with.

## Staking rewards

**Staking** is how Algorand keeps its network running. Accounts that hold ALGO can help confirm blocks and earn rewards for it.

A basket that holds ALGO can earn these rewards too:

- **100% of the rewards go to depositors.** The platform keeps none of them.
- The basket needs at least **30,000 ALGO** before it can earn rewards. That is Algorand's own rule.
- The platform runs the computer that does the staking, and turns it on or off for each basket. It cannot move any funds.
- The platform pays Algorand's fee for turning staking on. The basket doesn't.
- The ALGO is never locked. Swaps, deposits and withdrawals all carry on as normal.

## How depositors can lose

Earning fees is not the whole story. A deposit can also lose value.

- **Prices moving apart.** When one token rises, traders buy it from the basket, so you end up holding less of the winner than if you had just kept your tokens. Fees are what make up for this. See the [example basket](example-basket.md#when-prices-move-apart).
- **A token losing value.** You own part of every token in the basket, including one that falls.
- **Uneven deposits and withdrawals.** Their swapped part pays the fee.

[Risks](10-risks.md) explains each of these in more detail.

---

**Words on this page:** [fee](12-glossary.md#fee) · [platform share](12-glossary.md#platform-share) · [staking](12-glossary.md#staking) · [LP token](12-glossary.md#lp-token)

[← Previous: LP tokens](06-lp-tokens.md) · [Contents](../README.md) · [Next: Creating a basket →](08-creating-a-basket.md)
