# Two Player Card Game Minimax

A two-player card game with AI using minimax search to find optimal play. Features 20+ custom cards with colour-based ability interactions.

## Features

- **Rich card system:** 20+ named cards across 4 colour factions (Blue, Green, Red, Yellow)
- **Ability mechanics:**
  - Bonuses for friendly colours (allied cards boost power)
  - Penalties against opponent colours
  - Copy-highest ability (steal the opponent's strongest card's power)
  - Random power bonuses
  - Losing-state bonuses (boost when losing)
- **Minimax AI:** Memoized recursive search finds theoretically optimal play
- **Configurable decks:** Test different card combinations for balance

## Requirements

- Python 3.6+ (standard library only)

## Installation

No external dependencies needed.

## Usage

```bash
python minmaxcardgame.py
```

Output shows the minimax-evaluated optimal play sequence and final game result.

## Configuration

Edit these constants at the top of the file:

- `CARDS` — Pool of available cards (list of card definitions)
- Hand size, deck size, starting hand size
- Minimax search depth
- Win condition (e.g., first to 100 power)

### Card Definition Format

```python
Card(
    id="card_name",
    name="Readable Name",
    colour="Blue",  # or "Green", "Red", "Yellow"
    base_power=10,
    ability=lambda you, opponent, allied_count, enemy_count: bonus_power
)
```



## Notes

- **Performance:** Pure Python minimax is slow. Start with small hand sizes (3–5 cards) and shallow search depths (3–4)
- Memoization via `@lru_cache` significantly speeds up repeated state evaluation
- Colour interactions are key to strategy; experiment with different colour distributions in your card pool
- To add new cards, define them in the `CARDS` list with a unique `id`, readable name, colour, and ability lambda

## Example Cards

See `minmaxcardgame.py` for examples like:

- **Tidal Trickster** (Blue) — bonus if allied Blue cards present
- **Ruby Raider** (Red) — steals opponent's highest card power
- **Forest Friend** (Green) — bonus against Red cards
- **Volatile Vortex** (Yellow) — random power boost each turn

## Example Output

- Optimal play sequences (moves chosen by minimax)

```
Top five decks in the pool (round-robin, perfect-play):
 1.  WinRate 100.00%  →  Shadow Saboteur, Celestial Champion, Harmony Herald, Sapphire Sovereign, Chaos Conductor, Frostbite Phantom, Scorching Salamander, Sun-Blessed Sage, Azure Adept, Emerald Enforcer
 2.  WinRate 91.45%  →  Violet Vortex, Chaos Conductor, Verdant Vagrant, Ruby Raider, Sun-Blessed Sage, Azure Adept, Golden Guardian, Blossom Bard, Amber Arcanist, Celestial Champion
 3.  WinRate 87.18%  →  Scorching Salamander, Sun-Blessed Sage, Golden Guardian, Violet Vortex, Verdant Vagrant, Blossom Bard, Crimson Calamity, Harmony Herald, Emerald Enforcer, Dusk Doppelgänger
 4.  WinRate 84.62%  →  Harmony Herald, Shadow Saboteur, Azure Adept, Crimson Crusher, Sun-Blessed Sage, Tidal Trickster, Scorching Salamander, Celestial Champion, Amber Arcanist, Emerald Enforcer
 5.  WinRate 82.91%  →  Scorching Salamander, Azure Adept, Celestial Champion, Violet Vortex, Chaos Conductor, Sun-Blessed Sage, Ruby Raider, Blossom Bard, Emerald Enforcer, Frostbite Phantom
```
