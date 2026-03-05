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

### General Actions

These actions cover basic interactions like sending messages, executing commands, and logging information.

#### Message

The `message` action sends a message directly to the player who executed the command. It takes a list of strings, where each string is a new line.

```yaml
actions:
  message:
    - "This is the first line."
    - "&aThis is the second line, in green."
```

#### Broadcast

The `broadcast` action sends a message to every player on the server. It also takes a list of strings.

```yaml
actions:
  broadcast:
    - "&eA server-wide announcement!"
    - "&6Everyone can see this."
```

#### Console

The `console` action executes a command as if it were typed into the server console. It takes a list of commands to execute.

```yaml
actions:
  console:
    - "say A command from the console!"
    - "gamemode survival {sender}"
```

#### Player

The `player` action forces the player who ran the command to execute a command or send a chat message. If the string starts with a `/`, it's a command; otherwise, it's a chat message.

```yaml
actions:
  player:
    - "/spawn"
    - "I love this server!"
```

#### Sound

The `sound` action plays a sound for the player. You can find a list of valid sound names on the [Minecraft Wiki](https://minecraft.gamepedia.com/Sounds.json).

```yaml
actions:
  sound:
    - "ENTITY_PLAYER_LEVELUP"
    - "BLOCK_NOTE_BLOCK_PLING"
```

#### Big Text

The `big_text` action displays a large title and subtitle message on the player's screen.

```yaml
actions:
  big_text:
    title: "This is the main title"
    subtitle: "This is the smaller text below"
```

#### Small Text

The `small_text` action displays a message in the player's action bar. It takes a single string.

```yaml
actions:
  small_text: "This message will appear in the action bar."
```

#### Log (Added in Version 1.2)

The `log` action logs a message to the console. This is useful for debugging.

```yaml
actions:
  log: "Player {sender} used the command."
```

### Player Manipulation Actions

These actions directly affect players, such as changing their location, health, or inventory.

#### Teleport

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

#### Potion Effect (Added in Version 1.2)

The `potion_effect` action gives a player a potion effect.

*   **Parameters:**
    *   `player`: (Required) The name of the player to apply the effect to.
    *   `effect`: (Required) The name of the potion effect (e.g., `SPEED`, `JUMP`).
    *   `duration`: (Required) The duration of the effect in seconds.
    *   `amplifier`: (Required) The amplifier level of the effect (0 for level 1, 1 for level 2, etc.).

```yaml
actions:
  potion_effect:
    player: "{sender}"
    effect: "SPEED"
    duration: 60
    amplifier: 1
```

#### Gamemode (Added in Version 1.2)

The `gamemode` action changes a player's gamemode.

*   **Parameters:**
    *   `player`: (Required) The name of the player whose gamemode will be changed.
    *   `gamemode`: (Required) The target gamemode (e.g., `CREATIVE`, `SURVIVAL`, `ADVENTURE`, `SPECTATOR`).

```yaml
actions:
  gamemode:
    player: "{sender}"
    gamemode: "CREATIVE"
```

#### Set Health (Added in Version 1.2)

The `set_health` action sets a player's health to a specific value.

*   **Parameters:**
    *   `player`: (Required) The name of the player whose health will be set.
    *   `health`: (Required) The health value to set (e.g., 20 for full health).

```yaml
actions:
  set_health:
    player: "{sender}"
    health: 20
```

#### Give Item (Added in Version 1.2)

The `give_item` action gives a player an item.

*   **Parameters:**
    *   `player`: (Required) The name of the player to give the item to.
    *   `material`: (Required) The material name of the item (e.g., `DIAMOND`, `STONE`).
    *   `amount`: (Required) The quantity of the item.

```yaml
actions:
  give_item:
    player: "{sender}"
    material: "DIAMOND"
    amount: 1
```

#### Take Item (Added in Version 1.2)

The `take_item` action takes an item from a player's inventory.

*   **Parameters:**
    *   `player`: (Required) The name of the player to take the item from.
    *   `material`: (Required) The material name of the item.
    *   `amount`: (Required) The quantity of the item to take.

```yaml
actions:
  take_item:
    player: "{sender}"
    material: "DIAMOND"
    amount: 1
```

#### Give XP (Added in Version 1.2)

The `give_xp` action gives experience points to a player.

*   **Parameters:**
    *   `player`: (Required) The name of the player to give XP to.
    *   `amount`: (Required) The amount of experience points to give.

```yaml
actions:
  give_xp:
    player: "{sender}"
    amount: 100
```

#### Take XP (Added in Version 1.2)

The `take_xp` action takes experience points from a player.

*   **Parameters:**
    *   `player`: (Required) The name of the player to take XP from.
    *   `amount`: (Required) The amount of experience points to take.

```yaml
actions:
  take_xp:
    player: "{sender}"
    amount: 50
```

### Economy Actions

These actions interact with a Vault-compatible economy plugin.

#### Deposit (Added in Version 1.2)

The `deposit` action deposits money into a player's account (requires Vault).

*   **Parameters:**
    *   `player`: (Required) The name of the player to deposit money to.
    *   `amount`: (Required) The amount of money to deposit.

```yaml
actions:
  deposit:
    player: "{sender}"
    amount: 100
```

#### Withdraw (Added in Version 1.2)

The `withdraw` action withdraws money from a player's account (requires Vault).

*   **Parameters:**
    *   `player`: (Required) The name of the player to withdraw money from.
    *   `amount`: (Required) The amount of money to withdraw.

```yaml
actions:
  withdraw:
    player: "{sender}"
    amount: 100
```

### Logic & Control Flow Actions

These actions allow for conditional execution and control the flow of actions.

#### Cancel (Added in Version 1.2)

The `cancel` action stops the execution of further actions. You can optionally provide a message that will be sent to the sender.

```yaml
actions:
  cancel: "You do not have permission to do this."
```

#### If (Added in Version 1.2)

The `if` action allows for conditional execution of actions based on a boolean condition.

*   **Parameters:**
    *   `condition`: (Required) A placeholder-processed string that evaluates to `true` or `false`.
    *   `then`: (Optional) Actions to execute if the condition is `true`.
    *   `else`: (Optional) Actions to execute if the condition is `false`.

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

#### Switch (Added in Version 1.2)

The `switch` action allows for executing different sets of actions based on the value of an input.

*   **Parameters:**
    *   `on`: (Required) The value to evaluate (often a placeholder).
    *   `cases`: (Required) A map where keys are possible values of `on`, and values are the actions to execute for that case. A `default` key can be used for any unmatched values.

```yaml
actions:
  switch:
    on: "[choice]" # Assuming '[choice]' is a placeholder set by a 'get' action or argument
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

### Data & File Management Actions (Premium Version Only)

These actions allow you to interact with data stored in configuration files.

#### Get (Added in Version 1.2)

The `get` action is a special action used to create temporary placeholders. It evaluates the `from` value and stores the result in a new placeholder.

All `get` actions are processed before any other actions, so you can use the created placeholders in subsequent actions within the same block.

*   **Parameters:**
    *   `from`: (Required) The value to be stored. This can be a simple string or include other placeholders.
    *   `as`: (Required) The name for the new temporary placeholder. **This name must be enclosed in square brackets**, like `[my_variable]`.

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

#### Save (Added in Version 1.2)

The `save` action saves a value to a specified path within a configuration file.

*   **Parameters:**
    *   `file`: (Required) The name of the configuration file (e.g., `data.yml`).
    *   `path`: (Required) The path within the file where the value will be saved (e.g., `players.{sender}.home`).
    *   `value`: (Required) The value to save.

```yaml
actions:
  save:
    file: "playerdata.yml"
    path: "players.{sender}.last_location"
    value: "{sender_world},{sender_x},{sender_y},{sender_z}"
```

#### Delete (Added in Version 1.2)

The `delete` action removes a value or a section from a configuration file.

*   **Parameters:**
    *   `file`: (Required) The name of the configuration file.
    *   `path`: (Required) The path within the file to delete.

```yaml
actions:
  delete:
    file: "playerdata.yml"
    path: "players.{sender}.last_location"
```

#### List Get (Added in Version 1.2)

The `list_get` action retrieves an item from a list or a key from a configuration section at a specific index and stores it as a temporary placeholder.

*   **Parameters:**
    *   `file`: (Required) The name of the configuration file.
    *   `path`: (Required) The path to the list or configuration section within the file.
    *   `index`: (Required) The 0-based index of the item to retrieve.
    *   `as`: (Required) The name for the new temporary placeholder (e.g., `[list_item]`).

```yaml
actions:
  - list_get:
      file: "mylist.yml"
      path: "my_items"
      index: 0
      as: "[first_item]"
  - message:
      - "The first item is: [first_item]"
```

#### List Add (Added in Version 1.2)

The `list_add` action adds a value to a list within a configuration file. If the path does not contain a list, a new list will be created.

*   **Parameters:**
    *   `file`: (Required) The name of the configuration file.
    *   `path`: (Required) The path to the list within the file.
    *   `value`: (Required) The value to add to the list.

```yaml
actions:
  list_add:
    file: "playerdata.yml"
    path: "players.{sender}.visited_worlds"
    value: "{sender_world}"
```

#### List Remove (Added in Version 1.2)

The `list_remove` action removes a specific value from a list within a configuration file.

*   **Parameters:**
    *   `file`: (Required) The name of the configuration file.
    *   `path`: (Required) The path to the list within the file.
    *   `value`: (Required) The value to remove from the list.

```yaml
actions:
  list_remove:
    file: "playerdata.yml"
    path: "players.{sender}.visited_worlds"
    value: "world_the_end"
```

#### List Foreach (Added in Version 1.2)

The `list_foreach` action iterates over a list (either from a file or directly provided) and executes a set of actions for each item. Each item is temporarily stored in a placeholder.

*   **Parameters:**
    *   `file`: (Optional) The name of the configuration file if the list is stored in a file.
    *   `path`: (Optional) The path to the list within the file.
    *   `list`: (Optional) A direct list of values to iterate over. Use either `(file, path)` or `list`.
    *   `as`: (Required) The name for the temporary placeholder that will hold the current item during iteration (e.g., `[current_item]`).
    *   `actions`: (Required) The actions to execute for each item in the list.

```yaml
actions:
  list_foreach:
    file: "playerdata.yml"
    path: "players.{sender}.friends"
    as: "[friend_name]"
    actions:
      - message:
          - "Hello, [friend_name]!"
      - console:
          - "tell [friend_name] You are my friend!"
```

### Function Actions

These actions allow you to call predefined functions.

#### Function (Added in Version 1.2)

The `function` action executes a predefined function from `functions.yml`. This allows for reusable blocks of actions.

*   **Parameters:**
    *   (Required) The name of the function to execute.

```yaml
actions:
  function: "my_function"
```
