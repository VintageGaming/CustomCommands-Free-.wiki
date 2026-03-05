# Placeholders

Placeholders are dynamic pieces of text that get replaced with real values when a command is executed. They are essential for creating commands that are responsive and intelligent.

There are three main types of placeholders in CustomCommands: Dynamic, Static, and Conditional.

---

## Dynamic Placeholders

Dynamic placeholders are created on-the-fly based on user input or the results of certain actions.

### Argument Placeholders

These are created when you define a placeholder in your command's `arguments` block. The name you give the placeholder (e.g., `[player]`) becomes the placeholder's name.

*   **Syntax:** `[placeholder_name]`
*   **Example:** In a `/kick [player]` command, `[player]` is an argument placeholder that captures the name of the player to kick.

```yaml
arguments:
  '[player_to_kick]':
    type: 'online_player'
    actions:
      - console: "kick [player_to_kick] You have been kicked."
```

### Action Placeholders

These are created by specific actions, most notably the `get` action. They allow you to store a value and reuse it in later actions within the same action block.

*   **Syntax:** `[placeholder_name]`
*   **Example:**
    ```yaml
    actions:
      - get:
          from: "{sender_world}"
          as: "[current_world]"
      - message:
          - "You are currently in the [current_world] world."
    ```

---

## Static Placeholders

Static placeholders provide information about the server, the command sender, or other players. They use curly braces `{}`.

### Sender Placeholders

These provide information about the player or console who executed the command.

*   `{sender}`: The name of the command sender.
*   `{sender_health}`: The current health of the sender.
*   `{sender_world}`: The name of the world the sender is in.
*   `{sender_x}`, `{sender_y}`, `{sender_z}`: The coordinates of the sender.
*   `{sender_uuid}`: The unique ID of the sender.

### Player-Specific Placeholders

These provide information about a specific player.

*   `{getPlayerMoney:<player_name>}`: The player's Vault balance.
*   `{getPlayerWorld:<player_name>}`: The name of the world the player is in.
*   `{getPlayerX:<player_name>}`, `{getPlayerY:<player_name>}`, `{getPlayerZ:<player_name>}`: The coordinates of the player.
*   `{getPlayerHealth:<player_name>}`: The current health of the player.
*   `{getPlayerUuid:<player_name>}`: The unique ID of the player.

### Utility & Data Placeholders

These placeholders allow you to generate random numbers or retrieve data from your configuration files.

*   `{random:<min>:<max>}`: Generates a random integer between the specified min and max values (inclusive).
    *   **Example:** `{random:1:100}`
*   `{load:<file>:<path>}`: (Premium Version Only) Loads a value from a specific path in a configuration file.
    *   **Example:** `{load:playerdata.yml:players.{sender}.home}`

---

## Conditional Placeholders

Conditional placeholders are special placeholders that always return either `true` or `false`. They are designed to be used with the `if` action to control the flow of your command.

### Player Checks

*   `{has_permission:<player>:<permission>}`: Checks if a player has a specific permission node.
*   `{is_world:<player>:<world_name>}`: Checks if a player is in a specific world.
*   `{has_item:<player>:<item_name>:<amount>}`: Checks if a player has a certain amount of an item in their inventory.
*   `{is_online:<player>}`: Checks if a player is currently online.
*   `{in_group:<player>:<group>}`: Checks if a player is in a specific permission group (requires a supported permissions plugin).
*   `{has_money:<player>:<amount>}`: Checks if a player has at least a certain amount of money (requires Vault).

### Data & List Checks (Premium Version Only)

*   `{contains:<file>:<path>:<value>}`: Checks if a list in a file contains a specific value.
*   `{contains:<list_placeholder>:<value>}`: Checks if a list provided by a placeholder contains a specific value.
*   `{is_list_empty:<file>:<path>}`: Checks if a list in a file is empty.
*   `{is_list_empty:<list_placeholder>}`: Checks if a list provided by a placeholder is empty.

*   **Example:**
    ```yaml
    actions:
      - if:
          condition: "{has_permission:{sender}:my.special.permission}"
          then:
            - message:
                - "You have the special permission!"
          else:
            - message:
                - "You are missing the required permission."
    ```
