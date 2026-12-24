# The example basket

Every example in this guide uses the same basket. Real baskets have their own settings, so their numbers are different. Use this page to get a feel for how things work, not as a promise of what any basket will cost.

## Its settings

The basket holds three tokens and is worth $100,000.

| | ALGO | USDC | BTC |
|---|---:|---:|---:|
| Weight | 50% | 30% | 20% |
| Value in the basket | $50,000 | $30,000 | $20,000 |
| Starting fee | 0.1% | 0.01% | 0.1% |
| Fee settles in | 3 days | 3 days | 3 days |

Its fees climb at a speed called **climb 20**. That means a token's own fee doubles each time trading moves about 3.5% of what the basket holds of that token. Climb 20 is LiquiHog's [Balanced suggestion](08-creating-a-basket.md#suggested-settings) for a basket of this size.

## How a token's fee climbs

What happens to ALGO's own fee as more and more ALGO is sold to the basket:

| ALGO sold to the basket | ALGO's own fee at that point |
|---:|---:|
| 0% of its ALGO | 0.1% |
| 1.7% | 0.14% |
| 3.5% | 0.2% |
| 5% | 0.27% |
| 7% | 0.39% |
| 10% | 0.67% |
| 14% | 1.4% |
| 20% | 3.8% |
| 25% | 8.7% |
| 30% | 19% |

If nobody trades ALGO after about 7% of it was pushed, its fee is back at 0.1% in three days. A push twice as large takes twice as long.

## What starting fees add up to

A swap starts at both tokens' fees added together.

| Swap between | Starting fee |
|---|---:|
| ALGO and USDC | 0.1% + 0.01% = **0.11%** |
| USDC and BTC | 0.01% + 0.1% = **0.11%** |
| ALGO and BTC | 0.1% + 0.1% = **0.20%** |

## What different swap sizes cost

| You pay | ALGO to USDC: you get | Average fee | ALGO to BTC: you get | Average fee |
|---:|---:|---:|---:|---:|
| $10 | $9.99 | 0.11% | $9.98 | 0.20% |
| $100 | $99.62 | 0.11% | $99.45 | 0.21% |
| $1,000 | $972.66 | 0.14% | $963.25 | 0.29% |
| $3,000 | $2,770.63 | 0.22% | $2,691.34 | 0.79% |
| $6,000 | $5,140.24 | 0.49% | $4,699.41 | 5.5% |
| $10,000 | $7,743.95 | 1.7% | $5,087.83 | 36% |

In the bigger swaps, most of what you lose is [price impact](02-swapping.md#what-a-swap-does-to-the-basket), not the fee.

Swapping $1,000 of ALGO for USDC takes the fee from 0.11% at the start of the swap to 0.17% at its end. On average it pays about 0.14%.

BTC costs more because the basket holds the least of it, so the same swap moves a bigger part of it. A larger basket handles larger swaps at the same cost.

## Depositing one token

| Deposit $1,000 of | Part swapped into the other tokens | LP tokens worth |
|---|---:|---:|
| ALGO | 50% | $994.29 |
| USDC | 70% | $987.81 |
| BTC | 80% | $979.01 |

An even deposit of $500 of ALGO, $300 of USDC and $200 of BTC gets you LP tokens worth $1,000.

## Withdrawing

Handing back 10% of all LP tokens as an even share gets you $5,000 of ALGO, $3,000 of USDC and $2,000 of BTC.

Taking out $1,000 of ALGO only costs LP tokens worth about $1,006. Taking out $1,000 of BTC only costs about $1,022.

## When prices move apart

If ALGO rises 20% everywhere, the basket ends up worth $109,545. Someone who had simply held the same tokens would have $110,000. Fees are what make up for that gap.

---

[← Previous: Glossary](12-glossary.md) · [Contents](../README.md)
