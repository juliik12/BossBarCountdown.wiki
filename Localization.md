
---

# 💬 Localization / Translations

BossBarCountdown supports multiple languages through editable YAML files located in the `lang` folder.

---

## 🌐 Change Language

To change the plugin language, go to `config.yml` and set the desired language code:

```yaml
language: en
````

### ✅ Available Options

* `en`: English (default)
* `es`: Spanish
* You can create your own language!

---

## 🌍 Add a New Language

You can add support for any language by following these steps:

1. Navigate to:
   `plugins/BossBarCountdown/lang/`

2. Duplicate the default English file:
   Copy `lang_en.yml` → `lang_fr.yml` (replace `fr` with your desired language code)

3. Open the new file and translate all messages.

4. In your `config.yml`, update the language setting:

```yaml
language: fr
```

5. Restart the server.

---

## ℹ️ Notes

* Use `&` for color codes (e.g., `&a`, `&c`, `&e`)
* Do **not** remove required placeholders like `%player%`, `%time%`
* YAML formatting matters: keep indentations and quotes when necessary
* If a message is missing, the plugin will return: `§cMessage not found: <key>`

---

## 🧪 Example: English `lang_en.yml`

```yaml
help_header: "&6BossBarCountdown &7- Help"
help_start: "&e/bossbar start <type> <seconds> &7- Start a countdown"
help_stop: "&e/bossbar stop &7- Stop the current countdown"
help_reload: "&e/bossbar reload &7- Reload configuration and language"
help_test: "&e/bossbar test <type> &7- Run finish actions for a type"
help_verify: "&e/bossbar verify &7- Validate the config"
help_create: "&e/bossbar create <type> <color> <style> &7- Create a new BossBar type"

no_permission: "&cYou don't have permission to use this command."
no_permission_help: "&cYou can't view the help menu."

usage_start: "&cUsage: /bossbar start <type> <seconds>"
usage_test: "&cUsage: /bossbar test <type>"
usage_create: "&cUsage: /bossbar create <type> <color> <style>"

invalid_time: "&cThe time must be a valid number."
invalid_type: "&cThat BossBar type does not exist."
bossbar_started: "&aBossBar &f%type% &astarted for &f%seconds% &aseconds."
bossbar_stopped: "&aBossBar stopped."
bossbar_created: "&aNew BossBar type &f%type% &acreated with color &f%color% &aand style &f%style%&a."
bossbar_create_error: "&cCould not create BossBar. Check color or style values."

config_reloaded: "&aConfiguration and language reloaded."
config_correct: "&aYour configuration is valid."
config_errors: "&cFound configuration errors:"

actions_executed: "&aFinish actions executed for type &f%type%&a."

unknown_command: "&cUnknown subcommand. Use /bossbar help for help."
```

---

Luck translating! 🌍✨

