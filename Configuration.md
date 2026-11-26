[[🇬🇧 EN]](Configuration) | [[🇷🇺 RU]](Configuration-RU)

# Configuration

The config file is located at `plugins/DimensionTracker/config.yml` and is created automatically on first launch

To apply changes without restarting the server, use `/dt reload`. On success, it clears AFK statuses and starts counting inactivity from that point for online players if AFK detection is enabled. If the file cannot be read or contains invalid YAML, the current settings and AFK statuses stay in effect.

## Full default config

```yaml
chat:
  enabled: true

tab:
  enabled: true

afk:
  enabled: true
  timeout: 300 # seconds, must be a positive number

messages:
  advancement: true
  death: true
  join: true
  kick: true
  quit: true

colors:
  overworld: "#00FF00" # or GREEN / green
  nether: "#FF0000" # or RED / red
  end: "#FF55FF" # or LIGHT_PURPLE / light_purple
  afk: "#808080" # or GRAY / gray
  default: "#FFFFFF" # or WHITE / white
  # Custom world example:
  # custom_world_name: "#FFFF00"
```

## Sections

### `chat`

| Key       | Type    | Default | Description                          |
| --------- | ------- | ------- | ------------------------------------ |
| `enabled` | boolean | `true`  | Enable or disable chat name coloring |

Chat plugins that ignore the display name supplied to their renderer or replace the renderer afterward can bypass DimensionTracker's chat color.

### `tab`

| Key       | Type    | Default | Description                              |
| --------- | ------- | ------- | ---------------------------------------- |
| `enabled` | boolean | `true`  | Enable or disable TAB list name coloring |

### `afk`

| Key       | Type    | Default | Description                                                                    |
| --------- | ------- | ------- | ------------------------------------------------------------------------------ |
| `enabled` | boolean | `true`  | Enable or disable AFK detection                                                |
| `timeout` | integer | `300`   | Seconds of inactivity before a player is marked AFK. Must be a positive number |

### `messages`

| Key           | Type    | Default | Description                                             |
| ------------- | ------- | ------- | ------------------------------------------------------- |
| `advancement` | boolean | `true`  | Enable or disable name coloring in advancement messages |
| `death`       | boolean | `true`  | Enable or disable name coloring in death messages       |
| `join`        | boolean | `true`  | Enable or disable name coloring in join messages        |
| `kick`        | boolean | `true`  | Enable or disable name coloring in kick messages        |
| `quit`        | boolean | `true`  | Enable or disable name coloring when a player disconnects without being kicked |

> **Note:** These settings only color the player name inside the message. The message text itself remains unchanged and respects the client's language setting

### `colors`

| Key            | Type   | Default     | Description                                                                        |
| -------------- | ------ | ----------- | ---------------------------------------------------------------------------------- |
| `overworld`    | string | `"#00FF00"` | Color for players in the Overworld                                                 |
| `nether`       | string | `"#FF0000"` | Color for players in the Nether                                                    |
| `end`          | string | `"#FF55FF"` | Color for players in The End                                                       |
| `afk`          | string | `"#808080"` | Color for AFK players (overrides dimension color)                                  |
| `default`      | string | `"#FFFFFF"` | Fallback when neither a world-specific color nor a standard dimension color applies |
| `<world_name>` | string | —           | Color for a specific world by its folder name. Takes priority over dimension color |

## Color format

Colors can be specified in two formats:

- **HEX** — `"#RRGGBB"`, e.g. `"#00FF00"`
- **Named** — standard Minecraft color names, e.g. `green`, `red`, `light_purple`, `white`

If an invalid color is specified, the plugin logs a warning and falls back to the default value for that key

## Custom worlds

To set a color for a specific world, add an entry under `colors` using the world's folder name as the key:

```yaml
colors:
  my_custom_world: "#FFFF00"
  another_world: green
```

The color priority is AFK, exact world name, dimension, then `default`. A custom world with an Overworld, Nether, or End environment still uses that dimension's color unless it has its own override.

> **Note:** The key must match the world's folder name exactly, including case
