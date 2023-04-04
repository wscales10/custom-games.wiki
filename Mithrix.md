# Base Damage
If a RoR2 attack does x% base damage, then calculate the OW damage as follows:
* x/100 * 50/7 = x/14
* If the attack has a proc coefficient of zero, then make the damager the relevant NullPlayer and multiply the above value by the attacker's BaseDamageMultiplier value.

# Healing
Raw healing numbers carried over from RoR2 (e.g. 20 hp for Medkit) should be multiplied by HealthScale[0].

Healing from items should be multiplied by HealingModifiers[1].

Health increases not seen as healing should be divided by HealingModifiers[0].

Healing modifiers are vectors (is healing multiplier, regen amplification amount : healing multiplier, 0)

# Options
The variable Global.Options can be used for assorted settings:

| Index | Option | Values |
| ----- | ------ | ------ |
| 0 | Music Mode | Overwatch = 0, Scuffed = 1, Broadcast = 2 |
| 1 | Use "Local Player" | True, False |
| 2 | Allow boss to move during setup | True, False |
| 3 | Command | True, False |
| 4 | Death | True, False |
| 5 | Frailty | True, False |
| 6 | Glass | True, False |

# CanDash
0. Is dash ability enabled (not including cooldown, charges)
1. Number of dash charges
2. Time at which dash charges are replenished
3. Dash mode (0 == original, 1 = new)

# DamageItemsValue
Support heroes except Zenyatta should spend >= 28% of their gold on damage items. 
Other heroes should spend >= 24%.