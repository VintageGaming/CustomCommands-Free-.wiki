# Command Configuration

Each command's `.yml` file contains a variety of configuration options that allow you to customize its behavior. This page details all the top-level settings available for a command.

## Top-Level Options

These options are placed at the root of your command's `.yml` file.

*   `aliases`: A list of alternative names for the command.
    *   **Type:** `List<String>`
    *   **Example:** `aliases: [mycmd, mc]`
*   `permission`: The permission node required to use the command.
    *   **Type:** `String`
    *   **Example:** `permission: myplugin.mycommand`
*   `permission-message`: The message sent to the player if they lack the required permission.
    *   **Type:** `String`
    *   **Example:** `permission-message: "&cYou do not have permission to use this command."`
*   `usage-message`: The message sent to the player if they use the command incorrectly.
    *   **Type:** `String`
    *   **Example:** `usage-message: "&cUsage: /mycommand <player>"`
*   `cost`: The amount of money to charge the player for using the command (requires Vault).
    *   **Type:** `Double`
    *   **Example:** `cost: 100.0`
*   `cooldown`: The amount of time a player must wait before using the command again.
    *   **Type:** `String`
    *   **Format:** `<amount> <unit>` (e.g., `15 seconds`, `1 minute`, `2 hours`)
    *   **Example:** `cooldown: "30 seconds"`
*   `actions`: A block of actions to be executed when the command is run with no arguments. See the [Actions](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Actions) page for more details.
*   `arguments`: A block that defines the command's sub-commands and arguments. See the [Arguments](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Arguments) page for more details.
*   `delay`: A block that defines a delay to be executed before the root actions. See the [Delayed Actions](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Delayed-Actions) page for more details.

### Example

Here is an example of a command that uses all of these options:

```yaml
aliases: [greet, welcome]
permission: myplugin.hello
permission-message: "&cYou can't do that!"
usage-message: "&cUsage: /hello"
cost: 10.0
cooldown: "10 seconds"
actions:
  message:
  - "&aHello there, {sender}!"
```
