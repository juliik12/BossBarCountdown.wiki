
# ❌ Troubleshooting

This section covers common issues and how to fix them when using BossBarCountdown.

---

## ⏳ Countdown Not Showing

- If your bossbar does not appear for some players, check the `type` in your config:
  - If `type: permission`, players need the permission:  
    `bossbar.view.<type>`  
    Example: `bossbar.view.countdown`

- Verify players have the correct permissions.

---

## ⚠️ Configuration Errors

Run the command:

```
/bossbar verify
```

This command will list any invalid or missing entries in your configuration file.

### Common Errors:

- **Invalid type**: The `type` must be either `global` or `permission`.
- **Invalid color**: Use valid `BarColor` enum values like `RED`, `GREEN`, `BLUE`, etc.
- **Invalid style**: Use valid `BarStyle` enum values like `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, etc.
- **Invalid action type**: Supported actions are:
  - `message`
  - `broadcast`
  - `command`
  - `sound`
  - `title`
- **Empty action values**: Each action must have at least one value.

---

## 🐞 Console Errors on Startup

- Check your YAML syntax carefully:
  - Indentation matters (use 2 spaces per indent)
  - No tabs allowed
  - Use correct quotes when necessary (e.g. for strings with `:` or special chars)
- Verify all required fields are present.

---

## 🎵 Sound Not Playing

- Make sure the sound name matches a valid Bukkit `Sound` enum.
- Sound names are case sensitive and must be exact.
- If an invalid sound is configured, the plugin logs a warning but will continue running.

---

## 💡 Tips

- Use `/bossbar help` to see command usage.
- Use `/bossbar reload` after making changes to config or language files.
- Always backup your config files before editing.
- For support, provide your server version, plugin version, and the output of `/bossbar verify`.
