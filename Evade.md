# **Evade Module Documentation**

## Circular Spell Registration
### Register Circular Spell
`evade.register_circular_spell(internal_names, menu_name, radius, default_color, danger_lvl)`
- `internal_names`: Array of Strings - The internal names of the spell particles, like `["monsterAffix_FireOrbs", "anotherParticleName"]`.
- `menu_name`: String - The user-friendly name of the spell that will appear in menus.
- `radius`: Float - The radius of the circular spell area.
- `default_color`: [`ImColor`](https://github.com/ocornut/imgui/blob/master/docs/README.md) - The default color used for visualization. This uses `ImColor`, which can be set with RGBA values.
- `danger_lvl`: `evade::danger_levels` - The danger level of the spell, represented as an enum value.

> [!TIP]
> There is a 2nd function for custom explosion time

`evade.register_circular_spell_custom_duration(internal_names, menu_name, radius, default_color, danger_lvl, explosion_time)`

> [!NOTE]
> This function adds circular spell information to the evade database. It is useful for identifying and responding to area-of-effect spells effectively.

### Rectangular Spell Registration
### Register Rectangular Spell
`evade.register_rectangular_spell(identifier, names_v, width, length, color, is_dynamic, danger_lvl, is_projectile, projectile_speed)`
- `identifier`: String - A unique identifier for the spell.
- `names_v`: Array of Strings - The internal names of the spell particles, such as `["spellParticleName1", "spellParticleName2"]`. This allows multiple identifiers for the same spell.
- `width`: Float - The width of the rectangular spell area.
- `length`: Float - The length of the rectangular spell area.
- `color`: [`ImColor`](https://github.com/ocornut/imgui/blob/master/docs/README.md) - The color used for visualization, specified as an `ImColor`.
- `is_dynamic`: Boolean - Indicates whether the rectangular area can change positions or dimensions dynamically during gameplay.
- `danger_lvl`: `evade::danger_levels` - The danger level of the spell, categorized by an enum value.
- `is_projectile`: Boolean - Indicates whether the spell is a projectile.
- `projectile_speed`: Float - The speed of the projectile, if applicable.

> [!NOTE]
> This function allows for the detailed definition of rectangular spells by specifying comprehensive attributes including projectile properties.

> [!TIP]
> Code Example

```lua
local initialized_evade_db = false;
on_update(function ()
    if initialized_evade_db then
        -- only insert information 1 time
        return
    end

    -- circles
    evade.register_circular_spell({"knight_caster_holystrike_proxy"}, "HolyStrike", 1.00, color_yellow(255), danger_level.medium);
    evade.register_circular_spell({"fallen_lunatic_suicide_prep_ring"}, "Lunatic Suicide", 3.00, color_red(255), danger_level.high);
    evade.register_circular_spell({"electricLance_beamActor_B"}, "Electric Lance", 3.50, color_red(255), danger_level.high);

    -- custom explosion time circle
     evade.register_circular_spell_custom_duration({"sorc_conduit_proj_lightningArc_roundy"}, "Affix Pulse", 4.20, color_red(255), danger_level.high, 4.0);

    -- rectangles
    evade.register_rectangular_spell("Brute Slam", {"knightBrute_groundSlam_projectileCore"},
    1.20, 10.0, color_white(255), true, danger_level.high, false, 2.0);

    initialized_evade_db = true
end)
```

## Danger Zone Analysis
### Is Position Dangerous
`evade.is_dangerous_position(pos)`
- `pos`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The position to check.

> [!NOTE]
> Analyzes if a given position lies within a dangerous spell zone, which is crucial for character movement decisions.

### Is Path Through Danger Zone
`evade.is_position_passing_dangerous_zone(pos, source_pos)`
- `pos`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The target position.
- `source_pos`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The source position.

> [!NOTE]
> Checks if the path between two points intersects with any dangerous spell zones, aiding in pathfinding and movement strategies.

### Register Dash
`evade.register_dash(initialize_condition, dash_name, spell_id, range, cast_delay, enable_dash_usage_default_value, enable_dash_for_circular_spells_default_value, enable_dash_for_rect_spells)`
- `initialize_condition`: Boolean - Condition to initialize the dash registration.
- `dash_name`: String - Name of the dash ability.
- `spell_id`: Unsigned Integer - ID of the dash spell.
- `range`: Float - Range of the dash ability.
- `cast_delay`: Float - Delay before the dash is cast.
- `enable_dash_usage_default_value`: Boolean - Default value for enabling dash usage.
- `enable_dash_for_circular_spells_default_value`: Boolean - Default value for enabling dash for circular spells.
- `enable_dash_for_rect_spells`: Boolean - Default value for enabling dash for rectangular spells.

> [!NOTE]
> Registers a dash ability with specified parameters, adding it to the evade system for usage in character movement and avoidance.

> [!TIP]
> Code Example

```lua
local initialized_evade_dash_db = false;
on_update(function ()
    if initialized_evade_dash_db then
        -- only insert information 1 time
        return
    end

    local local_player = get_local_player()
    if not local_player then
        return
    end

    local spell_range = 4.5
    local cast_delay = 0.0
    local teleport_spell_id = 288106
    local is_sorcerer = local_player:get_character_class_id() == 0 -- 0 is sorcerer
    evade.register_dash(is_sorcerer, "Sorcerer Teleport", teleport_spell_id , spell_range , cast_delay, true, true, true)

    local spell_range = 6.5
    local cast_delay = 0.10
    local dash_spell_id = 358761
    local is_rogue= local_player:get_character_class_id() == 3 -- 3 is rogue
    evade.register_dash(is_rogue, "Rogue Dash", dash_spell_id, spell_range , cast_delay, true, true, true)

    initialized_evade_dash_db = true
end)
```
