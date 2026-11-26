[[🇬🇧 EN]](Troubleshooting) | [[🇷🇺 RU]](Troubleshooting-RU)

# Troubleshooting

## Common problems

| Problem                                 | Solution                                                                                                                               |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Plugin doesn't load                     | Check the [Paper and Java requirements](Home) and review the server console for startup errors |
| Names aren't colored in chat or in TAB  | Check `chat.enabled` or `tab.enabled` in the [configuration](Configuration). Another plugin may override the TAB name or ignore the display name when formatting chat |
| Config changes don't apply              | Run `/dt reload` or restart the server                                                                                                 |
| Custom world color not working          | Make sure the key matches the world's folder name exactly, including case                                                              |
| AFK color not updating                  | Ensure `afk.enabled` is set to `true` in config                                                                                        |
| AFK not triggering automatically        | Check that `afk.timeout` is a positive number                                                                                          |
| Names aren't colored in system messages | Ensure the corresponding option is enabled in the `messages` section of config                                                         |
| `/dt afk` command not available         | Ensure the player has the `dimensiontracker.afk` permission                                                                            |
| PlaceholderAPI placeholders not working | Ensure PlaceholderAPI is installed and the expansion was registered — check server startup logs for any errors from DimensionTracker   |

## Still having issues?

Open an [Issue](https://github.com/prokdo/DimensionTracker/issues) with a detailed description of the problem, your server version, and any relevant console output
