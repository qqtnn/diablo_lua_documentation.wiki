# **Evade Module Documentation**

## Circular Spell Registration
### Register Circular Spell
`evade.register_circular_spell(name, radius, color)`
- `name`: String - The name of the spell particle, like "monsterAffix_FireOrbs."
- `radius`: Number - The radius of the circular spell area.
- `color`: [`color`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Color) - The color used for visualization.

> [!NOTE]
> Adds circular spell information to the evade database. Useful for identifying and responding to area-of-effect spells.

> [!TIP]
> Code Example

```lua
local initialized_evade_db = false;
on_update(function ()
    if initialized_evade_db then
        -- only insert information 1 time
        return
    end

    evade.register_circular_spell({"knight_caster_holystrike_proxy"}, "HolyStrike", 1.00, color_yellow(255), danger_level.medium);
    evade.register_circular_spell({"fallen_lunatic_suicide_prep_ring"}, "Lunatic Suicide", 3.00, color_red(255), danger_level.high);
    evade.register_circular_spell({"electricLance_beamActor_B"}, "Electric Lance", 3.50, color_red(255), danger_level.high);
    evade.register_rectangular_spell({"knightBrute_groundSlam_projectileCore"}, "Brute Slam", 3.50, color_white(255), danger_level.high, true);

    initialized_evade_db = true
end)
```

## Rectangular Spell Registration
### Register Rectangular Spell
`evade.register_rectangular_spell(name, width, to, color)`
- `name`: String - The name of the spell particle.
- `width`: Number - The width of the rectangular spell area.
- `to`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The endpoint of the rectangular area.
- `color`: [`color`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Color) - The color used for visualization.

> [!NOTE]
> Registers rectangular spell data, creating a spell zone from the particle position to the specified endpoint.

### Register Rectangular Spell with Custom Points
`evade.register_rectangular_spell_cp(name, width, from, to, color)`
- `name`: String - The name of the spell particle.
- `width`: Number - The width of the rectangular spell area.
- `from`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The starting point of the rectangle.
- `to`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The endpoint of the rectangle.
- `color`: [`color`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Color) - The color used for visualization.

> [!NOTE]
> This function allows for detailed definition of rectangular spells by specifying both start and end points.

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
