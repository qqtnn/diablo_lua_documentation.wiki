# **Evade Module Documentation**

## Circular Spell Registration
### Register Circular Spell
`evade.register_circular_spell(name, radius, color)`
- `name`: String - The name of the spell particle, like "monsterAffix_FireOrbs."
- `radius`: Number - The radius of the circular spell area.
- `color`: [`color`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Color) - The color used for visualization.

> [!NOTE]
> Adds circular spell information to the evade database. Useful for identifying and responding to area-of-effect spells.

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
