# Using Attribute Keys in Foundry VTT

This guide explains how to use **Attribute Keys** in Foundry Virtual Tabletop (Foundry VTT) to manipulate character stats and mechanics via **Active Effects**. We'll walk through the process of creating an Active Effect and explain what each **Change Mode** means, focusing primarily on `Add` and `Override` for practical use cases.

---

## 🔑 What Are Attribute Keys?

Attribute Keys are paths that point to data on an actor or item in Foundry VTT. They are used in Active Effects to modify values such as HP, MP, senses, talents, resistances, DCs, and more.

**Example attribute keys:**
- `system.abilities.Reflex.value` _This attribute key points towards a character's Reflex stat (formerly Agility)._
- `system.attributes.magykal_potency.mod` _This attribute key points towards a character's Magykal Potency DC—making any changes to it will affect the final result._
- `system.checks.Physical.mod` _This attribute key points towards a character's Physical Resistance._

> 💡 We highly recommend installing the module [Data Inspector](https://foundryvtt.com/packages/data-inspector) to easily find these attribute keys without needing to reference this guide. Remember to set your Mode to "Source", and right-click the key to copy it to your clipboard.

---

## ✨ Creating an Active Effect

1. **Open the Actor or Item** you wish to apply the effect to.
2. Navigate to the **Effects** tab.
3. Click **New Effect** underneath **Passive Effects**.
4. Fill in the following fields:
   - **Name**: Give your effect a descriptive name.
   - **Icon**: (Optional) Set an icon to visually represent the effect.
   - **Duration**: Set start/expiry conditions (e.g., 1 round, unlimited). Leave blank if you want the effect to last forever (useful for stat boosts and also setting a character's Expertises).
5. Under the **Effects** section, click **+**.
6. In each change, set:
   - **Attribute Key Path**: The path to the value you want to modify.
   - **Change Mode**: How the change affects the existing value.
   - **Value**: The number or text that applies to the key.

Repeat for each attribute you want to modify.

---

## 🔄 Change Modes Explained

Change Modes determine *how* your value modifies the existing value at the given attribute key.

| Mode       | Description                                                              |
|------------|---------------------------------------------------------------------------|
| `Add`      | Adds your value to the existing value.                                    |
| `Multiply` | Multiplies the existing value by your value.                              |
| `Custom`   | Used by some systems for special handling. Rarely used manually.          |
| `Downgrade`| Applies your value **only if it’s lower** than the current one.           |
| `Upgrade`  | Applies your value **only if it’s higher** than the current one.          |
| `Override` | Replaces the current value with yours, regardless of what it was before.  |

---

## ✅ Recommended Modes for This Guide

For most use cases, **`Add`** and **`Override`** are the primary modes you'll use.

### Use `Add`
When you want to increase (or decrease) a value dynamically.

**Example #1:**
Add +2 to your character's Charm Talent:
- **Attribute Key Path**: `system.attributes.talent.charm.value`
- **Mode**: `Add`
- **Value**: `2`

**Example #2:**
Subtract -1 to your character's Magykal Potency DC:
- **Attribute Key Path**: `system.attributes.magykal_potency.mod`
- **Mode**: `Add`
- **Value**: `-1`

**Example #3:**
Increase your character's maximum Health by 5:
- **Attribute Key Path**: `system.health.max.mod`
- **Mode**: `Add`
- **Value**: `5`

**Example #4:**
Set your character's Initiative bonus to 3:
- **Attribute Key Path**: `system.initiative.bonus`
- **Mode**: `Override`
- **Value**: `3`

### Use `Override`
When you want to set a fixed value, regardless of what it was before.

**Example:**
Give your character Climbing Expertise:
- **Attribute Key Path**: `system.attributes.move.climbing.expertise`
- **Mode**: `Override`
- **Value**: `true`

---

## ❔ I have an ability that gives me a +1 bonus to [Talent Name Here]. How do I add that in the system?
Simple! Create a new Item on your character's sheet based on what type of ability it is (**Skill**, **Class**, **Folk**, or **Technique**), then create an Active Effect.

> 💡 As an example, if this ability increased your Finesse Talent by 1, you would target `system.attributes.talent.finesse.value`, set the Change Mode to **Add**, and set the value to 1.

You can see the full list of Attribute Keys below.

---

## List of Attribute Keys

### Core Resources (Base Template - All Actor Types)
* `system.health.value`
* `system.health.min`
* `system.health.max.value`
* `system.health.max.mod`
* `system.mana.value`
* `system.mana.min`
* `system.mana.max.value`
* `system.mana.max.mod`
* `system.stamina.value`
* `system.stamina.min`
* `system.stamina.max.value`
* `system.stamina.max.mod`

### Initiative & Defense
* `system.initiative.bonus`
* `system.dodge.bonus`
* `system.evade.bonus`

### Resistances & Reduction
* `system.physical_reduction`
* `system.magykal_reduction`
* `system.checks.Physical.mod`
* `system.checks.Magykal.mod`

### Character Abilities (Character/Lordling Types)
* `system.abilities.Soul.value`
* `system.abilities.Reflex.value`
* `system.abilities.Grit.value`
* `system.abilities.Arcana.value`
* `system.abilities.Intuition.value`
* `system.abilities.Will.value`

### Monster Abilities (Monster Type)
* `system.abilities.Might.value`
* `system.abilities.Movement.value`
* `system.abilities.Defense.value`

### Lordling Abilities (Lordling Type)
* `system.abilities.Spirit.value`
* `system.abilities.Reflex.value`
* `system.abilities.Grit.value`
* `system.abilities.Will.value`

### Character-Specific Attributes
* `system.attributes.mastery`
* `system.attributes.creature_size`
* `system.attributes.weight_class`
* `system.attributes.level.value`
* `system.grail`
* `system.guild_tokens`
* `system.class.name`
* `system.class.base_hp`
* `system.class.hp_per_level`
* `system.folk.name`

### Main DCs
* `system.attributes.physical_potency.mod` _(Character/Lordling)_
* `system.attributes.physical_potency.value` _(Monster)_
* `system.attributes.magykal_potency.mod` _(Character/Lordling)_
* `system.attributes.magykal_potency.value` _(Monster)_

### Monster-Specific Attributes
* `system.attributes.physical_resistance.base`
* `system.attributes.magykal_resistance.base`
* `system.attributes.rank.value`
* `system.attributes.armor.value`
* `system.attributes.armor.min`
* `system.attributes.armor.max`

### Lordling-Specific Attributes
* `system.linkedCharacterId`
* `system.tactics.value`
* `system.tactics.min`
* `system.tactics.max`

### Movement & Expertises
* `system.attributes.move.running.value`

_Set these to `true` or `false` using **Override**._
* `system.attributes.move.running.expertise`
* `system.attributes.move.climbing.expertise`
* `system.attributes.move.crawling.expertise`
* `system.attributes.move.marching.expertise`
* `system.attributes.move.swimming.expertise`

### Senses
* `system.attributes.sense.sight.value`
* `system.attributes.sense.hearing.value`
* `system.attributes.sense.smell.value`
* `system.attributes.sense.arcane.value`
* `system.attributes.sense.touch.value`

### Talents
* `system.attributes.talent.endurance.value`
* `system.attributes.talent.nimbleness.value`
* `system.attributes.talent.finesse.value`
* `system.attributes.talent.strength.value`
* `system.attributes.talent.survival.value`
* `system.attributes.talent.charm.value`
* `system.attributes.talent.wit.value`
* `system.attributes.talent.wisdom.value`
* `system.attributes.talent.deceit.value`
* `system.attributes.talent.diplomacy.value`
* `system.attributes.talent.intimacy.value`
* `system.attributes.talent.aggression.value`

### Life Skills (Character Type Only)
* `system.life.cooking.value`
* `system.life.elixirbrewing.value`
* `system.life.fishing.value`
* `system.life.hunting.value`
* `system.life.performing.value`
* `system.life.scavenging.value`
* `system.life.cursebreaking.value`
* `system.life.coercing.value`
* `system.life.dueling.value`
* `system.life.taming.value`

### Custom Resources
_The system comes built with two custom Resource gauges, **Resource 1** and **Resource 2**, which only exist as data and not visually on the sheet. These can be used to track resource gauges like **Charges**, **Flow**, and **Ward**._
* `system.resource1.max`
* `system.resource1.min`
* `system.resource1.value`
* `system.resource2.max`
* `system.resource2.min`
* `system.resource2.value`

### Automated Abilities
* `system.booleans.aura.BodyofInfluence` _Enable this to generate an Aura for "Bodies of Influence"._

### Other Attributes
* `system.elixir_sickness.value`
* `system.biography`