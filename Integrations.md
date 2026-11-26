[[🇬🇧 EN]](Integrations) | [[🇷🇺 RU]](Integrations-RU)

# Integrations

All integrations are optional. DimensionTracker detects supported plugins at startup and enables the corresponding integration automatically if they are present

## PlaceholderAPI

[PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) is a standard placeholder engine used by many Minecraft plugins

### Available placeholders

| Placeholder                    | Values                             | Description                                         |
| ------------------------------ | ---------------------------------- | --------------------------------------------------- |
| `%dimensiontracker_afk%`       | `afk` / `active`                   | AFK status of the player                            |
| `%dimensiontracker_dimension%` | `overworld` / `nether` / `the_end` / `custom` | Environment of the player's current world |
| `%dimensiontracker_world%`     | world folder name                  | Name of the world the player is currently in        |
| `%dimensiontracker_color%`     | `#RRGGBB`                          | Current display color of the player as a hex string |

### Notes

- `%dimensiontracker_color%` returns the color currently assigned to the player — AFK color takes priority over dimension color, same as in chat and TAB
- `%dimensiontracker_dimension%` reports the environment, so custom worlds with an Overworld environment also return `overworld`. The custom environment returns `custom`
- **Upgrading to 1.4.1:** `%dimensiontracker_dimension%` now returns `overworld` instead of `normal` for Overworld environments. Update any conditions or mappings in other plugins that expect `normal`
- Placeholders return an empty string for offline or null players
