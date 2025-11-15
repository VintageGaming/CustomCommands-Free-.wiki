# Delayed Actions

The `delay` block allows you to execute actions after a specified amount of time. This is useful for creating commands with a warm-up period or for creating more complex, multi-stage commands.

## Structure

The `delay` block can be placed at the top level of your command file or nested within an argument. It contains two main keys:

*   `length`: The duration of the delay.
*   `per_second-actions`: A block of actions to be executed every second during the delay.

```yaml
delay:
  length: "5 seconds"
  per_second-actions:
    small_text: "&aTeleporting in {seconds_remaining}..."
actions:
  teleport:
    # ... teleport configuration ...
```

### Keys

*   `length`: The duration of the delay, formatted as `<amount> <unit>`.
*   `per_second-actions`: An optional block of actions that will run every second until the delay is over. This is a great place to use the `{seconds_remaining}` placeholder.

## How It Works

When a command with a `delay` block is executed, the plugin will first run the `per_second-actions` every second for the duration of the `length`. Once the delay is complete, the main `actions` block will be executed.

### Example

Here is an example of a `/home` command with a 3-second delay:

```yaml
delay:
  length: "3 seconds"
  per_second-actions:
    small_text: "&7Teleporting to your home in &c{seconds_remaining}&7 seconds..."
    sound: "BLOCK_NOTE_BLOCK_PLING"
actions:
  console:
    - "home {sender}"
  message:
    - "&aYou have been teleported to your home."
```

When a player runs this command, they will see a countdown in their action bar for 3 seconds, with a "pling" sound each second. After the 3 seconds are up, they will be teleported to their home and receive a confirmation message.
