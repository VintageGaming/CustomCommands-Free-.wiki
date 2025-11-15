# Getting Started

Creating a new custom command is a simple process. This guide will walk you through the initial steps and explain the basic file structure.

## Creating a New Command

To create a new command, you have two options:

1.  **In-Game Command:** Use the `/customcommands gui` command to open the main editor. From there, you can create, edit, and delete commands through an intuitive interface.
2.  **Manual File Creation:** Navigate to the `plugins/CustomCommands/commands/` directory and create a new `.yml` file. The name of the file will be the name of your command. For example, `mycommand.yml` will create the `/mycommand` command.

## File Structure

All command configuration files are located in the `plugins/CustomCommands/commands/` directory. Each `.yml` file represents a single command and contains all of its configuration options, including aliases, permissions, arguments, and actions.

### Example

Here's a very basic example of a command that sends a message to the player:

```yaml
actions:
  message:
  - '&aHello, {sender}!'
```

This command, if saved as `hello.yml`, would create the `/hello` command. When a player runs it, they will receive the message "Hello, [player's name]!".

For more detailed information on configuring your commands, please see the [Command Configuration](https://github.com/VintageGaming/CustomCommands-Free-/wiki/Command-Configuration) page.
