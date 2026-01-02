# Story Cycles

**Story Cycles** are CK3's event managers that persist across time and character death. They enable creating ongoing storylines that span years and survive character transitions.

This document covers story cycle validation provided by the PyChivalry LSP.

---

## Table of Contents

1. [Overview](#overview)
2. [Story Cycle Structure](#story-cycle-structure)
3. [Lifecycle Hooks](#lifecycle-hooks)
4. [Effect Groups](#effect-groups)
5. [Triggered Effects](#triggered-effects)
6. [Validation Rules](#validation-rules)
7. [LSP Features](#lsp-features)
8. [Examples](#examples)

---

## Overview

**What are Story Cycles?**

Story cycles are persistent event managers that:
- **Fire periodic effects** at specified intervals (days/months/years)
- **Persist across character death** via `on_owner_death` hook
- **Track state** with variables and scopes
- **Conditionally trigger** effects based on character state

**File Location:** `common/story_cycles/`

**Use Cases:**
- Childhood development stories (destiny_child)
- Long-term schemes or projects
- Generational storylines
- Periodic status effects

---

## Story Cycle Structure

### Basic Syntax

```ck3
story_cycle_name = {
    # Optional setup when story begins
    on_setup = { 
        # Effects executed once when story is created
    }
    
    # Optional cleanup when story ends
    on_end = { 
        # Effects executed when story is ended
    }
    
    # Optional death handler
    on_owner_death = {
        # What happens when story owner dies
        # Usually transfers story or ends it
    }
    
    # Required: At least one effect group
    effect_group = {
        # Timing interval
        days = 30  # or months/years
        
        # Optional trigger
        trigger = { ... }
        
        # Optional chance modifier
        chance = 50
        
        # Effects to execute
        add_gold = 100
        
        # Or triggered effects
        triggered_effect = { ... }
    }
}
```

### Required Elements

- **At least one `effect_group`** with timing
- **Story cycle name** (top-level key)

### Optional Elements

- `on_setup` - Initialization logic
- `on_end` - Cleanup logic
- `on_owner_death` - Death handling
- Multiple `effect_group` blocks

---

## Lifecycle Hooks

### on_setup

Executes once when the story cycle is created (via `create_story` effect).

**Common Uses:**
- Initialize variables
- Set up tracking scopes
- Add initial effects
- Record story start conditions

**Example:**
```ck3
on_setup = {
    set_variable = {
        name = story_start_date
        value = current_date
    }
    add_character_modifier = {
        modifier = destiny_marked
        years = 99
    }
}
```

**Validation:**
- ⚠️ **STORY-010**: Warning if missing (recommended but not required)
- ⚠️ **STORY-012**: Warning if empty block

---

### on_end

Executes when the story cycle is ended (via `end_story` effect or automatic completion).

**Common Uses:**
- Remove tracking variables
- Clear temporary modifiers
- Trigger conclusion event
- Cleanup saved scopes

**Example:**
```ck3
on_end = {
    if = {
        limit = { exists = scope:story.story_owner }
        scope:story.story_owner = {
            trigger_event = my_story.finale
        }
    }
    remove_variable = story_progress
}
```

**Validation:**
- ℹ️ Recommended for cleanup (no diagnostic if missing)
- ⚠️ **STORY-012**: Warning if empty block

---

### on_owner_death

Executes when the story owner (character) dies. Critical for story persistence.

**Common Uses:**
- Transfer story to heir
- End story gracefully
- Trigger special death event
- Save story state

**Example:**
```ck3
on_owner_death = {
    # Option 1: End the story
    scope:story = {
        end_story = yes
    }
    
    # Option 2: Transfer to heir
    if = {
        limit = { exists = primary_heir }
        primary_heir = {
            scope:story = {
                make_story_owner = prev
            }
        }
    }
}
```

**Validation:**
- ⚠️ **STORY-011**: Warning if missing (story will end on death)
- ⚠️ **STORY-012**: Warning if empty block

---

## Effect Groups

Effect groups define **when** and **what** effects execute periodically.

### Timing Specification

**Fixed Interval:**
```ck3
effect_group = {
    days = 30      # Every 30 days
    months = 6     # Every 6 months  
    years = 2      # Every 2 years
}
```

**Range Interval:**
```ck3
effect_group = {
    days = { 30 60 }    # Random between 30-60 days
    months = { 6 12 }   # Random between 6-12 months
    years = { 1 3 }     # Random between 1-3 years
}
```

### Optional Trigger

Add conditions for when the effect group should fire:

```ck3
effect_group = {
    months = 12
    
    trigger = {
        age >= 10
        age < 16
        NOT = { has_character_flag = story_complete }
    }
    
    add_prestige = 100
}
```

### Optional Chance

Add random chance modifier:

```ck3
effect_group = {
    months = 6
    chance = 50  # 50% chance to fire when triggered
    
    add_gold = 200
}
```

### Multiple Effect Groups

You can have multiple effect groups with different timings:

```ck3
story_name = {
    # Fast pulse for checks
    effect_group = {
        days = 30
        triggered_effect = { ... }
    }
    
    # Slow pulse for major events
    effect_group = {
        years = 5
        trigger_event = my_story.milestone
    }
}
```

**Validation:**
- ❌ **STORY-001**: Error if missing timing keyword
- ❌ **STORY-002**: Error if range has min > max
- ❌ **STORY-003**: Error if negative timing value
- ❌ **STORY-004**: Error if zero timing value
- ⚠️ **STORY-005**: Warning if very short interval (<7 days)
- ⚠️ **STORY-006**: Warning if very long interval (>20 years)
- ⚠️ **STORY-020**: Warning if empty effect group
- ⚠️ **STORY-021**: Warning if complex effects (performance concern)

---

## Triggered Effects

Triggered effects provide conditional logic within effect groups.

### Basic Structure

```ck3
triggered_effect = {
    trigger = {
        # Conditions
        has_trait = brave
        age >= 16
    }
    
    effect = {
        # Effects if conditions met
        add_prestige = 100
        add_character_modifier = {
            modifier = brave_reputation
            years = 10
        }
    }
}
```

### With Chance Modifier

```ck3
triggered_effect = {
    trigger = { always = yes }
    
    chance = 25  # 25% chance if trigger passes
    
    effect = {
        trigger_event = rare_event.1
    }
}
```

### first_valid Block

Execute the first triggered_effect whose trigger passes:

```ck3
effect_group = {
    months = 12
    
    first_valid = {
        triggered_effect = {
            trigger = { has_trait = genius }
            effect = { add_learning = 1 }
        }
        
        triggered_effect = {
            trigger = { has_trait = quick }
            effect = { add_learning_skill = 100 }
        }
        
        # Fallback if neither trait
        triggered_effect = {
            trigger = { always = yes }
            effect = { add_learning_lifestyle_xp = 50 }
        }
    }
}
```

**Validation:**
- ❌ **STORY-030**: Error if missing `trigger` block
- ❌ **STORY-031**: Error if missing `effect` block
- ❌ **STORY-032**: Error if invalid chance value (<0 or >100)
- ⚠️ **STORY-033**: Warning if trigger is always true (`always = yes`)

---

## Validation Rules

PyChivalry implements **24 diagnostic codes** for story cycles:

### Timing Validation (STORY-001 to STORY-006)

| Code | Severity | Check |
|------|----------|-------|
| STORY-001 | Error | Missing timing keyword in effect_group |
| STORY-002 | Error | Invalid timing range (min > max) |
| STORY-003 | Error | Negative timing value |
| STORY-004 | Error | Zero timing value |
| STORY-005 | Warning | Very short interval (<7 days, performance concern) |
| STORY-006 | Warning | Very long interval (>20 years, may not fire) |

### Lifecycle Validation (STORY-010 to STORY-012)

| Code | Severity | Check |
|------|----------|-------|
| STORY-010 | Warning | Missing on_setup hook (recommended) |
| STORY-011 | Warning | Missing on_owner_death hook (story ends on death) |
| STORY-012 | Warning | Empty lifecycle hook block |

### Effect Group Validation (STORY-020 to STORY-021)

| Code | Severity | Check |
|------|----------|-------|
| STORY-020 | Warning | Empty effect group (no effects) |
| STORY-021 | Warning | Complex effect group (many effects, performance concern) |

### Triggered Effect Validation (STORY-030 to STORY-033)

| Code | Severity | Check |
|------|----------|-------|
| STORY-030 | Error | Missing trigger in triggered_effect |
| STORY-031 | Error | Missing effect in triggered_effect |
| STORY-032 | Error | Invalid chance value (<0 or >100) |
| STORY-033 | Warning | Always-true trigger (redundant) |

### Complete Validation (STORY-040 to STORY-045)

| Code | Severity | Check |
|------|----------|-------|
| STORY-040 | Error | Story cycle has no effect groups |
| STORY-041 | Warning | Story cycle has only empty effect groups |
| STORY-042 | Hint | Consider adding on_owner_death for persistence |
| STORY-043 | Warning | Multiple very short intervals (performance) |
| STORY-044 | Warning | All effect groups have restrictive triggers |
| STORY-045 | Hint | Consider adding on_setup for initialization |

---

## LSP Features

### Auto-Completion

**Keywords:**
- `on_setup`, `on_end`, `on_owner_death`
- `effect_group`, `triggered_effect`, `first_valid`
- `days`, `months`, `years`, `chance`

**Snippets:**

**1. Full Story Cycle Template** (`story_cycle`)
```ck3
story_name = {
    on_setup = {
        ${1:# Setup effects}
    }
    
    on_end = {
        ${2:# Cleanup effects}
    }
    
    on_owner_death = {
        scope:story = { end_story = yes }
    }
    
    effect_group = {
        ${3|days,months,years|} = ${4:30}
        ${5:# Effects}
    }
}
```

**2. Effect Group** (`effect_group`)
```ck3
effect_group = {
    ${1|days,months,years|} = ${2:30}
    
    triggered_effect = {
        trigger = { ${3:condition} }
        effect = { ${4:effect} }
    }
}
```

**3. Triggered Effect** (`triggered_effect`)
```ck3
triggered_effect = {
    trigger = { ${1:condition} }
    effect = { ${2:effect} }
}
```

### Hover Documentation

Hovering over story cycle keywords shows:
- 📖 Field description
- 📝 Valid values
- 💡 Usage examples
- ⚠️ Common mistakes

**Icon:** 🟠 (Story Cycle Field)

### Document Symbols

Story cycles appear in VS Code's Outline view (Ctrl+Shift+O):

```
📖 destiny_child (Story Cycle)
  ├─ 🔧 on_setup (Lifecycle Hook)
  ├─ 🔧 on_end (Lifecycle Hook)
  ├─ 🔧 on_owner_death (Lifecycle Hook)
  ├─ 📦 effect_group_1 (Effect Group)
  └─ 📦 effect_group_2 (Effect Group)
```

### Real-Time Diagnostics

Validation runs automatically as you type, highlighting:
- ❌ **Errors** (red underline) - Must fix
- ⚠️ **Warnings** (yellow underline) - Recommended fixes
- ℹ️ **Hints** (blue underline) - Suggestions

---

## Examples

### Simple Story Cycle

```ck3
simple_blessing = {
    on_setup = {
        add_character_modifier = {
            modifier = blessed
            years = 5
        }
    }
    
    effect_group = {
        years = 1
        add_piety = 50
    }
}
```

### Complex Story Cycle (Vanilla Example)

```ck3
destiny_child = {
    on_setup = {
        set_variable = {
            name = destiny_story_setup_complete
            value = yes
        }
    }
    
    on_end = {
        if = {
            limit = { exists = scope:story.story_owner }
            scope:story.story_owner = {
                trigger_event = destiny_child.0002
            }
        }
    }
    
    on_owner_death = {
        scope:story = {
            end_story = yes
        }
    }
    
    # First effect group: One-time childhood gift
    effect_group = {
        months = { 60 120 }  # Between 5-10 years
        
        triggered_effect = {
            trigger = {
                NOT = { has_character_flag = destiny_childhood_gift_received }
            }
            effect = {
                trigger_event = destiny_child.0001
            }
        }
    }
    
    # Second effect group: Annual benefits
    effect_group = {
        years = 1
        
        # Ambitious parent bonus
        triggered_effect = {
            trigger = {
                any_parent = { has_trait = ambitious }
            }
            effect = {
                add_character_modifier = {
                    modifier = destiny_ambition_modifier
                    years = 5
                }
            }
        }
        
        # Adolescent prestige gain
        triggered_effect = {
            trigger = {
                age >= 10
                age < 16
            }
            effect = {
                add_prestige = 50
            }
        }
    }
}
```

### Story with first_valid

```ck3
skill_development = {
    on_setup = {
        set_variable = { name = skill_story value = yes }
    }
    
    effect_group = {
        months = 6
        
        first_valid = {
            # Best option: has mentor
            triggered_effect = {
                trigger = { exists = var:mentor }
                effect = {
                    add_learning_skill = 200
                    add_diplomacy_skill = 100
                }
            }
            
            # Good option: has good education
            triggered_effect = {
                trigger = { has_education_learning_4 = yes }
                effect = {
                    add_learning_skill = 150
                }
            }
            
            # Fallback: basic progress
            triggered_effect = {
                trigger = { always = yes }
                effect = {
                    add_learning_lifestyle_xp = 100
                }
            }
        }
    }
}
```

---

## See Also

- [CK3 Language Features](CK3-Language-Features.md) - Overview of CK3 script features
- [LSP Diagnostics](LSP-Diagnostics-Push.md) - All validation rules
- [LSP Completions](LSP-Completions.md) - Auto-completion features
- [LSP Hover](LSP-Hover.md) - Hover documentation
- [Scopes](Scopes.md) - Scope system documentation

---

*Last updated: January 2, 2026*
