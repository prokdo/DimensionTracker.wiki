[[🇬🇧 EN]](Integrations) | [[🇷🇺 RU]](Integrations-RU)

# Integrations

All integrations are optional. DimensionTracker detects supported plugins at startup and enables the corresponding integration automatically if they are present

## PlaceholderAPI

[PlaceholderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI) is a standard placeholder engine used by many Minecraft plugins

### Available placeholders

| Placeholder                    | Values                             | Description                                         |
| ------------------------------ | ---------------------------------- | --------------------------------------------------- |
| `%dimensiontracker_afk%`       | `afk` / `active`                   | AFK status of the player                            |
| `%dimensiontracker_dimension%` | `overworld` / `nether` / `the_end` | Dimension the player is currently in                |
| `%dimensiontracker_world%`     | world folder name                  | Name of the world the player is currently in        |
| `%dimensiontracker_color%`     | `#RRGGBB`                          | Current display color of the player as a hex string |

### Notes

- `%dimensiontracker_color%` returns the color currently assigned to the player — AFK color takes priority over dimension color, same as in chat and TAB
- `%dimensiontracker_dimension%` uses the internal environment name. Custom worlds not matching a built-in dimension will return their environment identifier (e.g. `normal` for Overworld-type custom worlds)
- Placeholders return an empty string for offline or null players
