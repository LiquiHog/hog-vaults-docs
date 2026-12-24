# Swap fees

Every swap pays a **fee**: a small part of what you trade, kept by the basket. Most of it goes to the people who deposited in the basket.

Most of this page is about **climbing baskets**, whose fees change with trading. A **flat basket** has one fee that never changes. See [Flat baskets: one fee](#flat-baskets-one-fee).

## Each token has a starting fee

When a basket is made, each of its tokens gets its own **starting fee**. A swap starts at both tokens' fees added together.

**Example:** if ALGO's starting fee is 0.1% and USDC's is 0.01%, a swap between them starts at 0.11%.

## The fee climbs when a token is pushed

![A line chart of one token's fee over time. It starts flat at the starting fee. While swaps keep pushing the token the same way, the fee climbs faster and faster. When the pushing stops, the fee slowly settles back down to the starting fee.](assets/fee-climb-settle.svg)

A token's fee goes up when trading keeps moving it in one direction, either into the basket or out of it. We call that **pushing** the token. The further it is pushed, the faster its fee climbs.

- **A swap pays both tokens' fees.** It pays the climbing fee of the token going in and of the token coming out, added together.
- **You pay the average along the way.** A big swap starts at a low fee and ends at a higher one. You pay the average of the two.
- **There is a ceiling.** Once the two fees together reach 99%, nothing more trades in that direction. Anything you pay beyond that point buys nothing, so check your quote.
- **Going the other way is cheap.** A swap that moves tokens back towards where they were pays only their starting fees.
- **Other tokens are not affected.** Heavy trading in ALGO does not raise the fee between USDC and BTC.

## The fee settles back

When nobody pushes a token any more, its fee slowly comes back down to the starting fee.

Each token has its own **settle time**, chosen when the basket is made. It is how long the fee takes to come back after a large push. A push twice as big takes twice as long.

The [example basket](example-basket.md#how-a-tokens-fee-climbs) shows how far and how fast one token's fee climbs.

## Why the fee works this way

When a token suddenly loses most of its value, traders rush to sell it to every basket that still pays the old price. In many pools they can take nearly all the good tokens within hours.

Here, each extra bit of selling costs more than the last, until it stops being worth it. That protects the people who deposited. How much depends on the basket's climb. [Classic](08-creating-a-basket.md#suggested-settings) baskets have almost none, and [flat baskets](#flat-baskets-one-fee) have none.

## Things that don't avoid the fee

- **Splitting a big swap into small ones.** In a climbing basket, it costs the same.
- **Depositing one token and withdrawing another.** Both steps pay the fee.

## Flat baskets: one fee

A flat basket has one fee for the whole basket, chosen when it is made. Every swap pays it once, whichever two tokens it uses. It never climbs and never settles.

**Example:** in a flat basket with a 0.3% fee, a swap from ALGO to USDC and a swap from USDC to BTC both pay 0.3%.

- **Big swaps pay a little more.** The fee is taken bit by bit along the swap, so a swap that is big next to the basket pays slightly more than the fee. At 0.3%, a swap worth a tenth of what the basket holds of the token you sell pays about 0.31%. A swap as big as all of it pays about 0.42%. Check your quote.
- **Splitting can save a little at high fees.** Several smaller swaps can pay slightly less in total than one big one. At a 1% fee, they get you about 0.04% more. At 10%, about 0.4%. At 49%, the highest fee, very large swaps get about 2% to 3% more. Depositors don't lose by it.
- **No protection if a token collapses.** The fee never climbs, so a flat basket works like a regular pool. See [Risks](10-risks.md#a-token-losing-value).
- **Lower network fees.** A swap in a flat basket costs about a quarter of a climbing basket's network fee.

## Who gets the fee

**80% goes to depositors.** It stays in the basket and makes every LP token worth more.

**20% goes to the platform.** It comes out of the fee, so you pay nothing extra. [Earnings](07-earnings.md) has the details.

---

**Words on this page:** [fee](12-glossary.md#fee) · [starting fee](12-glossary.md#starting-fee) · [push](12-glossary.md#push) · [settle time](12-glossary.md#settle-time) · [climb](12-glossary.md#climb)

[← Previous: Swapping](02-swapping.md) · [Contents](../README.md) · [Next: Depositing →](04-depositing.md)
