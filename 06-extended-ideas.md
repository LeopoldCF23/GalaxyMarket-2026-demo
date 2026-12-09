# Further ideas

These stay inside the loop the demo already draws: stake, play, refer, claim, with a gallery and a lab on the side. Each idea names the screen it would change and the service that would own it. They are optional after the stages in document 2.

## 1. The hero orbit is the product map

The home hero is a core with staking, sports, and slots on the ring. Treat that orbit as the map of the galaxy, not only a decoration.

Add roulette, prediction, the network, and the claim star as nodes. Each node shows a single live fact from the service that owns it: open stake, next fixture, claimable BET, unmatched volume. Selecting a node goes to the page, which is what the links already do.

The home read model from stage 1 is enough. No new service.

## 2. One season, everywhere

The 360-day cycle is on the volume block, and the earnings card already thinks in a streak. Make the season the clock for the whole product.

- Affiliate volume resets on the boundary.
- Season passes and achievements expire or stamp that id (document 4).
- Rankings have a season tab and an all-time tab.
- The hero can show “day 214 of 360” from the same cycle record.

One calendar stops the staking page, the earnings card, and the network from each inventing a different period.

## 3. House pools as the staking page

The staking page already groups liquidity by game: Crypto Predict, Poker, Sport Betting. Roulette and slots should be pools of the same kind.

Show three numbers that the services can actually compute: BET locked, BET the games have reserved for open bets, and BET free. If free liquidity is too low for a stake, Games refuses the bet. The player can see that on the pool card before they play. The illustrated APR becomes a trailing fee-share from settled play, labeled as history, not a promise.

Poker can remain a pool with no table until a poker module exists. The card should say the table is not open.

## 4. Proof of play

A settled session is already a `bet.settled` event. Turn a subset of those events into account-bound achievements: first roulette win, a claim streak of 16 days like the sample card, a season of sports slips.

The asset shows in the marketplace as a held achievement and on the public profile (`/user/:userName`). It is not a new drop. Rankings can filter by these marks so the creator-style ranking page also ranks players.

## 5. Skins that the games actually wear

NFT Lab produces images. Games are the place those images are seen.

A published skin entitlement changes the roulette cloth, the slot symbols, or the sports card frame for that player. A creator license lets other players rent it. The fee posts through the ledger as a creator earning, so it shows up in the same claim pipeline as interest and affiliate bonus.

This gives the lab a reason to exist after collectible floors stop being the business.

## 6. A network that pays for activity

The binary left/right picture and the linear sponsor line are the affiliate product. Keep both visuals. Constrain the payout so the tree matches play and stake.

- Direct reward pays when the invited player settles a bet or opens a stake in the cycle.
- Binary matching pays on matched volume, with a depth cap and a personal-activity requirement.
- Unmatched volume stays visible, which the home page already emphasizes, and carries into the next cycle only up to a published cap.

The affiliate service emits earnings. It does not let an operator type a bonus into a player’s claimable balance without a source event. Any real commission table still needs a compliance review in the markets where the product operates.

## 7. Claim inbox

The earnings pipeline (validation, queued, ready) can be the inbox, not only three bars.

Each line has a source link: the stake position, the bet, or the downline volume entry. The player claims all ready lines, which stage 6 already specifies, or opens one line to see why it is still validating. Support’s copilot reads this inbox rather than a separate ticket story.

A streak is the count of cycles or weeks with at least one paid claim. The “16 days” on the sample card becomes that count.

## 8. Spectator and fixtures

Sports already has a slip. A spectator mode lists live fixtures and recent slips without taking a bet. Prediction markets can use the same list.

Spectators do not move the ledger. When the player does bet, they leave spectator mode and hit the normal escrow path. This makes the sports page useful before someone is ready to stake, and it gives the AI fixture summary a place to sit.

## 9. Rankings with one fact table

The rankings page should not keep a hand-written creator list. Build it as projections:

| Board | Source |
|---|---|
| Players | `bet.settled` volume |
| Stakers | open positions |
| Networks | matched volume in the cycle |
| Creators | equipped and rented skins |
| Markets | `trade.filled`, once trading exists |

The home stat tiles read the same projections. Then “10M BET” is either a real sum or it is not on the page.

## 10. Limits in the ledger path

Loss limits, a cool-off, and self-exclusion belong next to Identity and are enforced when Games escrows a bet and when the ledger accepts a deposit into a pool. The UI can hide the button. The service still checks.

Support staff can see that a limit blocked a bet. They cannot raise the limit past what the player set, without a separate audited action.

## 11. Galaxy cash, named as BET

Every screen in the demo speaks a different unit: dollars on the earnings card, BET on the stat tiles, ETH on the trading chart, and a typed stake on roulette. Pick BET as the unit inside the product.

Fiat can appear as a secondary estimate from a published price, marked as an estimate. Trading still settles on a chain, then reports the fill in BET. The earnings card, the pools, and the games then share one scale.

## 12. A public galaxy, a private ledger

Profiles can show the display name, equipped skins, season achievements, and public ranking. They should not show claimable balances, unmatched volume, or the sponsor’s downline.

`/user/:userName` is the public page. `/account` is the private one, with the tree, the claim inbox, and linked wallets. The current demo mixes those ideas in one JSON blob. Splitting them is mostly a gateway rule: public routes never join the ledger.

## Suggested order if the core loop is already shipping

1. One BET unit and honest home tiles (ideas 9 and 11).
2. Pool cards tied to real free liquidity (idea 3).
3. Season clock shared by volume, rankings, and passes (idea 2).
4. Claim inbox with source links (idea 7).
5. Skins equipped in one game (idea 5), then achievements (idea 4).
6. Activity-qualified network rules (idea 6).
7. Spectator sports, then the orbit as a live map (ideas 8 and 1).

That order decorates the loop the prototype already explains. It does not add a second product beside it.
