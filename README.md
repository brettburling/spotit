# Spot It! 2-Player Head-to-Head Duel

A fast, local two-player version of **Spot It!**. Each player gets a card filled
with emojis. The first player to find and tap the one emoji shared by both cards
wins the round.

[Play Spot It! online](https://brettburling.github.io/spotit/)

The game runs entirely in the browser and has no build step, server, or external
dependencies.

## Screenshots

### Head-to-head duel

![Spot It! head-to-head duel](./docs/screenshots/duel.png)

### Deck inspector

![Spot It! deck inspector](./docs/screenshots/deck.png)

## How to play

1. Open [`index.html`](./index.html)
   in a modern web browser.
2. Player 1 uses the left card and Player 2 uses the right card. On smaller
   screens, the layout changes to Player 2 on top and Player 1 on the bottom.
3. Both players search their card for the single emoji that appears on both
   cards.
4. Tap the matching emoji as quickly as possible. The first correct tap earns
   one point and starts the next round.
5. The first player to reach the selected target score wins the match.

### Wrong taps

Tapping an emoji that is not the shared match shakes the card and locks that
player out for 1.2 seconds. The other player can continue searching during the
lockout.

## Controls

- **Deck order (`n=2`, `n=3`, `n=5`, `n=7`)**: Changes the difficulty and deck
  size.
  - `n=2`: 3 emojis per card, 7 cards
  - `n=3`: 4 emojis per card, 13 cards
  - `n=5`: 6 emojis per card, 31 cards
  - `n=7`: 8 emojis per card, 57 cards
- **Win target (`5`, `10`, `15`, `∞`)**: Selects the score needed to win, or
  enables endless play.
- **Flip P2**: Rotates Player 2's side for face-to-face play on a shared tablet
  or screen.
- **Sound**: Enables or disables the synthesized sound effects.
- **New Match**: Resets both scores and deals a new match.
- **Duel / Deck**: Switches between the playable duel and the full deck
  inspector.

## Deck inspector

The **Deck** view displays every generated card. Select any two cards to
highlight their exact single shared emoji. A verification badge confirms that
the generated deck preserves the Spot It! rule: every pair of cards has exactly
one match.

## Technical notes

The deck is generated at runtime using a finite projective plane
`PG(2, n)`. The available orders are prime so every pair of cards is guaranteed
to share exactly one symbol. Emoji, layout positions, and card selection are
randomized whenever a new match starts.
