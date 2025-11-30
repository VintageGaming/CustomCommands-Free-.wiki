# Actions

Actions are the heart of your custom commands. They are what make your commands do things, from sending messages to teleporting players.

## Structure

Actions are defined under an `actions` block. This block can be at the top level of your command file (for commands with no arguments) or nested within an argument.

Actions can be structured in two ways: as a map or as a list.

### Map Format

The map format is the standard way to define actions. However, you can only use each action type once in a map. The order of execution is not guaranteed.

```yaml
actions:
  message:
    - "Welcome!"
    - "This is a multi-line message."
  sound:
    - "ENTITY_PLAYER_LEVELUP"
  small_text: "This appears in the action bar."
```

### List Format (Added in Version 1.2)

The list format allows you to execute the same action multiple times and control the order of execution. Each item in the list is a separate action map.

```yaml
actions:
  - message:
      - "First, this message is sent."
  - sound:
      - "ENTITY_PLAYER_LEVELUP"
  - sound:
      - "BLOCK_NOTE_BLOCK_PLING"
  - message:
      - "Then, this second message is sent."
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

The `teleport` action moves a player to a new location. It has two primary modes of operation: teleporting to specific coordinates or teleporting to another player.

The `who` parameter is **required** for both modes and specifies the name of the player to be teleported.

**Teleport to Coordinates**

This mode teleports a player to a precise location in a world.

*   **Parameters:**
    *   `who`: (Required) The name of the player to teleport.
    *   `world`: (Optional) The name of the world. Defaults to the player's current world.
    *   `x`: (Required) The X coordinate.
    *   `y`: (Required) The Y coordinate.
    *   `z`: (Required) The Z coordinate.

*   **Example:**
    ```yaml
    actions:
      teleport:
        who: "{sender}"
        world: "world_nether"
        x: 100
        y: 64
        z: -250
    ```

**Teleport to Another Player**

This mode teleports a player to another player's current location.

*   **Parameters:**
    *   `who`: (Required) The name of the player to teleport.
    *   `toPlayer`: (Required) The name of the destination player.

*   **Example:**
    ```yaml
    actions:
      teleport:
        who: "{sender}"
        toPlayer: "Notch"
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

### Cancel (Added in Version 1.2)

The `cancel` action stops the execution of further actions.

```yaml
actions:
  cancel: "You do not have permission to do this."
```

### If (Added in Version 1.2)

The `if` action allows for conditional execution of actions.

```yaml
actions:
  if:
    condition: "{sender_has_permission:my.permission}"
    then:
      - message:
          - "You have permission!"
    else:
      - message:
          - "You do not have permission."
```

### Switch (Added in Version 1.2)

The `switch` action allows for executing different sets of actions based on the value of a placeholder.

```yaml
actions:
  switch:
    input: "[choice]"
    cases:
      "one":
        - message:
            - "You chose one."
      "two":
        - message:
            - "You chose two."
      default:
        - message:
            - "You chose something else."
```

### Get (Added in Version 1.2)

The `get` action is a special action used to create temporary placeholders. It evaluates the `from` value and stores the result in a new placeholder.

All `get` actions are processed before any other actions, so you can use the created placeholders in subsequent actions within the same block.

*   **Parameters:**
    *   `from`: The value to be stored. This can be a simple string or include other placeholders.
    *   `as`: The name for the new temporary placeholder. **This name must be enclosed in square brackets**, like `[my_variable]`.

*   **Example:**
    When you use the placeholder in other actions, you must call it **exactly as it was defined**, including the square brackets.
    ```yaml
    actions:
      - get:
          from: "The player {sender} is in world {player_world}."
          as: "[player_status]"
      - log: "Status: [player_status]"
      - message:
          - "Your status has been logged: [player_status]"
    ```

### Potion Effect (Added in Version 1.2)

The `potion_effect` action gives a player a potion effect.

```yaml
actions:
  potion_effect:
    player: "{sender}"
    effect: "SPEED"
    duration: 60
    amplifier: 1
```

### Gamemode (Added in Version 1.2)

The `gamemode` action changes a player's gamemode.

```yaml
actions:
  gamemode:
    player: "{sender}"
    gamemode: "CREATIVE"
```

### Give Item (Added in Version 1.2)

The `give_item` action gives a player an item.

```yaml
actions:
  give_item:
    player: "{sender}"
    material: "DIAMOND"
    amount: 1
```

### Take Item (Added in Version 1.2)

The `take_item` action takes an item from a player's inventory.

```yaml
actions:
  take_item:
    player: "{sender}"
    material: "DIAMOND"
    amount: 1
```

### Deposit (Added in Version 1.2)

The `deposit` action deposits money into a player's account (requires Vault).

```yaml
actions:
  deposit:
    player: "{sender}"
    amount: 100
```

### Withdraw (Added in Version 1.2)

The `withdraw` action withdraws money from a player's account (requires Vault).

```yaml
actions:
  withdraw:
    player: "{sender}"
    amount: 100
```

### Log (Added in Version 1.2)

The `log` action logs a message to the console.

```yaml
actions:
  log: "Player {sender} used the command."
```

### Function (Added in Version 1.2)

The `function` action executes a predefined function from `functions.yml`.

```yaml
actions:
  function: "my_function"
```
