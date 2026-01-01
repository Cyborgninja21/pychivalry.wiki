# CK3 Language Features

Complete reference of Crusader Kings 3 scripting language constructs supported by pychivalry.

This document provides a detailed list of **CK3 keywords, effects, triggers, scopes, and other constructs** that the language server recognizes and validates.

---

## Overview

pychivalry supports 150+ CK3 language constructs across these categories:

| Category | Count | Description |
|----------|-------|-------------|
| **Keywords** | 50+ | Control flow, blocks, event types |
| **Effects** | 30+ | State-changing commands |
| **Triggers** | 30+ | Condition checks |
| **Scopes** | 40+ | Entity references and lists |
| **Event Types** | 5 | Character, letter, court, duel, activity |

---

## Keywords

These are structural keywords that control flow and define blocks:

### Control Flow

```pdx
if = { ... }
else = { ... }
else_if = { ... }
switch = { ... }
trigger_if = { ... }
trigger_else = { ... }
trigger_else_if = { ... }
```

### Event Structure

```pdx
namespace = my_namespace
title = event.title
desc = event.desc
theme = intrigue
override_background = { ... }
immediate = { ... }
after = { ... }
option = { ... }
```

### Block Types

```pdx
trigger = { ... }          # Condition checks
limit = { ... }            # Filter in lists
effect = { ... }           # State changes
weight_multiplier = { ... } # AI weighting
modifier = { ... }         # Conditional modifiers
```

### Logical Operators

```pdx
AND = { ... }              # All conditions must be true
OR = { ... }               # Any condition must be true
NOT = { ... }              # Inverts condition
NOR = { ... }              # None of the conditions true
NAND = { ... }             # Not all conditions true
```

### Portrait Configuration

```pdx
left_portrait = { ... }
right_portrait = { ... }
lower_left_portrait = { ... }
lower_center_portrait = { ... }
lower_right_portrait = { ... }
character = scope:target
animation = personality_bold
triggered_animation = { ... }
```

### Random Selection

```pdx
random = { chance = 50 ... }
random_list = {
    10 = { ... }
    20 = { ... }
}
```

---

## Effects

Effects are commands that change game state. They can only be used in effect contexts (immediate, after, option blocks).

### Character Effects

```pdx
add_trait = brave
remove_trait = craven
add_gold = 100
remove_gold = 50
add_prestige = 200
add_piety = 100
add_stress = 25
add_dread = 10
set_relation_friend = scope:target
set_relation_rival = scope:target
add_hook = { target = scope:target type = favor_hook }
death = { death_reason = death_murder killer = scope:killer }
```

### Scope Saving

```pdx
save_scope_as = my_scope
save_temporary_scope_as = temp_scope
```

### Event Firing

```pdx
trigger_event = { id = my_event.001 days = 5 }
trigger_event = my_event.001
```

### Opinion Effects

```pdx
add_opinion = {
    target = scope:target
    modifier = my_opinion_modifier
}
reverse_add_opinion = {
    target = scope:target
    modifier = my_opinion_modifier
}
```

### Variable Effects

```pdx
set_variable = { name = my_var value = 10 }
change_variable = { name = my_var add = 5 }
clamp_variable = { name = my_var min = 0 max = 100 }
remove_variable = my_var
```

### Title Effects

```pdx
create_title_and_vassal_change = { ... }
give_title = scope:title
usurp_title = scope:title
destroy_title = scope:title
```

### War & Combat

```pdx
start_war = { ... }
end_war = { ... }
add_pressed_claim = scope:title
```

### Custom Tooltip

```pdx
custom_tooltip = my_tooltip_key
show_as_tooltip = { ... }
```

---

## Triggers

Triggers are condition checks that return true or false. They can only be used in trigger contexts (trigger blocks, limits).

### Character Triggers

```pdx
is_adult = yes
is_alive = yes
is_female = yes
is_male = yes
is_ruler = yes
is_landed = yes
is_imprisoned = yes
has_trait = brave
has_trait_rank = { trait = education_martial_4 rank >= 2 }
age >= 16
gold >= 100
prestige >= 500
piety >= 200
opinion = { target = scope:other value >= 50 }
```

### Existence Checks

```pdx
exists = scope:my_scope
exists = var:my_variable
always = yes
always = no
```

### Relationship Triggers

```pdx
is_spouse_of = scope:spouse
is_parent_of = scope:child
is_sibling_of = scope:sibling
is_vassal_of = scope:liege
has_relation_friend = scope:friend
has_relation_rival = scope:rival
```

### Title Triggers

```pdx
has_title = title:k_england
tier = king
is_de_jure_liege_or_above_target = scope:title
```

### Variable Triggers

```pdx
has_variable = my_var
var:my_var >= 10
```

### Flag Triggers

```pdx
has_character_flag = my_flag
has_global_flag = global_flag
```

### List Checks

```pdx
any_vassal = { is_adult = yes }
any_child = { age >= 16 }
count = { ... }
percent = { ... }
```

---

## Scopes

Scopes are references to game entities. They're used to navigate between objects.

### Character Scopes (Starting Points)

```pdx
root                    # The character who triggered the event
this                    # Current scope (context-dependent)
prev                    # Previous scope in chain
from                    # Event sender (in some contexts)
```

### Character Relations

```pdx
father                  # Father of current character
mother                  # Mother of current character
spouse                  # Primary spouse
primary_spouse          # Same as spouse
betrothed               # Betrothed partner
liege                   # Feudal liege
host                    # Court host (for guests)
employer                # Same as host
killer                  # Who killed this character
real_father             # Biological father
```

### Title Scopes

```pdx
primary_title           # Main title held
primary_heir            # Heir to primary title
capital_county          # Capital county title
```

### Faith & Culture

```pdx
faith                   # Character's faith
culture                 # Character's culture
religion                # Faith's religion
culture_group           # Culture's culture group
```

### Location

```pdx
location                # Current location (province)
capital_province        # Capital province
```

### Saved Scopes

```pdx
scope:my_saved_scope    # Reference a saved scope
```

---

## List Iterators

Lists iterate over collections of game entities.

### any_ (Trigger Lists)

Checks if ANY item in the list matches conditions. Returns true/false.

```pdx
any_vassal = { is_adult = yes }
any_child = { age >= 16 }
any_spouse = { has_trait = beautiful }
any_sibling = { is_alive = yes }
any_claim = { tier >= duke }
any_held_title = { tier = county }
any_courtier = { is_knight = yes }
any_prisoner = { has_trait = ambitious }
any_ally = { is_at_war = yes }
any_war_enemy = { ... }
any_realm_province = { ... }
any_neighboring_realm = { ... }
any_de_jure_vassal = { ... }
any_living_character = { ... }
```

### every_ (Effect Lists)

Applies effects to EVERY item in the list.

```pdx
every_vassal = { add_gold = 10 }
every_child = { add_trait = diligent }
every_courtier = { limit = { is_adult = yes } add_prestige = 50 }
every_held_title = { add_county_modifier = ... }
every_realm_province = { ... }
```

### random_ (Effect Lists)

Selects ONE random item from the list.

```pdx
random_vassal = {
    limit = { is_adult = yes }
    weight = { base = 10 modifier = { add = 5 has_trait = brave } }
    save_scope_as = chosen_vassal
}
random_child = { ... }
random_courtier = { ... }
random_spouse = { ... }
```

### ordered_ (Effect Lists)

Selects items in order (first, last, top N).

```pdx
ordered_vassal = {
    order_by = age
    position = 0          # First (oldest)
    save_scope_as = oldest_vassal
}
ordered_child = {
    order_by = age
    max = 3               # Top 3 oldest
    ...
}
```

### List Parameters

| Parameter | Lists | Description |
|-----------|-------|-------------|
| `limit = { }` | all | Filter items |
| `count = N` | any_ | Require exactly N matches |
| `percent >= X` | any_ | Require X% to match |
| `weight = { }` | random_ | Weighted selection |
| `order_by = field` | ordered_ | Sort criteria |
| `position = N` | ordered_ | Select Nth item |
| `min = N` | ordered_ | Minimum count |
| `max = N` | ordered_ | Maximum count |
| `check_range_bounds = no` | ordered_ | Skip range validation |

---

## Event Types

Events come in several types with different behaviors:

```pdx
type = character_event  # Standard character event with portraits
type = letter_event     # Letter/message style event
type = court_event      # Royal court event (DLC)
type = duel_event       # Combat duel event
type = activity_event   # Activity event (tours, hunts)
```

### Event Themes

Themes affect event appearance:

```pdx
theme = intrigue        # Dark, shadowy
theme = diplomacy       # Formal, courtly
theme = martial         # Military, aggressive
theme = stewardship     # Administrative
theme = learning        # Scholarly
theme = seduction       # Romantic
theme = death           # Grim, mournful
theme = feast           # Celebratory
theme = hunt            # Outdoor, nature
theme = faith           # Religious
theme = dread           # Intimidating
theme = friendly        # Warm, welcoming
theme = unfriendly      # Cold, hostile
```

---

## Script Values

Script values allow dynamic calculations:

### Fixed Values

```pdx
my_value = 100
my_multiplier = 1.5
```

### Formulas

```pdx
my_calculated_value = {
    value = 10
    add = 5
    multiply = 2
    divide = 3
    min = 0
    max = 100
}
```

### Conditional Values

```pdx
my_conditional_value = {
    value = 0
    if = {
        limit = { has_trait = ambitious }
        add = 25
    }
    else_if = {
        limit = { has_trait = content }
        add = -10
    }
    else = {
        add = 5
    }
}
```

### Scope References

```pdx
value = root.gold
value = scope:target.prestige
value = liege.monthly_income
```

---

## Variables

Variables store and manipulate persistent data:

### Variable Types

```pdx
var:my_var              # Character variable (persists on character)
local_var:temp          # Local variable (event scope only)
global_var:game_state   # Global variable (game-wide)
```

### Variable Operations

```pdx
# Set
set_variable = { name = my_var value = 10 }
set_local_variable = { name = temp value = 5 }
set_global_variable = { name = state value = 1 }

# Change
change_variable = { name = my_var add = 5 }
change_variable = { name = my_var subtract = 3 }
change_variable = { name = my_var multiply = 2 }
change_variable = { name = my_var divide = 4 }

# Clamp
clamp_variable = { name = my_var min = 0 max = 100 }

# Remove
remove_variable = my_var
remove_local_variable = temp
remove_global_variable = state
```

---

## Scripted Blocks

Scripted triggers and effects allow code reuse:

### Scripted Triggers

```pdx
# Definition (in common/scripted_triggers/)
my_scripted_trigger = {
    age >= 16
    is_adult = yes
    NOT = { has_trait = incapable }
}

# Usage
trigger = { my_scripted_trigger = yes }
```

### Scripted Effects

```pdx
# Definition (in common/scripted_effects/)
my_scripted_effect = {
    add_gold = 100
    add_prestige = 50
}

# Usage
immediate = { my_scripted_effect = yes }
```

### Parameters

```pdx
# Definition with parameters
reward_character_effect = {
    add_gold = $GOLD$
    add_prestige = $PRESTIGE$
}

# Usage with parameters
reward_character_effect = {
    GOLD = 100
    PRESTIGE = 200
}
```

---

## Quick Reference Tables

### Common Effect → Trigger Pairs

| Effect | Trigger |
|--------|---------|
| `add_trait = X` | `has_trait = X` |
| `add_gold = X` | `gold >= X` |
| `add_prestige = X` | `prestige >= X` |
| `add_piety = X` | `piety >= X` |
| `set_variable = { name = X }` | `has_variable = X` |
| `add_character_flag = X` | `has_character_flag = X` |
| `set_global_flag = X` | `has_global_flag = X` |
| `set_relation_friend` | `has_relation_friend` |

### Scope Type Summary

| Type | Examples | Common Links |
|------|----------|--------------|
| **Character** | root, liege, spouse | father, mother, primary_title |
| **Title** | primary_title, title:k_england | holder, previous_holder |
| **Province** | location, capital_province | county, barony |
| **Faith** | faith, root.faith | religious_head, religion |
| **Culture** | culture, root.culture | culture_group |

---

*Last updated: 2025-12-31*
