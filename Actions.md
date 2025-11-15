# Actions

Actions are the heart of your custom commands. They are what make your commands do things, from sending messages to teleporting players.

## Structure

Actions are defined under an `actions` block. This block can be at the top level of your command file (for commands with no arguments) or nested within an argument.

```yaml
actions:
  <action_type>: <value>
```

---

## Action Types

### Message

The `message` action sends a message directly to the player who executed the command. It takes a list of strings, where each string is a new line.

```yaml
actions:
  message:
    - "This is the first line."
    - "&aThis is the second line, in green."
```

### Broadcast

The `broadcast` action sends a message to every player on the server. It also takes a list of strings.

```yaml
actions:
  broadcast:
    - "&eA server-wide announcement!"
    - "&6Everyone can see this."
```

### Console

The `console` action executes a command as if it were typed into the server console. It takes a list of commands to execute.

```yaml
actions:
  console:
    - "say A command from the console!"
    - "gamemode survival {sender}"
```

### Player

The `player` action forces the player who ran the command to execute a command or send a chat message. If the string starts with a `/`, it's a command; otherwise, it's a chat message.

```yaml
actions:
  player:
    - "/spawn"
    - "I love this server!"
```

### Sound

The `sound` action plays a sound for the player. You can find a list of valid sound names on the [Minecraft Wiki](https://minecraft.gamepedia.com/Sounds.json).

```yaml
actions:
  sound:
    - "ENTITY_PLAYER_LEVELUP"
    - "BLOCK_NOTE_BLOCK_PLING"
```

### Teleport

The `teleport` action teleports a player. It uses a map of key-value pairs.

**Teleport to Coordinates:**
```yaml
actions:
  teleport:
    who: <player_to_teleport>
    world: <world_name>
    x: <x_coordinate>
    y: <y_coordinate>
    z: <z_coordinate>
```

**Teleport to Another Player:**
```yaml
actions:
  teleport:
    who: <player_to_teleport>
    toPlayer: <destination_player>
```

### Big Text

The `big_text` action displays a large title and subtitle message on the player's screen.

```yaml
actions:
  big_text:
    title: "This is the main title"
    subtitle: "This is the smaller text below"
```

### Small Text

The `small_text` action displays a message in the player's action bar. It takes a single string.

```yaml
actions:
  small_text: "This message will appear in the action bar."
```
