**Stats**, or **Attributes** as referenced in code, is a series of numerical values that determine how good/efficient a player is at performing certain tasks (attacks, spell-casting, walking, etc). ForgeBlock extends upon [Hypixel SkyBlock's stats system](https://hypixel-skyblock.fandom.com/wiki/Stats) and creates some stats of its own.
# List of Stats
## Primary Stats
The below stats are integral to the player's performance in a game and are a good indicator at how far the player has progressed in-game. Most of them are copied from Hypixel SkyBlock.

| **Stat**            | **Default Player Value** | **Effects**                                                                       | **Bounds**                                              | **Type**  |
|---------------------|--------------------------|-----------------------------------------------------------------------------------|---------------------------------------------------------|-----------|
| Health              | 100                      | Increases the amount of damage the player can take before dying.                  | [1, ∞)                                                  | Defensive |
| Defense             | 0                        | Decreases the amount of incoming damage taken.                                    | [0, ∞)                                                  | Defensive |
| True Defense        | 0                        | Like defense, but also affects true damage.                                       | [0, ∞)                                                  | Defensive |
| Damage              | 5                        | Increases the player's base damage.                                               | No bounds                                               | Offensive |
| Strength            | 0                        | Increases both the player's base damage and the final damage dealt.               | [0, ∞)                                                  | Offensive |
| Speed               | 100%                     | Increases the player's movement speed.                                            | Default [0%, 400%], can be increased by armour and pets | Misc      |
| Crit Chance         | 30%                      | Increases the chance for an attack to be a *critical hit*.                        | [0%, 100%]                                              | Offensive |
| Crit Damage         | 50%                      | Multiplies the damage on a critical attack.                                       | (-∞, ∞)                                                 | Offensive |
| Bonus Attack Speed  | 0%                       | Increases the player's attacking speed.                                           | (-100%, ∞)                                              | Offensive |
| Intelligence        | 0                        | Increases the player's mana pool and spell damage.                                | (∞, ∞)                                                  | Misc      |
| Sea Creature Chance | 0%                       | Increases the player's probability of summoning a sea creature when fishing (NYI) | [0%, 100%]                                              | Offensive |
| Magic Find          | 0%                       | Increases the player's probability of finding a rare drop.                        | (∞, ∞)                                                  | Misc      |
| Pet Luck            | 0%                       | Increases the player's probability of finding a pet drop.                         | (∞, ∞)                                                  | Misc      |
| Ferocity | 0 | Increases the number of strikes per hit (100 per extra hit), as well as a chance of getting another strike. | (0, ∞) | Offensive |

**Notes**:
- Speed is scaled down by 1000 in the game's code (100% speed is actually 0.1 speed).
- The type of skill affects where it is placed on item tooltips, with offensive skills at the top (with red numbers), and defensive and misc skills at the bottom (with green numbers).

## Supplementary Stats
These stats all perform very specific tasks and are usually trivial.

WIP

### Generic Stats

WIP

### Skill XP Boosts
The below skills boosts the player's skill XP gain.

<details>
    <summary>Click to expand</summary>

| **Stat**                  | **Default Player Value** | **Effects**                       | **Bound**  |
|---------------------------|--------------------------|-----------------------------------|------------|
| All Skills XP Boost       | 0%                       | Increases XP gain for all skills. | [-100%, ∞) |
| Farming Skill XP Boost    | 0%                       | Increases XP gain for farming.    | [-100%, ∞) |
| Mining Skill XP Boost     | 0%                       | Increases XP gain for mining.     | [-100%, ∞) |
| Combat Skill XP Boost     | 0%                       | Increases XP gain for combat.     | [-100%, ∞) |
| Foraging Skill XP Boost   | 0%                       | Increases XP gain for foraging.   | [-100%, ∞) |
| Fishing Skill XP Boost    | 0%                       | Increases XP gain for fishing.    | [-100%, ∞) |
| Enchanting Skill XP Boost | 0%                       | Increases XP gain for enchanting. | [-100%, ∞) |
| Alchemy Skill XP Boost    | 0%                       | Increases XP gain for alchemy.    | [-100%, ∞) |
| Taming Skill XP Boost     | 0%                       | Increases XP gain for taming.     | [-100%, ∞) |

</details>