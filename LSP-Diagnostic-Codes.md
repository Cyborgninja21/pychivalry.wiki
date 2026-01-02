# LSP Diagnostic Codes Reference

Complete reference of all diagnostic codes implemented in the pychivalry CK3 Language Server.

This document provides detailed information about every diagnostic code, including severity, description, and examples.

---

## Table of Contents

1. [Overview](#overview)
2. [Syntax Checks (CK3001-CK3002)](#syntax-checks-ck3001-ck3002)
3. [Semantic Checks (CK3101-CK3103)](#semantic-checks-ck3101-ck3103)
4. [Scope Checks (CK3201-CK3203)](#scope-checks-ck3201-ck3203)
5. [Style Checks (CK33xx)](#style-checks-ck33xx)
6. [Event Validation - Phase 1 (CK3420-CK3451, CK3761-CK3769)](#event-validation---phase-1-ck3420-ck3451-ck3761-ck3769)
7. [Scope Timing Checks (CK3550-CK3555)](#scope-timing-checks-ck3550-ck3555)
8. [Story Cycle Validation (STORY-001 to STORY-045)](#story-cycle-validation-story-001-to-story-045)

---

## Overview

pychivalry implements **70+ diagnostic codes** across multiple validation categories:

| Category | Code Range | Count | Description |
|----------|-----------|-------|-------------|
| **Syntax** | CK3001-CK3002 | 2 | Bracket matching, structure |
| **Semantic** | CK3101-CK3103 | 3 | Unknown effects/triggers, context violations |
| **Scope** | CK3201-CK3203 | 3 | Invalid scope chains, undefined saved scopes |
| **Style** | CK33xx | 10+ | Formatting, whitespace, conventions |
| **Event Validation** | CK3420-CK3769 | 13 | Event structure, options, portraits, themes |
| **Scope Timing** | CK3550-CK3555 | 5 | "Golden Rule" validation |
| **Story Cycles** | STORY-001 to STORY-045 | 24 | Story cycle timing, lifecycle, effects |

---

## Syntax Checks (CK3001-CK3002)

**Module:** `diagnostics.py`

Basic syntax structure validation for CK3 scripts.

| Code | Severity | Description |
|------|----------|-------------|
| **CK3001** | Error | **Unmatched closing bracket** - A `}` was found with no corresponding opening `{` |
| **CK3002** | Error | **Unclosed bracket** - An opening `{` was found with no corresponding closing `}` |

### Examples

```ck3
# CK3001: Unmatched closing bracket
my_event.1 = {
    trigger = { is_adult = yes }
}
}  # ERROR: Extra closing bracket

# CK3002: Unclosed bracket
my_event.2 = {
    trigger = {
        is_adult = yes
    # ERROR: Missing closing bracket for trigger
}
```

---

## Semantic Checks (CK3101-CK3103)

**Module:** `diagnostics.py`

Validation of effects, triggers, and their usage contexts.

| Code | Severity | Description |
|------|----------|-------------|
| **CK3101** | Warning | **Unknown trigger** - Trigger name not recognized in CK3 trigger list |
| **CK3102** | Error | **Effect in trigger block** - An effect command was used where only triggers are allowed |
| **CK3103** | Warning | **Unknown effect** - Effect name not recognized in CK3 effect list |

### Examples

```ck3
# CK3101: Unknown trigger
trigger = {
    is_adlut = yes  # WARNING: Unknown trigger (typo)
}

# CK3102: Effect in trigger block
trigger = {
    add_gold = 100  # ERROR: Effects cannot be used in trigger blocks
}

# CK3103: Unknown effect
immediate = {
    add_goldd = 100  # WARNING: Unknown effect (typo)
}
```

---

## Scope Checks (CK3201-CK3203)

**Module:** `diagnostics.py`

Validation of scope chains and scope references.

| Code | Severity | Description |
|------|----------|-------------|
| **CK3201** | Error | **Invalid scope chain** - Scope navigation path is invalid |
| **CK3202** | Warning | **Undefined saved scope** - Reference to `scope:xxx` that hasn't been defined with `save_scope_as` |
| **CK3203** | Warning | **Invalid list iteration base** - List base not valid for current scope |

### Examples

```ck3
# CK3201: Invalid scope chain
liege.invalid_scope_link = {  # ERROR: 'invalid_scope_link' not valid from character
    add_gold = 100
}

# CK3202: Undefined saved scope
scope:my_target = {  # WARNING: 'my_target' not defined with save_scope_as
    add_gold = 100
}

# CK3203: Invalid list iteration
every_invalid_list = {  # WARNING: 'invalid_list' not a valid list in this scope
    add_gold = 100
}
```

---

## Style Checks (CK33xx)

**Module:** `style_checks.py`

Code style and formatting validation according to Paradox conventions.

### Indentation Checks

| Code | Severity | Description |
|------|----------|-------------|
| **CK3301** | Warning | **Inconsistent indentation** - Content not indented at expected level |
| **CK3303** | Information | **Spaces instead of tabs** - Paradox convention prefers tabs |
| **CK3307** | Warning | **Closing brace misalignment** - Closing `}` doesn't match opening block indentation |

### Statement Structure

| Code | Severity | Description |
|------|----------|-------------|
| **CK3302** | Warning | **Multiple statements on one line** - Multiple block assignments on single line |

### Whitespace Checks

| Code | Severity | Description |
|------|----------|-------------|
| **CK3304** | Hint | **Trailing whitespace** - Line has trailing spaces/tabs |
| **CK3306** | Information | **Inconsistent operator spacing** - Missing space around `=` operator |

### Block Structure

| Code | Severity | Description |
|------|----------|-------------|
| **CK3314** | Hint | **Empty block detected** - Block `{ }` with no content |
| **CK3316** | Information | **Line exceeds length** - Line exceeds recommended 120 character limit |

### Examples

```ck3
# CK3301: Inconsistent indentation
my_event.1 = {
  trigger = { is_adult = yes }  # WARNING: Should use tabs
}

# CK3307: Closing brace misalignment
my_event.2 = {
    trigger = {
        is_adult = yes
        }  # WARNING: Should align with 'trigger'
}

# CK3314: Empty block
my_event.3 = {
    effect = { }  # HINT: Empty block
}
```

---

## Event Validation - Phase 1 (CK3420-CK3451, CK3761-CK3769)

**Module:** `paradox_checks.py`  
**Implemented:** January 2, 2026

Phase 1 Quick Wins implemented 13 essential event validation checks to catch common modding mistakes.

### Portrait & Animation Checks

| Code | Severity | Description |
|------|----------|-------------|
| **CK3420** | Error | **Invalid portrait position** - Portrait position name not recognized (valid: left_portrait, right_portrait, lower_left_portrait, lower_center_portrait, lower_right_portrait) |
| **CK3421** | Warning | **Portrait missing character** - Portrait block lacks required 'character' field |
| **CK3422** | Warning | **Invalid animation** - Animation name not recognized in valid animations list |

#### Examples

```ck3
# CK3420: Invalid portrait position
my_event.1 = {
    center_portrait = root  # ERROR: Not a valid position name
    middle_portrait = scope:friend  # ERROR: Not a valid position name
}

# CK3421: Portrait missing character
my_event.2 = {
    left_portrait = {
        animation = happiness  # WARNING: Missing 'character' field
    }
}

# CK3422: Invalid animation
my_event.3 = {
    left_portrait = {
        character = root
        animation = flying  # WARNING: Not a valid animation
    }
}
```

### Theme Validation

| Code | Severity | Description |
|------|----------|-------------|
| **CK3430** | Warning | **Invalid theme** - Theme name not recognized in valid themes list |

#### Valid Themes

`diplomacy`, `intrigue`, `martial`, `stewardship`, `learning`, `seduction`, `death`, `feast`, `hunt`, `faith`, `dread`, `friendly`, `unfriendly`, `witchcraft`, `mystic`, `corruption`

#### Example

```ck3
# CK3430: Invalid theme
my_event.4 = {
    theme = invalid_theme  # WARNING: Not a valid theme
    theme = combat  # WARNING: Use 'martial' instead
}
```

### Dynamic Description Checks

| Code | Severity | Description |
|------|----------|-------------|
| **CK3440** | Error | **triggered_desc missing trigger** - triggered_desc block requires 'trigger' field |
| **CK3441** | Error | **triggered_desc missing desc** - triggered_desc block requires 'desc' field |

#### Examples

```ck3
# CK3440 & CK3441: triggered_desc validation
my_event.5 = {
    desc = {
        triggered_desc = {
            # ERROR CK3440: Missing 'trigger' field
            # ERROR CK3441: Missing 'desc' field
        }
    }
}

# Correct usage
my_event.6 = {
    desc = {
        triggered_desc = {
            trigger = { has_trait = brave }
            desc = my_event.6.desc_brave
        }
    }
}
```

### Option Validation

| Code | Severity | Description |
|------|----------|-------------|
| **CK3450** | Error | **Option missing name** - Option block lacks required 'name' field for localization |
| **CK3451** | Warning | **Invalid trait reference** - Trait name not recognized in valid traits list |

#### Examples

```ck3
# CK3450: Option missing name
my_event.7 = {
    option = {
        add_gold = 100  # ERROR: Missing 'name' field
    }
}

# CK3451: Invalid trait reference
my_event.8 = {
    option = {
        name = my_event.8.a
        trigger = {
            has_trait = super_speed  # WARNING: Unknown trait
        }
        add_trait = awesomeness  # WARNING: Unknown trait
    }
}
```

**Note:** CK3451 trait validation requires opt-in (see [Trait Validation](CK3-Language-Features.md)).

### Event Structure Checks

| Code | Severity | Description |
|------|----------|-------------|
| **CK3761** | Error | **Invalid event type** - Event type not recognized (valid: character_event, letter_event, court_event, duel_event, feast_event, story_cycle) |
| **CK3762** | Warning | **Hidden event with options** - Hidden events have option blocks, but options are ignored |
| **CK3764** | Warning | **Non-hidden event missing desc** - Event is not hidden but lacks 'desc' field |
| **CK3766** | Error | **Multiple after blocks** - Event has multiple 'after' blocks; only first will execute |
| **CK3767** | Warning | **Empty event block** - Event has no fields or content |
| **CK3769** | Information | **Character event has no portraits** - Character event has no portrait positions defined |

#### Examples

```ck3
# CK3761: Invalid event type
my_event.9 = {
    type = invalid_type  # ERROR: Not a valid event type
}

# CK3762: Hidden event with options
my_event.10 = {
    hidden = yes
    option = {  # WARNING: Options ignored in hidden events
        name = my_event.10.a
    }
}

# CK3764: Missing desc in non-hidden event
my_event.11 = {
    type = character_event
    title = my_event.11.t
    # WARNING: Missing 'desc' field (required for visible events)
}

# CK3766: Multiple after blocks
my_event.12 = {
    after = { add_gold = 100 }
    after = { add_prestige = 100 }  # ERROR: Only first 'after' executes
}

# CK3767: Empty event
my_event.13 = {
    # WARNING: Event is empty (no content)
}

# CK3769: No portraits in character event
my_event.14 = {
    type = character_event
    desc = my_event.14.desc
    # INFO: Consider adding portrait positions for visual interest
}
```

---

## Scope Timing Checks (CK3550-CK3555)

**Module:** `scope_timing.py`

The "Golden Rule" of CK3 event scripting: scopes created in `immediate` are **NOT** available in `trigger` or `desc` blocks because those are evaluated **BEFORE** `immediate` runs.

### Event Evaluation Order

1. **trigger** — Evaluated FIRST (determines if event can fire)
2. **desc** — Triggers evaluated SECOND (which description to show)
3. **immediate** — Runs THIRD (scopes created HERE)
4. **Portraits** — Displayed FOURTH (scopes NOW available)
5. **Options** — Rendered FIFTH (scopes available)

### Diagnostic Codes

| Code | Severity | Description |
|------|----------|-------------|
| **CK3550** | Error | **Scope in trigger from immediate** - Using `scope:xxx` in trigger block, but scope is saved in immediate |
| **CK3551** | Warning | **Scope in desc from immediate** - Using `scope:xxx` in desc block, but scope is saved in immediate |
| **CK3552** | Error | **Scope in triggered_desc trigger** - Using `scope:xxx` in triggered_desc trigger, but scope is saved in immediate |
| **CK3553** | Error | **Variable checked before set** - Checking `var:xxx` in trigger, but variable is set in immediate |
| **CK3554** | Warning | **Temporary scope across events** - Using `save_temporary_scope_as` but triggering another event (scope won't persist) |

### Examples

```ck3
# CK3550: Scope in trigger from immediate
my_event.1 = {
    trigger = {
        scope:my_target = {  # ERROR: 'my_target' not available yet!
            is_adult = yes
        }
    }
    immediate = {
        random_courtier = {
            save_scope_as = my_target  # Defined HERE, after trigger evaluates
        }
    }
}

# CK3551: Scope in desc from immediate
my_event.2 = {
    desc = {
        triggered_desc = {
            trigger = { always = yes }
            desc = {
                first_valid = {
                    triggered_desc = {
                        trigger = {
                            scope:target = {  # WARNING: May not be available
                                is_adult = yes
                            }
                        }
                        desc = my_event.2.desc_adult
                    }
                }
            }
        }
    }
    immediate = {
        save_scope_as = target
    }
}

# CK3553: Variable checked before set
my_event.3 = {
    trigger = {
        var:counter >= 5  # ERROR: Variable not set yet
    }
    immediate = {
        set_variable = { name = counter value = 10 }
    }
}

# CK3554: Temporary scope across events
my_event.4 = {
    immediate = {
        random_courtier = {
            save_temporary_scope_as = temp_target  # Will NOT persist
        }
        trigger_event = {
            id = my_event.5
            # WARNING: temp_target won't be available in my_event.5
        }
    }
}
```

**Fix:** Move scope creation outside `immediate` or use `save_scope_as` instead of `save_temporary_scope_as`.

---

## Story Cycle Validation (STORY-001 to STORY-045)

**Module:** `story_cycles.py`

Comprehensive validation for CK3's story cycle event managers. See [Story Cycles](Story-Cycles.md) for complete documentation.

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

### Example

```ck3
# STORY-001: Missing timing
story_name = {
    effect_group = {
        # ERROR: No days/months/years specified
        add_gold = 100
    }
}

# STORY-011: Missing on_owner_death
story_name = {
    # WARNING: No on_owner_death handler
    # Story will end when owner dies
    effect_group = {
        months = 12
        add_prestige = 50
    }
}

# Correct usage
story_name = {
    on_setup = {
        set_variable = { name = story_started value = yes }
    }
    
    on_owner_death = {
        scope:story = { end_story = yes }
    }
    
    effect_group = {
        months = 6
        add_gold = 100
    }
}
```

---

## Configuration

All validation checks respect configuration settings:

```json
{
    "ck3Mod.validation.enableStyleChecks": true,
    "ck3Mod.validation.enableEventStructure": true,
    "ck3Mod.validation.enableScopeChecks": true,
    "ck3Mod.validation.traitValidation": false
}
```

See [VSCode Configuration](VSCode-Configuration.md) for details.

---

## See Also

- [LSP Diagnostics (Push Model)](LSP-Diagnostics-Push.md) - How diagnostics work
- [LSP Feature Matrix](LSP-Feature-Matrix.md) - All LSP features
- [Story Cycles](Story-Cycles.md) - Story cycle documentation
- [CK3 Language Features](CK3-Language-Features.md) - Language overview

---

*Last updated: January 2, 2026*
