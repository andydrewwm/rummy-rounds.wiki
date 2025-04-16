# Game Engine
Game mechanics are contained in `/backend/game-engine/` where the deck of cards, rounds, turns, and bot logic are defined.

## Deck Management
`deck.ts`
* Generate deck (108 cards)
* Shuffle
* Deal cards (10 each player)
* Draw from deck/discard
* Replenish deck from discard pile if empty

## Round Definitions & Validation
`phase.ts`
* List of all 10 phases
* Rules for checking if a hand completes a phase

## Turn Management
`gameLoop.ts`
* Active player
* Flow: draw, play phase (optional), discard, next player
* Skip logic, handling Wilds/Skips

## Bot Logic
`botLogic.ts`
* For now: draw card, discard random
* Later: upgrade to strategic decisions