Added in version 2.0.0, DMMF now supports custom potions, poisons, perks, spells, and enchantments to add casting time multipliers, cost multipliers, or change primary casting resource.

Essentially, anything object which applies a magic effect to the caster can be used to alter the casting time, cost, or casting resource.

These work similarly to the Has Active Effect and Has Active Effect With Keyword conditions. However, as these use the effect's magnitude rather than a constant float set by the configuration file, they should scale with skills, perks, and other magic effects as any other spell, perk, potion, or enchantment. 

This is achieved by adding one of the following keywords to the magic effect:

* **_DMMF_KYWD_PositiveCastTimeMult** - Reduces Casting Time
* **_DMMF_KYWD_NegativeCastTimeMul**t - Increases Casting Time
* **_DMMF_KYWD_PositiveCostMult** - makes casting cost cheaper
* **_DMMF_KYWD_NegativeCostMult** - makes casting cost more expensive
* **_DMMF_KYWD_HealthResource** - changes the primary casting resource to Health
* **_DMMF_KYWD_StaminaResource** - changes the primary casting resource to Stamina
* **_DMMF_KYWD_MagickaResource** - changes the primary casting resource to Magicka

For positive keywords, a multiplier is added equal to 1 - (the effect's magnitude / 100). This should always be between 0 and 1. If you want to reduce the casting time by 50% (cast the spell 2 times faster), set the magnitude of the effect to 50. A magnitude of 100 would reduce the casting cost to 0. 

For negative keywords, a multiplier is added equal to 1 + (the effect's magnitude / 100). This should always be > 0. If you want to increase the casting time by 100% (cast the spell 2 times slower), set the magnitude of the effect to 100.

**Example magic effects are included in the Dynamic Magic Modification Framework.esp.**

## Potions:

Create a magic effect:
* Use a positive keyword
* Magnitude sets the multiplier as described above
* Duration controls how long the effect lasts
* For resources, magnitude does not matter

Create a potion and add the effect

## Poisons:

Create a magic effect:
* Use a negative keyword
* Magnitude sets the multiplier as described above
* Duration controls how long the effect lasts
* For resources, magnitude does not matter

Create a potion and add the effect

## Perks:

Create a magic effect:
* Use a positive or negative keyword
* Magnitude sets the multiplier as described above
* Duration controls how long the effect lasts
* For resources, magnitude does not matter

Create a perk that adds a constant ability. The constant ability should have the magic effect. You can probably add similar functionality by just using

## Spells:

Create a magic effect:
* Use a positive or negative keyword
* Magnitude sets the multiplier as described above
* Duration controls how long the effect lasts
* For resources, magnitude does not matter

Create a spell and add the effect. Use a positive keyword and target self to buff your own casting speed. Make it negative and target aimed / actor to debuff enemies.

## Enchantments:

Create a magic effect:
* Use a positive or negative keyword (usually positive)
* Magnitude sets the multiplier as described above
* Duration controls how long the effect lasts
* For resources, magnitude does not matter

Create an enchantment and add the effect. Add it to an armor piece. 

## Examples:

I have included a couple of examples in the Dynamic Magic Modification Framework.esp.

These include a cast time potion (Philter of Quick Casting), a cast time poison (Lingering Poison of Sluggish Casting), a health resource potion (Philter of Blood Mage), and an enchantment (Circlet of Quick Casting). 

To test these out yourself, you can use the console to add them to your character. FEXX0807, FEXX081D, FEXX081E, FEXX0810. 

I plan to release a full mod adding alchemy and enchanting effects soon. I'll link that as an example when I do.