# Action: Broadcast

The `broadcast` action sends a message to every player on the server.

## Structure

The `broadcast` action takes a list of strings as its value. Each string in the list will be sent as a separate line to all players.

```yaml
actions:
  broadcast:
    - "&eA server-wide announcement!"
    - "&6Everyone can see this."
```

## Placeholders

You can use any of the globally available placeholders, as well as any custom placeholders you've defined in your command's arguments.

### Example

```yaml
arguments:
  alert:
    arguments:
      '[message]':
        type: text
        actions:
          broadcast:
            - "&c[ALERT] &f{sender} says: [message]"
```

In this example, running `/mycommand alert The server is restarting!` would send the following message to everyone online:

> [ALERT] [YourUsername] says: The server is restarting!
