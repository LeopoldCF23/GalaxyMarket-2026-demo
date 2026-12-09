# Multichain trading

The trading page is a gallery chart. It shows 7, 30, and 90 day volume in ETH, a floor, active listings, a top bid, and a short list of movers (Lunar Lotus, Galaxy Hive, and the rest). Those series are written into the component. Nothing is routed, signed, or settled.

The page can stay a single market view. Behind it, orders talk to more than one chain. The item page already names the wallets players would use: MetaMask, Rabby, Trust Wallet, and Coinbase on EVM networks, Phantom on Solana, Keplr on Cosmos, and TronLink on Tron.

![Multichain trading](./diagrams/multichain-trading.svg)

## What the player sees

One trading screen, in BET as the unit of account.

- A pair or an asset, not a hardcoded ETH series.
- A quote that names the chain it will settle on, the fee, and how long finality usually takes.
- Positions the player can actually sign for, because the wallet service knows which addresses are linked.
- History that is the same list as `/transactions` for trade entries.

The 7 / 30 / 90 day control still fits. It reads fills from the trading ledger. Movers become assets with real price changes. Floor and top bid apply only to transferable catalog assets. They disappear for account-bound kinds from document 4.

## Services

| Service | Responsibility |
|---|---|
| Wallet | Linked addresses and chain family. Already required in stage 2 |
| Quote | Price, route, fee, expiry. A quote is a short-lived offer, not a balance |
| Chain adapter | One module per family: EVM, Solana, Cosmos, Tron. Build the transaction, submit the signed payload, watch finality |
| Trading ledger | Quotes accepted, fills, failures, fees. Posts `trade.filled` for the main ledger |
| Catalog | Only if the order is for a digital asset. Game-token swaps do not need a gallery item |

The browser never chooses an RPC and hopes. It asks Quote, shows the chain, and sends the signature to the adapter that owns that chain.

## Chains, in the order the UI already implies

| Family | Wallets in the item modal | First job |
|---|---|---|
| EVM | MetaMask, Rabby, Trust, Coinbase | BET balance and a simple transfer or swap on one network |
| Solana | Phantom | The same BET representation, or a wrapped form, with its own adapter |
| Cosmos | Keplr | A later adapter. The button can stay visible and disabled until the module exists |
| Tron | TronLink | Same as Cosmos |

Ship one EVM network first. Add a second EVM network only after the adapter can tell them apart in the quote. Then Solana. Cosmos and Tron stay in the wallet modal as “not available yet” rather than as dead connect buttons that store an address and do nothing.

BET on each chain is an explicit representation: native on one chain, a known contract or mint on the others. The trading screen adds those balances into one BET number and still shows the breakdown. It does not pretend the tokens are the same object without a bridge or a treasury policy.

## Order path

1. The player picks a pair and a size.
2. Quote returns a route, a chain, a fee, and an expiry.
3. The matching wallet signs.
4. The adapter submits and waits for that chain’s finality.
5. The trading ledger records the fill or the failure.
6. The main ledger updates the player’s BET balance from `trade.filled`.
7. Home and Transactions can show the line.

A quote that expires is not submitted. A transaction that is seen but not final stays “pending” on the trading page and is absent from claimable earnings. Claim (stage 6) only pays ledger lines that are final.

## What this page is not

- It is not the roulette or sports engine. Those settle inside Games against the house pools. Trading moves assets and BET between the player and a market.
- It is not a second claim button. Fees and fills go through the ledger so the earnings card cannot double-count them.
- It does not bridge by wrapping tokens inside the adapter in an ad-hoc way. A bridge, if one is offered later, is its own adapter with its own finality and a visible delay. Until that exists, a player who holds BET on two chains sees two rows, not a silent merge.

## Failure the UI should show

| Case | What the player sees |
|---|---|
| No linked wallet for that family | Connect prompt for that wallet, using the modal that already exists |
| Quote expired | A new quote. The old signature is discarded |
| Chain rejected the transaction | The reason from the adapter, and no ledger credit |
| Finality timeout | Pending, with the transaction id, until the adapter resolves it |
| Asset is account-bound | No sell control. Link back to the item page |

## Stage fit

Trading is stage 7. It needs wallet links, the ledger, and catalog kinds. The first release can be BET on a single EVM network, with the existing chart bound to that market’s fills. Solana is the second adapter because Phantom is already in the product. Asset listings join after document 4 marks a kind as transferable.

Rankings can then grow a market column (volume, unique buyers) from `trade.filled`, beside the play and creator columns. The chart and the ranking must use the same fill table so the two pages cannot disagree.
