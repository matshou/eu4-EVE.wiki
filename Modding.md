## Estate Loyalty  

> Loyalty is a measure of how willing the estate is to aid in the nation's government. It is a modifier that decays slowly towards its base value of 50. The speed of decay depends on how further from 50 it is (further = faster) and on any other loyalty decay speed modifiers present at the time

The exact monthly loyalty gain can be calculated using the following formulas:

```lua
-- For some reason these define values are multiplied by 0.80 when used in-game,
-- so the value of 1.0 would actually end up reading 0.08 and 2.0 reading 1.6.
-- For this reason it's a good idea to declare these values keeping this in mind.

ESTATE_LOYALTY_DECAY_BASE_MIN = 1.0,		-- Loyalty change per year at middle level.
ESTATE_LOYALTY_DECAY_BASE_MAX = 2.0,		-- Loyalty change per year at most extreme levels.

estate_loyalty_decay = (50 - current_loyalty) * (ESTATE_LOYALTY_DECAY_BASE_MAX * 0.001) 
loyalty_gain_modifier = LOYALTY_GAIN_MODIFIER * 0.01

-- Use this formula when estate loyalty is below 50
positive_loyalty_gain = (estate_loyalty_decay + ESTATE_LOYALTY_DECAY_BASE_MIN) * (1 + loyalty_gain_modifier)

-- Use this formula when estate loyalty is above 50
-- Note that 'loyalty_gain_modifier' value will be clamped at 1.75
negative_loyalty_gain = (ESTATE_LOYALTY_DECAY - ESTATE_LOYALTY_DECAY_BASE_MIN) * (2 - loyalty_gain_modifier)
```

Here is a practical example of calculating monthly loyalty gain from developing estate land:

```lua
ESTATE_LOYALTY_DECAY_BASE_MIN = 1.0,
ESTATE_LOYALTY_DECAY_BASE_MAX = 2.5,

current_loyalty = 85
estate_loyalty_decay = (50 - 85) * 2.0 * 0.001 -> -0.07
loyalty_gain_modifier = 250 * 0.01 -> 2.5   -- will be clamped at 1.75

positive_loyalty_gain = (-0.07 - 0.10) * (2 - 1.75) -> -0.17

-- Do not use this formula because the loyalty is a positive value
-- negative_loyalty_gain = 

```

----

## Ruler Personality Effects

This is a complete list of personality effect keywords found in `ruler_personalities/00_core.txt`:

| Value                               | Type    | AI ruler would                                         |
| ----------------------------------- | ------- | ------------------------------------------------------ |
| `alliance_acceptance`               | Integer | *Be more likely to join an alliance.*                  |
| `building_budget_multiplier`        | Float   | *Spend more money on buildings.*[^1]                   |
| `custom_ai_explanation`             | String  | *Display a custom explanation.*                        |
| `different_religion_war_multiplier` | Float   | *Be more hostile to other religions.*[^2]              |
| `easy_war_chance_multiplier`        | Float   | *Prefer to pick on someone their own size.*[^3]        |
| `enemy_strength_multiplier`         | Float   | *Overestimate enemy strength.*                         |
| `fair_fights`                       | Boolean | *Prefer to pick on someone their own size.*            |
| `gift_chance`                       | Integer | *Send gifts more often.*                               |
| `heathen_ally_acceptance`           | Integer | *Be more likely to ally heathens.*                     |
| `heretic_ally_acceptance`           | Integer | *Be more likely to ally heretics.*                     |
| `immortal`                          | Integer | *Dummy modifier only used to get the right icon.*      |
| `knowledge_sharing`                 | Boolean | *Do more Knowledge Sharing.*                           |
| `lower_autonomy`                    | Boolean | *Want less autonomy for the oppressed.*                |
| `other_ai_help_us_multiplier`       | Integer | *Other AI are more likely to help them indirectly.*    |
| `other_ai_peace_term_bonus`         | Integer | *Negotiate better peace terms with other AI nations.*  |
| `other_ai_war_chance_multiplier`    | Float   | *Other AI are more likely to declare war on them.*[^4] |
| `peace_desire`                      | Integer | *Be less stubborn to surrender in a war.*              |
| `random_insults`                    | Boolean | *Insult you at random times.*                          |
| `razing`                            | Boolean | *Love to raze and plunder*.[^5]                        |
| `royal_marriage_acceptance`         | Integer | *Be more likely to marry.*                             |
| `send_warning_desire`               | Integer | *Be more likely to use the send warning action.*       |
| `static`                            | Boolean | *Makes `nation_designer_cost` not scale with age etc.* |
| `trade_league_acceptance`           | Integer | *Be more likely to join Trade Leagues.*                |
| `underestimate_ae`                  | Boolean | *Underestimate aggressive expansion.*                  |
| `wants_avoid_debase`                | Boolean | *Avoid debasing their currency at all costs.*          |
| `wants_avoid_loans`                 | Boolean | *Avoid taking loans at any price.*                     |
| `wants_avoid_ugly_borders`          | Boolean | *Try to avoid ugly map borders*.                       |
| `wants_betray_allies`               | Boolean | *Betray their allies without second thoughts.*         |
| `wants_colonies`                    | Boolean | *Seek to establish colonies with greater intent.*[^6]  |
| `wants_condottieri`                 | Boolean | *Prefer to use condottieri.*                           |
| `wants_debase`                      | Boolean | *Debase their currency more frequently.*               |
| `wants_disclose_attack`             | Boolean | *Disclose their attack plans ahead of time.*           |
| `wants_excommunicate`               | Boolean | *Use Excommunicate a lot more if they are the Pope.*   |
| `wants_explorers`                   | Boolean | *Use explorers more.*                                  |
| `wants_gold`                        | Boolean | *Demand gold in peace.*                                |
| `wants_heathen_land`                | Boolean | *Desire neighboring heathen land.*                     |
| `wants_heretic_land`                | Boolean | *Desire neighboring heretic land.*                     |
| `wants_land`                        | Boolean | *Desire any neighboring land possible.*                |
| `wants_loans`                       | Boolean | *Want to take loans (even from human players).*        |
| `wants_sell_provinces`              | Boolean | *Sell their provinces to pay for their debts.*         |
| `wants_sell_ships`                  | Boolean | *Be more likely to sell ships.*                        |
| `wants_threaten_war`                | Boolean | *Threaten war far more often.*                         |
| `war_chance_multiplier`             | Float   | *Start one-sided wars.*[^4]                            |

📔 *Note that all descriptions listed above are relating to positive values.*

----

[^1]: Multiplier affects building budget making AI spend more or less of their budget on buildings. 
[^2]: Determines how likely the AI is to declare wars against different religions.
[^3]: Determines how likely the AI is to declare wars on weaker targets.
[^4]: Presumably be more likely to declare wars in general resulting in more one-sided wars.
[^5]: Not really sure if this includes looting provinces.
[^6]: Also gives special objectives when starting wars (2× war priority on primitives).