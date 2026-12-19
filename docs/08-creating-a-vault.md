# Creating a vault

## Who can create one

At launch, vaults are created by the LiquiHog team. Opening this up to everyone is planned.

There can be more than one vault with the same tokens. Each has its own settings and its own LP token.

## What is chosen when a vault is made

| Setting | What it means |
|---|---|
| **Tokens** | Two to eight tokens |
| **Weights** | How much of the vault's value each token makes up. See [What is a vault?](01-what-is-a-vault.md#each-token-has-a-set-share) |
| **Starting fees** | One for each token. A swap starts at both its tokens' fees added together |
| **Climb** | One for the whole vault: how fast a token's fee rises when it is pushed |
| **Settle times** | One for each token: how long its fee takes to come back down |

[Swap fees](03-swap-fees.md) explains starting fees, climb and settle times.

**A slower settle time protects depositors better** if that token suddenly loses its value. The trade-off: after a real price move, swaps of that token stay dearer for longer.

## Suggested settings

These are LiquiHog's suggestions. Whoever creates a vault can choose other values.

### Starting fees

| Type of token | Suggested starting fee |
|---|---:|
| Stablecoins that can be redeemed for one dollar each, such as USDC | 0.01% |
| Major tokens, such as ALGO, BTC and ETH | 0.1% |
| Smaller tokens | 0.3% |

### Climb and settle times: pick a style

Settings are permanent, so go by the size you expect the vault to reach, not only its first deposit. Smaller vaults get gentler climbs, because an everyday swap is a bigger share of a small vault.

Click a style to see its numbers.

<details>
<summary><b>Volume</b>: cheaper swaps, less protection</summary>

| Expected size | Climb |
|---|---:|
| Under $1,000 | 5 |
| $1,000 to $10,000 | 5 |
| $10,000 to $25,000 | 10 |
| $25,000 to $250,000 | 15 |
| $250,000 and up | 20 |

Settle time: **1 day** for major tokens and stablecoins, **7 days** for riskier tokens.

</details>

<details>
<summary><b>Balanced</b>: in the middle</summary>

| Expected size | Climb |
|---|---:|
| Under $1,000 | 5 |
| $1,000 to $10,000 | 10 |
| $10,000 to $25,000 | 15 |
| $25,000 to $250,000 | 20 |
| $250,000 and up | 30 |

Settle time: **3 days** for major tokens and stablecoins, **14 days** for riskier tokens.

</details>

<details>
<summary><b>Protective</b>: more protection, dearer large swaps</summary>

Large swaps cost more, and fees take longer to come back after a real price move.

| Expected size | Climb |
|---|---:|
| Under $1,000 | 10 |
| $1,000 to $10,000 | 15 |
| $10,000 to $25,000 | 20 |
| $25,000 to $250,000 | 30 |
| $250,000 and up | 41 |

Settle time: **7 days** for major tokens and stablecoins, **30 days** for riskier tokens.

</details>

<details>
<summary><b>Classic</b>: works like a regular pool, with almost no protection if a token collapses</summary>

Climb **1** and a settle time of **10 minutes** for every token, whatever the vault's size. Fees barely climb.

</details>

The [example vault](example-vault.md) uses the Balanced style for a vault worth $100,000: climb 20, and 3 days for all three of its tokens.

## Settings are fixed forever

Once a vault is made, nobody can change its settings, not even LiquiHog. A vault with different settings is a new vault, with its own LP token.

## What it costs

Making a vault costs a small one-time amount of about 1 to 2 ALGO, plus Algorand's network fees. It covers the balances Algorand requires the vault to keep. **It is not refunded.**

## Opening the vault

Making a vault is the first step. The second is opening it with the first deposit.

- **The first deposit sets the opening prices.** The amounts of each token decide what each one costs in the vault.
- **Get the prices right.** If they don't match other markets, traders take the difference straight away.
- **Only whoever created the vault, by paying for it, can open it the first time.** After that, anyone can deposit.

The creator gets LP tokens for that first deposit. From then on, they are a depositor like everyone else.

---

**Words on this page:** [weight](12-glossary.md#weight) · [starting fee](12-glossary.md#starting-fee) · [climb](12-glossary.md#climb) · [settle time](12-glossary.md#settle-time) · [network fee](12-glossary.md#network-fee)

[← Previous: Earnings](07-earnings.md) · [Contents](../README.md) · [Next: Closing and reopening →](09-closing-and-reopening.md)
