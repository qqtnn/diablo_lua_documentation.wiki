# **Utility Module Documentation**

## Functions

### Is Spell Ready
`utility.is_spell_ready(spell_id)`
- `spell_id`: number (int) - The identifier of the spell to check.

> [!NOTE]
> Determines if a specific spell is ready to be cast.
> - Returns: `bool`

### Is Spell Affordable
`utility.is_spell_affordable(spell_id)`
- `spell_id`: number (int) - The identifier of the spell to check affordability.

> [!NOTE]
> Checks if a spell can be afforded based on current resources.
> - Returns: `bool`

### Can Cast Spell
`utility.can_cast_spell(spell_id)`
- `spell_id`: number (int) - The identifier of the spell to check castability.

> [!NOTE]
> Evaluates both is_spell_ready and is_spell_affordable
> - Returns: `bool`

### Get Units Inside Circle
`utility.get_units_inside_circle_list(center, radius)`
- `center`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The center point of the circle.
- `radius`: number (float) - The radius of the circle.

> [!NOTE]
> Retrieves a list of units within a specified circular area.
> - Returns: Table of [`gameobjects`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Game-Object)

### Get Units Inside Rectangle
`utility.get_units_inside_rectangle_list(origin, destination, width)`
- `origin`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The starting point of the rectangle.
- `destination`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The ending point of the rectangle.
- `width`: number (float) - The width of the rectangle.

> [!NOTE]
> Retrieves a list of units within a specified rectangular area.
> - Returns: Table of [`gameobjects`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Game-Object)

### Count Units Inside Circle
`utility.get_amount_of_units_inside_circle(center, radius)`
- `center`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The center point of the circle.
- `radius`: number (float) - The radius of the circle.

> [!NOTE]
> Counts the number of units within a circular area.
> - Returns: number (int)

### Count Units Inside Rectangle
`utility.get_amount_of_units_inside_rectangle(origin, destination, width)`
- `origin`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The starting point of the rectangle.
- `destination`: [`vec3`](https://github.com/qqtnn/diablo_lua_documentation/wiki/Vector-3) - The ending point of the rectangle.
- `width`: number (float) - The width of the rectangle.

> [!NOTE]
> Counts the number of units within a rectangular area.
> - Returns: number (int)
