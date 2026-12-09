# Project outline

SoftGalaxy is a crypto gaming product. The demo presents one loop, and every later document in this folder builds on it.

![SoftGalaxy value loop](./diagrams/value-loop.svg)

**Stake → Play → Refer → Claim**

1. **Stake.** Players lock the BET token into pools. Those pools are the house liquidity behind the games, and lockers earn yield.
2. **Play.** Roulette, slots, sports, and prediction keep people in the product and feed the reward flow.
3. **Refer.** A binary tree plus a linear affiliate tree pays direct rewards and volume bonuses upline.
4. **Claim.** Staking interest, game rewards, and affiliate bonuses settle in one dashboard.

The home page already tells that story: connect a wallet, stake and play, grow the network. The hero orbit links to staking, sports, and slots. The nav adds marketplace, trading, roulette, rankings, and support.

## What the demo is

The repository is a concept prototype, not a running economy.

| Surface | What a visitor can see | What is behind it |
|---|---|---|
| Home | Hero, platform stats, game modes, earnings, left/right volume, three-step explainer | Fixture copy in `client/src/data/data.json` |
| Marketplace | NFT browse, filters, item page, wallet modal | Local JSON and a wallet connect sketch |
| Trading | 7, 30, and 90 day volume, floor, listings, movers | Hardcoded ETH series |
| Games | Roulette, slots, sports betting | Client-side interaction, no shared ledger |
| Staking | Pool cards for prediction, poker, and sport, plus a chat panel | Static APR and volume figures |
| Rankings, support, transactions | Page shells in the nav and footer | Presentation only |
| NFT Lab | Create form and “Create with AI” | One image endpoint, draft is not stored |
| Account | Login gate held in React state | Lost on refresh |

The API is a single Express process. Users, collections, and NFTs sit in an in-memory mock. Login accepts any password for a known demo email. There is no BET contract, no house pool, no genealogy store, and no payout.

Numbers on the home page (606 users, 10M BET betting volume, 100k BET staking volume, a 5M/15M left-right ratio) are design fixtures. They show the shape of the dashboard. They are not measurements.

Two brands sit on the same prototype. The visible product is SoftGalaxy / SoftGalaxyBet. Older NFT-marketplace sections (trending collections, top creators, category tiles) are still in the repo and are not mounted on the current home page. The public nav is the source of truth for what this product is trying to be.

## Product objects

These are the nouns the later services should own.

| Object | Role in the loop |
|---|---|
| Player | Account, wallet links, play limits |
| BET | Unit of account for stake, play, and rewards |
| Pool | House liquidity for one game family, with a lock and a yield rate |
| Session | One roulette spin, slot spin, sports slip, or prediction |
| Tree | Binary placement plus a linear sponsor line |
| Volume | Left and right turnover inside a 360-day cycle |
| Earning | Interest, direct reward, or bonus, with a claim state |
| Asset | Something a player holds and can use inside the product |
| Listing | An offer to transfer or rent an asset |

The earnings panel already names the money types: total interest, direct reward, total bonus, and a claimable balance. It also sketches a pipeline (validation, queued, ready) and a 360-day volume cycle with unmatched left and right legs. That layout is the claim and affiliate domain, drawn before the services exist.

## Who it is for

- **Players** who stake, play, and claim.
- **Affiliates** who grow a binary or linear network and watch left/right volume.
- **Creators** who publish assets in the lab and see them used in the marketplace and in games.
- **The house**, which needs solvent pools, a clear ledger, and a single claim path.

## Boundaries

The prototype is a front-end concept with a thin API. The production shape is a set of small services behind one gateway, described in the next document. The React app can stay. Its pages should stop owning the numbers.

Games and the affiliate plan need a real operator, a jurisdiction, and a compensation review before they take money. These notes describe product structure. They do not choose a license or a payout formula.

Yield-bearing and transferable assets can be regulated as financial products in some markets. The asset model in document 4 is a product model. Classification is a separate review.

Before this repository is used as a codebase, replace the startup path in `config/db.js`. It does not open a database. It fetches remote text and evaluates it. Do not run `npm start` until that file is removed.

## Reading on

- [Features as services, by stage](./02-feature-microservices.md) maps each nav item onto a service and a delivery order.
- [AI on the current product](./03-ai-features.md) extends NFT Lab.
- [Digital assets](./04-digital-assets.md) replaces the collectible-drop marketplace.
- [Multichain trading](./05-multichain-trading.md) turns the trading page into a routed market.
- [Further ideas](./06-extended-ideas.md) adds concepts that still fit this loop.
