# 📘 Configuration

This page explains in detail how to configure the `bossbars` section inside `config.yml`.

## 📂 Root Key: `bossbars`

Each BossBar configuration is defined inside the `bossbars:` section. You can have multiple named types.

```yaml
bossbars:
  example_type:
    title: "&eGame starts in %time%"
    color: RED
    style: SEGMENTED_10
    type: permission
    on_finish:
      repeat: 2
      delay_between: 1
      actions:
        message_all:
          type: broadcast
          values:
            - "&aStart now!"
```

---

## 🔑 Key Descriptions

### `title`
- The text shown on the BossBar.
- Supports placeholders like `%time%` and PlaceholderAPI variables if enabled.
- Example: `&eTime left: %time%`

### `color`
- Color of the BossBar.
- Must be a valid [BarColor](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/boss/BarColor.html).
- Options: `PINK`, `BLUE`, `RED`, `GREEN`, `YELLOW`, `PURPLE`, `WHITE`

### `style`
- Style of the BossBar.
- Must be a valid [BarStyle](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/boss/BarStyle.html).
- Options: `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20`

### `type`
- Who can see the BossBar.
- `global`: all players see it.
- `permission`: only players with the permission `bossbar.view.<type>` can see it.

---

## ⏱ `on_finish` (Actions After Countdown)

Defines what happens when a countdown ends.

### `repeat`
- How many times the action block should repeat.

### `delay_between`
- Seconds to wait between each repeat.

### `actions`
- A map of named actions to execute.
- Supported types: `message`, `broadcast`, `command`, `sound`, `title`
- Each action can have a `values` list (or additional title data).

---

## 🔄 Action Types

### 📩 `message`
- Sends a private message to each player who saw the BossBar.

```yaml
msg:
  type: message
  values:
    - "&aGood luck!"
```

### 📢 `broadcast`
- Sends a message to the whole server.

```yaml
broadcast_gg:
  type: broadcast
  values:
    - "&6The game has begun!"
```

### 🧨 `command`
- Executes a command from the console.

```yaml
run_cmd:
  type: command
  values:
    - "say Game is live!"
    - "give %player% diamond 1"
```

### 🔊 `sound`
- Plays a sound to each player.
- Must be a valid Spigot [Sound enum](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).

```yaml
dragon_roar:
  type: sound
  values:
    - ENTITY_ENDER_DRAGON_GROWL
```

### 🎬 `title`
- Shows a title/subtitle with timings.

```yaml
show_title:
  type: title
  title: "&cGO!"
  subtitle: "&7Start the fight"
  fadeIn: 10
  stay: 60
  fadeOut: 20
```

---

## ⏳ Delays Between Actions

You can add `delay:` between values to add timed pauses.

```yaml
values:
  - "&fFirst step"
  - delay: 2
  - "&fSecond step"
```

---

## ✅ Example of Full Configuration

```yaml
bossbars:
  round1:
    title: "&6Round starts in %time%"
    color: YELLOW
    style: SEGMENTED_10
    type: permission
    on_finish:
      repeat: 2
      delay_between: 3
      actions:
        win_broadcast:
          type: broadcast
          values:
            - "&aLet the battle begin!"
        start_command:
          type: command
          values:
            - "say All players ready!"
        title_announcement:
          type: title
          title: "&cFight!"
          subtitle: "&fNo turning back!"
          fadeIn: 10
          stay: 40
          fadeOut: 10
```

If you make a mistake in the configuration, use `/bossbar verify` to check for errors.