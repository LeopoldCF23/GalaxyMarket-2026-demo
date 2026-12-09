# Digital assets

The marketplace in this demo is an NFT gallery: collections, floors, bids, creator ranks, and a mint form in the lab. That pattern is a weak fit for SoftGalaxy. Traffic to collectible drops has faded, and a picture with a resale price does not help someone stake, play, or refer.

Keep the screens. Change the object. An item is a digital asset: a right the player can use inside the galaxy, with media on the front so the marketplace still looks like a gallery.

![From listings to digital assets](./diagrams/digital-assets.svg)

## What changes

| Marketplace habit | Asset habit |
|---|---|
| Floor price is the product | Utility is the product. Price is optional |
| Mint a collection and hope for bids | Publish a right: access, receipt, skin, or pass |
| Transfer is the main verb | Use is the main verb. Transfer, rent, or expiry are policies |
| Rankings follow sales | Rankings can follow play, stake, and assets equipped |
| Lab mints immediately | Lab saves a draft. Publish attaches a right |

The categories already stored for the old home page still work as shelves: art, collectibles, music, photography, video, utility, sport, virtual worlds. Utility, sport, and virtual worlds are the shelves that match the games. Art and music stay valid when they are licenses for a table, a soundtrack, or a profile, not only a resale ticker.

## Asset types that fit this product

Each type is a catalog item plus an entitlement the other services can check.

| Type | What the player gets | Which service checks it |
|---|---|---|
| Season pass | A 360-day window aligned with the volume cycle. Cosmetic mark, fee discount, or a claim badge | Ledger, affiliate |
| Stake receipt | Proof of a lock in a named pool. Displayed in the gallery. The position itself stays in staking | Staking |
| Table skin | Roulette, slots, or sports presentation owned by the player | Games |
| Game pass | Entry to a table or a prediction market when the pool requires it | Games |
| Creator license | Others can equip the creator’s art inside a game. The creator records a use | Catalog, games |
| Achievement | Account-bound mark for a streak, a claim, or a ranking. Not transferable | Identity, rankings |
| Access key | Support tier, lab capacity, or a higher generation quota | AI studio, support |

A stake receipt is a view of a position, not a second balance. Selling the picture must not sell the locked BET unless the product explicitly makes that position transferable. Default is account-bound.

## Record

The catalog item gains a small entitlement block. Marketplace pages render it under the image, where a floor price used to dominate.

```
entitlement:
  kind: season_pass | stake_receipt | skin | game_pass | license | achievement | access_key
  bound: account | transferable | rentable
  expires_at: optional
  game: roulette | slots | sports | prediction | any
  uses: unlimited | count
```

Games ask the catalog, or a cached entitlement projection, at the start of a session. A missing pass refuses entry with a link back to the item page. The game module does not store its own copy of ownership.

## Marketplace, rewritten in place

| Existing screen | New job |
|---|---|
| `/nfts` | Shelves and filters by kind, game, and bound vs transferable |
| Item page | Media, the right in one sentence, equip or buy, holder |
| Wallet modal | Proves the address that may receive a transferable asset |
| Rankings | Holders and equipped counts, plus the play rankings from the ledger |
| NFT Lab | Still creates the media. Publish chooses the kind and the binding |
| Trading page | Optional market only for kinds marked transferable or rentable |

Primary sale can be a catalog purchase settled by the ledger in BET. A secondary market is off until document 5. Many assets never need one. Achievements and stake receipts should not be listed.

Rentals are a good fit for table skins and creator licenses: the owner keeps the asset, the renter gets `uses` or a short `expires_at`, and the ledger splits the fee. That is a closer match to “assets people use” than a one-time flip.

## Seasons

The home volume block is already “Cycle — 360 days”. Treat that cycle as a season.

- The season pass expires when the cycle closes.
- Achievements stamp the season id.
- Left and right volume reset on the cycle boundary the affiliate service already needs.
- The gallery can show “this season” without minting a new collection every month.

A new season is a new pass and a new set of achievements. It is not a new token contract by default.

## What not to carry over

- A floor-price hero on every item. Show the right first. Show a market only if the kind is transferable.
- Automatic mint on AI generate. The lab already has a human create step. Keep it.
- One royalty field as the creator’s business. Prefer a license use-fee the ledger can pay when a skin is equipped or rented. That fee is a product setting, and it needs the same review as any other payout.
- Putting house liquidity into the picture. Pool solvency stays in staking. The receipt only points at the position.

## Stage fit

Catalog in stage 2 can store the entitlement block even while every kind is still “display only”. Games start honoring `game_pass` and `skin` in stage 4. Stake receipts appear in stage 3. Season passes line up with the affiliate cycle in stage 5. Secondary trading of transferable kinds waits for stage 7.

The player-facing sentence on an item page should be concrete: “Equip this cloth on roulette” or “This receipt mirrors your Sport Betting lock.” If a sentence like that cannot be written, the item is still a collectible, and it does not need to ship.
