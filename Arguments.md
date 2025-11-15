# Arguments

Arguments are the building blocks of your commands. They allow you to create complex sub-commands and capture user input.

## Structure

Arguments are defined under the `arguments` block in your command's `.yml` file. Each key within this block represents a new argument or sub-command.

```yaml
arguments:
  add:
    # Configuration for the 'add' argument
  remove:
    # Configuration for the 'remove' argument
```

## Argument Types

There are two main types of arguments:

*   **Static Arguments:** These are fixed sub-commands, like `add` or `remove`. They must be typed exactly as they are defined.
*   **Dynamic Arguments (Placeholders):** These capture user input and store it as a placeholder. They are defined by wrapping the placeholder name in square brackets, like `[player]`.

### Placeholder Configuration

When you define a placeholder argument, you can also specify a `type` and a `type-error` message.

*   `type`: The type of input to expect. This is used for validation.
    *   **Valid Types:** `online_player`, `player`, `integer`, `double`, `world`, `text`
*   `type-error`: The message to send if the user's input does not match the specified type.

### Example

Here is an example of a command that uses both static and placeholder arguments:

```yaml
arguments:
  give:
    arguments:
      '[player]':
        type: online_player
        type-error: "&cPlayer not found!"
        arguments:
          '[item]':
            type: text
            actions:
              console:
              - "give {[player]} {[item]} 1"
```

In this example:
*   `/mycommand give` is a valid command.
*   `/mycommand give Notch` would capture "Notch" as the `[player]` placeholder.
*   `/mycommand give Notch diamond` would execute the `give` command from the console.

## Argument-Specific Options

Each argument can have its own set of options, just like a top-level command:

*   `permission`: A permission required to use this specific argument.
*   `permission-message`: A custom message for when a player lacks the argument's permission.
*   `actions`: Actions to execute when this argument is the last one entered.
*   `delay`: A delay to execute before the argument's actions.
*   `arguments`: A nested block for further sub-arguments.
