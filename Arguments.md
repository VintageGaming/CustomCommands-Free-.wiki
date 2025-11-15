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

---

## Placeholders

Placeholders are a powerful tool for creating dynamic and interactive commands. They allow you to capture user input and use it in your actions.

### Dynamic Placeholders `[]`

As mentioned above, dynamic placeholders are defined in the `arguments` section of your command. They are created by wrapping a name in square brackets, like `[player]` or `[amount]`. These placeholders capture the value provided by the user in that position of the command.

### Static Placeholders `{}`

Static placeholders are system-defined values that are always available. The most common static placeholder is `{sender}`, which is always replaced with the name of the player who executed the command.

**Important:** You do not need to define `{sender}` as an argument. It is automatically available in all actions.

### Example of Both

Here is an example that uses both a dynamic and a static placeholder:

```yaml
arguments:
  message:
    arguments:
      '[target_player]':
        type: online_player
        actions:
          message:
            - "&eYou sent a message to [target_player]!"
          console:
            - "msg [target_player] Hello from {sender}!"
```

In this example:
*   `[target_player]` is a **dynamic placeholder** that captures the name of the player to message.
*   `{sender}` is a **static placeholder** that will be replaced with the name of the player who ran the command.

---

## Argument-Specific Options

Each argument can have its own set of options, just like a top-level command:

*   `permission`: A permission required to use this specific argument.
*   `permission-message`: A custom message for when a player lacks the argument's permission.
*   `actions`: Actions to execute when this argument is the last one entered.
*   `delay`: A delay to execute before the argument's actions.
*   `arguments`: A nested block for further sub-arguments.
