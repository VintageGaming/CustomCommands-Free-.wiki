# Action: Message

The `message` action sends a message directly to the player who executed the command.

## Structure

The `message` action takes a list of strings as its value. Each string in the list will be sent as a separate line to the player.

```yaml
actions:
  message:
    - "This is the first line."
    - "&aThis is the second line, in green."
    - "You can use color codes!"
```

## Placeholders

You can use any of the globally available placeholders, as well as any custom placeholders you've defined in your command's arguments.

### Example

```yaml
arguments:
  welcome:
    arguments:
      '[player]':
        type: online_player
        actions:
          message:
            - "&6Welcome to the server, [player]!"
            - "&7Brought to you by {sender}."
```

In this example, running `/mycommand welcome Notch` would send the following message to the player who ran the command:

> Welcome to the server, Notch!
> Brought to you by [YourUsername].
