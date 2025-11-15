# Actions

Actions are the heart of your custom commands. They are what make your commands do things, from sending messages to teleporting players.

## Structure

Actions are defined under an `actions` block. This block can be at the top level of your command file (for commands with no arguments) or nested within an argument.

```yaml
actions:
  <action_type>: <value>
```

or

```yaml
actions:
  <action_type>:
    - <value>
    - <value>
```

## Action Types

The CustomCommands plugin supports a variety of action types, each with its own configuration options.

*   [**Message**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Message): Sends a message to the player who ran the command.
*   [**Broadcast**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Broadcast): Broadcasts a message to the entire server.
*   [**Console**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Console): Executes a command as the console.
*   [**Player**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Player): Makes the player run a command.
*   [**Sound**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Sound): Plays a sound for the player.
*   [**Teleport**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Teleport): Teleports a player to a specific location.
*   [**Big Text**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Big-Text): Displays a large title message to the player.
*   [**Small Text**](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Action-Small-Text): Displays a message in the player's action bar.

Click on any of the action types above to see a detailed guide on how to configure it.
