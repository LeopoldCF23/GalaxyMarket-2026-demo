# AI on the current product

AI is already a button. NFT Lab has “Create with AI”, and `POST /api/ai/generate` sends the prompt to an image model when a key is set. Otherwise it returns a placeholder portrait. The image is not saved, not attached to the draft form, and not published to the marketplace.

The useful move is to keep that lab and put a single AI studio behind it. The studio writes drafts and explanations. It does not post ledger entries, move stakes, or settle bets.

![AI on the features that already exist](./diagrams/ai-layer.svg)

## Studio shape

| Piece | Job |
|---|---|
| AI gateway | Accepts a job from a logged-in player, stores the prompt, the status, and the result URL |
| Policy check | Rejects empty prompts, oversize jobs, and outputs that fail a safety check before they can be published |
| Model route | Image, short copy, or an explanation. The image path can keep the current provider |
| Media store | Holds the file. The catalog stores the link |
| Draft | A catalog item in `draft` until the creator publishes it |

Jobs are asynchronous. The lab polls or subscribes for the image. The request that starts a generation does not hold the gateway open for the whole render.

The model sees the prompt and the public catalog fields needed for the task. It does not see password hashes, wallet private keys, or other players’ claim lines.

## 1. Finish the lab that exists

The create form already collects name, price, collection, external link, and description. Generation should fill that form instead of opening a dead-end image.

1. The player writes a prompt on `/nftlab/ai`.
2. The studio returns an image and a suggested name, description, and collection.
3. The player edits every field. Nothing is published by the model.
4. Save creates a catalog draft (stage 2). Publish is a separate action.

Add three variations from the same prompt so the lab feels like a workshop. Store the prompt on the draft. Creators can regenerate without losing the form.

Collection consistency is the second lab tool. Given a published collection, a new prompt is rewritten to keep the same palette and subject rules the creator already set. The player still approves the image.

## 2. Marketplace

Search on the nav is a page-name lookup. Once the catalog has real items, the studio can add semantic search over titles, descriptions, and categories (art, music, sport, virtual worlds, utility). Results are catalog ids. The model does not invent items.

A listing assistant can propose a description from the image and the creator’s notes. The creator accepts the text. Rankings and floor prices stay numeric projections from the catalog and the trading ledger. The assistant does not predict a price and present it as a quote.

Moderation runs before publish. A failed check leaves the item in draft and tells the creator why. Staff can override in Support. The model does not delete another player’s published asset.

## 3. Home and earnings

The earnings card is full of lines a new player will not understand: interest, direct reward, bonus, unmatched left and right volume, a 360-day cycle.

An explainer answers from that player’s ledger and affiliate projections only.

- Why this claimable number is what it is.
- Which lines are still in validation or queued.
- What “unmatched left” means for their tree.

The answer cites the source lines. If the ledger has no rows, the explainer says the account is empty. It does not estimate a future payout or promise an APR. The staking page’s illustrated rates stay out of the prompt.

## 4. Support

Support becomes a copilot over the same history a staff member can see.

- Find the claim, the bet, or the stake the player is asking about.
- Explain the pipeline state in plain language.
- Draft a reply the staff member sends.

The copilot cannot mark a claim paid, change a tree, or unlock a stake. Those actions stay on the ledger and staking services.

## 5. Play and staking, lightly

AI does not pick roulette results, slot reels, or sports outcomes. Those are game-module results.

What does help:

- A rules summary on each game page, generated from the module’s published rule text, so the page and the server cannot drift.
- A stake explainer: lock length, what the pool funds, and when interest becomes claimable.
- A sports card that summarizes a fixture from the odds feed the sports module already uses. The summary is not a tip and does not place the bet.

## 6. Trading

Once trading is real (document 5), a market note can describe the last window the chart already shows: volume up or down, which pool or asset pair moved, whether a route failed finality. It reads fills. It does not place orders or hide fees.

## What to build first

| Order | Feature | Needs |
|---|---|---|
| 1 | Lab image saved onto the create form | AI gateway, media store |
| 2 | Draft in the catalog | Stage 2 catalog |
| 3 | Publish-time moderation | Catalog states |
| 4 | Earnings explainer | Stage 6 ledger |
| 5 | Support copilot | Staff role and ledger history |
| 6 | Semantic search and trading notes | Catalog text, then trading fills |

The current Dicebear fallback can remain for local development when no model key is configured. A production response should say that generation is unavailable, rather than presenting a placeholder as the player’s artwork.
