# Features as services, by stage

The nav already lists the product: Home, Marketplace, Trading, Sports, Roulette, Slots, Staking, Rankings, Support. Account, NFT Lab, and Transactions sit beside those. This document turns that list into a build order. Each stage adds one service boundary and leaves the previous pages working.

![Target platform](./diagrams/target-architecture.svg)

![Delivery stages](./diagrams/delivery-stages.svg)

The React client remains the only UI. An API gateway is the only process the browser calls. Services publish events and keep their own data. The gateway does not become a second monolith with one shared database.

Suggested events, used from stage 3 onward:

| Event | Publisher | What it means |
|---|---|---|
| `player.registered` | Identity | A login exists |
| `wallet.linked` | Wallet | An address belongs to a player |
| `asset.published` | Catalog | A draft can be shown or equipped |
| `stake.locked` / `stake.released` | Staking | BET moved into or out of a pool |
| `bet.settled` | Games | A session has a result and a ledger line |
| `volume.updated` | Affiliate | Left or right turnover changed |
| `earning.accrued` | Ledger | Interest, direct reward, or bonus is claimable |
| `claim.ready` / `claim.paid` | Ledger | The home pipeline advanced |
| `trade.filled` | Trading | A route settled |

## Stage 0 — Foundation

**Demo today.** One Express process, an in-memory user list, and a React access flag that disappears on refresh.

**Outcome.** A player can register, log in, and stay logged in. The home page still renders, through the gateway, with empty states instead of fixture numbers.

**Services.**

| Service | Owns | Does not own |
|---|---|---|
| Gateway | Routes, rate limits, request auth | Business totals |
| Identity | Email, password hash, session, roles | Balances |
| Notifications | Email and in-app delivery queue | When money is owed |

**Exit.** The client reads `/home` data from the gateway. Auth is a token checked by the gateway, not a boolean in `data.json`. No page writes another service's tables.

## Stage 1 — Home

**Demo today.** `Home.jsx` mounts six blocks: hero, platform stats, game modes, earnings overview, volume indicators, and the three-step “How SoftGalaxy works”.

**Outcome.** Those blocks become a read model. They show zeros and honest empty copy until later stages publish events.

| Block | Fed by | Until then |
|---|---|---|
| Total users, betting volume, staking volume, L/R ratio | Rankings read model | Zeros, labeled as live once sources exist |
| Game mode cards | Static links to Play, Stake, Refer | Unchanged |
| Interest, direct reward, bonus, claimable | Ledger | Empty claim card |
| Payout pipeline | Ledger states | Hidden until the first accrual |
| Left and right unmatched volume, 360-day cycle | Affiliate | Empty legs |
| Connect / stake / grow | Deep links | Unchanged |

**Service.** A thin **home read** inside the gateway, or a small query service, that only aggregates public events. It stores projections, not the source of truth.

**Exit.** Refreshing the page shows the same player and the same zeros. Fixture values from `data.json` are gone from production responses.

## Stage 2 — Marketplace

**Demo today.** `/nfts` browses items, `/NFT/:productName` is the item page, and the item page can connect MetaMask, Rabby, Trust, Coinbase, Phantom, Keplr, or TronLink. Rankings is a separate page. NFT Lab is the create form.

**Outcome.** Browse, item detail, and creator pages read from a catalog. Creating an item saves a draft. Wallet connect proves an address. It does not mint.

**Service: Catalog.**

- Collections, items, media URLs, categories already named in the old home data: art, collectibles, music, photography, video, utility, sport, virtual worlds.
- Draft, published, and archived states.
- Owner is an identity id plus optional wallet addresses from the wallet service.

**Service: Wallet.** Linked addresses per player, chain family, and a verified flag. The item page calls this service instead of keeping the address only in component state.

**Rankings** at this stage is a projection over catalog activity (published count, holders). Money rankings wait for the ledger.

**Exit.** A creator can save a draft in NFT Lab, publish it, and open it from Marketplace while logged in on another browser.

Document 4 changes what an item means. This stage only gives the item a durable record.

## Stage 3 — Staking

**Demo today.** `/staking` shows three pool stories: Crypto Predict, Poker, and Sport Betting, each with an APR, volume, users, and win rate. The home hero links here.

**Outcome.** A player locks BET into a pool and sees a position. The pool is the house liquidity for one game family.

**Service: Staking.**

| Record | Fields that matter |
|---|---|
| Pool | Game family, capacity, lock rules, fee share for liquidity |
| Position | Player, pool, amount, locked-at, unlock-at |
| Accrual | Index updated on a schedule, emitted as `earning.accrued` |

Poker is on this page and not in the nav. Treat it as a pool family that can exist before a poker table exists. Prediction matches the README. Roulette and slots can join as pools when their games settle against the house.

The APR cards in the demo are illustrations. The service stores the accrual index and the fee rule. It does not advertise a fixed APR it cannot pay.

**Depends on.** Identity, wallet, and a BET balance in the ledger (even if stage 6 is the first time that balance can be claimed). For this stage, staking may keep an internal position balance and emit accruals the ledger will later ingest.

**Exit.** Lock and unlock change a position. The home staking-volume tile can show the sum of open locks.

## Stage 4 — Play

**Demo today.** Roulette spins locally and multiplies the typed stake. Slots and sports are pages with their own copy. Sports mentions a wallet signature. None of them share a bankroll.

**Outcome.** Each game is a module behind one games service. A bet escrows BET, resolves, and emits `bet.settled`.

```
Player → Games API → module (roulette | slots | sports | prediction)
                         → escrow on the ledger
                         → result
                         → bet.settled
```

| Module | Demo behavior to preserve | Server responsibility |
|---|---|---|
| Roulette | Red, black, odd, even, low, high, zero | Commit the spin result after the stake is locked |
| Slots | Reel spin | Same escrow and settlement shape |
| Sports | Slip and quoted price | Accept a quote, freeze it, settle from a result feed |
| Prediction | Named on the staking page and in the README | A market with a close time and an outcome |

House exposure for each module draws on the matching staking pool. If the pool cannot cover the open stake, the bet is refused. That is the link between Stake and Play.

Play limits (session loss, deposit pace, self-exclusion) live in Identity and are enforced in Games. The check sits in the service, not only in the button.

**Exit.** Two browsers on one account share one bankroll. A settled roulette spin shows on Transactions.

## Stage 5 — Refer

**Demo today.** Home shows unmatched left volume, unmatched right volume, and a 360-day cycle. The third how-it-works step is “Grow Your Network”: a binary or linear genealogy and commissions. Direct reward and total bonus are already rows in the earnings card.

**Outcome.** A player has a sponsor, a binary placement, and visible legs.

**Service: Affiliate.**

| Record | Purpose |
|---|---|
| Sponsor line | Linear tree, direct reward source |
| Binary node | Left and right child, placement |
| Volume entry | Amount, leg, source event, cycle id |
| Cycle | 360 days, matching the home label |

Volume listens to `bet.settled` and `stake.locked`. It does not let the client submit a volume number.

Rewards emit `earning.accrued` with a reason of `direct` or `bonus`. The home earnings rows map to those reasons.

Compensation depth, matching rules, and caps are configuration, reviewed before launch. The service should be able to run with a short, activity-qualified plan: a bonus requires a personal stake or a settled bet in the cycle, and unpaid depth is capped. That keeps the tree the UI already draws without an open-ended payout.

**Exit.** Left and right figures on Home match the affiliate service for the logged-in player. A new signup with a sponsor appears in the tree.

## Stage 6 — Claim

**Demo today.** The earnings card shows claimable value, next payout, a streak, and a three-step pipeline: validation, queued, ready. Colors in the legend (Active, Payout, Mining, New) are labels, not states.

![Claim path](./diagrams/claim-flow.svg)

**Outcome.** One claim action pays every ready earning: staking interest, game rewards, and affiliate bonuses.

**Service: Ledger.**

- Accounts and entries. Staking, games, and affiliate never move money by editing each other’s rows. They emit facts. The ledger posts entries.
- Earning documents with a source, a reason, and a state: `validating`, `queued`, `ready`, `paid`.
- A claim request that batches every `ready` line for that player and emits `claim.paid`.

Transactions (`/transactions`) is the ledger history for the player. Support can read the same history in stage 6 through a staff role, so a payout question has one record.

**Exit.** Claiming from Home reduces claimable to zero, writes a transaction, and does not let a second click pay the same lines.

## Stage 7 — Extend

Trading and AI come after the loop can settle. They are specified in the next documents so this stage stays a slot in the plan.

| Work | Document | What plugs in |
|---|---|---|
| AI drafts and explainers | [AI features](./03-ai-features.md) | Catalog, support, home, trading |
| Asset utility | [Digital assets](./04-digital-assets.md) | Catalog items become rights the games can check |
| Routed markets | [Multichain trading](./05-multichain-trading.md) | Wallet plus a trading ledger |

**Exit for the whole plan.** A new player can register, link a wallet, lock BET, play one game, appear on a sponsor’s volume, and claim. Marketplace can show an asset that game code is able to recognize. Trading and AI are additive. They are not required for that loop to close.

## How the current pages map

| Page | Stage that makes it real | Service it calls |
|---|---|---|
| `/home` | 1, then 3–6 for live numbers | Home read model |
| `/nfts`, `/NFT/:id` | 2 | Catalog, wallet |
| `/nftlab` | 2, AI in 7 | Catalog, AI studio |
| `/staking` | 3 | Staking, ledger |
| `/roulette`, `/slots`, `/sports-betting` | 4 | Games |
| Account network | 5 | Affiliate |
| Earnings and `/transactions` | 6 | Ledger |
| `/rankings` | 2 for creators, 4–5 for play and volume | Rankings projection |
| `/support` | 6 | Support over ledger history |
| `/trading` | 7 | Trading |
