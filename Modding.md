# EVE 

# Vanilla

## Estate

### Estate loyalty  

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
