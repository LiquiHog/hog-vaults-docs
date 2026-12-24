# Risks

Depositing in a basket can earn you fees, and it can also lose you money. Here are the main risks, in plain words.

## Prices moving apart

When one token in a basket rises, traders buy it from the basket until its price matches other markets. So the basket sells some of the winner along the way. The same happens in reverse when a token falls.

The result: you end up with a little less than if you had simply held the same tokens yourself. Fees are what make up for this, and they don't always make up for all of it. The [example basket](example-basket.md#when-prices-move-apart) puts a number on it.

## A token losing value

You own part of **every** token in the basket. If one of them falls, your deposit falls with it.

If a token suddenly loses almost all its value, traders sell it into the basket in return for the good tokens. The basket's [climbing fee](03-swap-fees.md#why-the-fee-works-this-way) makes each extra sale cost more, so the selling slows down and stops being worth it. Depositors still lose some of the good tokens.

How much the fee protects depends on the basket's [climb](03-swap-fees.md#the-fee-climbs-when-a-token-is-pushed). With a higher climb, the selling stops sooner. A [Classic](08-creating-a-basket.md#suggested-settings) basket has almost no protection, and a [flat basket](03-swap-fees.md#flat-baskets-one-fee) has none: like a regular pool, traders can take most of the good tokens. If selling carries on for days as the fee settles, the losses keep adding up.

- **The protection is strongest at the start.** As the fee settles back, selling can begin again.
- **A slow decline over weeks is followed all the way down,** because each small push has time to settle.
- **The way out stays open.** Nothing that happens in the market can block the [even withdrawal](05-withdrawing.md#even-share-no-fee).

## Swap costs

Big swaps pay more, through [price impact and, in climbing baskets, a climbing fee](02-swapping.md#why-big-swaps-cost-more). Uneven deposits and withdrawals pay the fee on the part that is swapped.

## A basket is only as good as its tokens

- **A basket can hold any tokens.** A basket existing doesn't make its tokens safe.
- **Names can be copied.** Anyone can create a token and call it "USDC". Each token's ID number tells you which one it really is.

A basket is only as good as the tokens in it. Before depositing, make sure you trust every token it holds.

## Nothing can be changed after launch

A basket's rules and settings are fixed forever. If a basket has poor settings or a fault, nobody can fix it. Depositors would have to withdraw and move to another basket.

## The basket doesn't know the real price

A basket works out prices only from what it holds. It cannot tell a genuine market move from someone trying to take advantage of it, so it makes both more expensive.

## Stablecoins are priced like any other token

Stablecoins, such as USDC, are tokens meant to stay worth one dollar. In these baskets they are priced the same way as every other token, so large swaps between two stablecoins cost more here than in a pool built only for stablecoins.

---

**Words on this page:** [arbitrage](12-glossary.md#arbitrage) · [even withdrawal](12-glossary.md#even-withdrawal) · [price impact](12-glossary.md#price-impact) · [token ID](12-glossary.md#token-id) · [stablecoin](12-glossary.md#stablecoin)

[← Previous: Closing and reopening](09-closing-and-reopening.md) · [Contents](../README.md) · [Next: FAQ →](11-faq.md)
