# Configuring mattata

mattata's configurable settings are stored in `configuration.lua`. Here you will find any variables necessary for mattata to work as expected, such as API keys, custom error messages, and enabled plugins.

This section includes an exhaustive list of possible configuration values for mattata and its plugins.

### mattata's configuration values

| Name             | Default | Description                                            |
|:-----------------|:--------|:-------------------------------------------------------|
| `bot_api_key`    | nil     | Telegram bot API token.                                |
| `owner_id`       | nil     | Telegram ID of the bot owner.                          |
| `admin_group`    | nil     | Telegram ID of the recipient group for error messages. |
| `command_prefix` | `"/"`   | Character (or string) to be used for bot commands.     |
| `language`       | `"en"`  | Two-letter ISO 639-1 language code.                    |

#### Error messages
These are the generic error messages used by most plugins. These belong in a table named `errors`.

| Name         | Default                                                                                              |
|:-------------|:-----------------------------------------------------------------------------------------------------|
| `generic`    | `'WELP. I'm afraid an error has occured!'`                                                           |
| `connection` | `'I\'m sorry, but there was an error whilst I was processing your request, please try again later.'` |
| `results`    | `'I'm sorry, but I couldn't find any results for that.'`                                             |
| `argument`   | `'I'm sorry, but the arguments you gave were either invalid or non-existent. Please try again.'`     |
| `syntax`     | `'Syntax error. Please try again.'`                                                                  |

#### Plugins table
This table is an array of the names of enabled plugins. To enable a plugin, add its name to the list.

### Control plugins
Some plugins are designed to be used by the bot's owner. Here are some examples, how they're used, and what they do.

| Plugin          | Command    | Function                                           |
|:----------------|:-----------|:---------------------------------------------------|
| `control.lua`   | /reboot    | Reloads all plugins and configuration.             |
|                 | /shutdown  | Shuts down the bot after saving the database.      |
|                 | /script    | Runs a list a bot commands, separated by newlines. |
| `lua.lua`       | /lua       | Executes Lua commands in the bot's environment.    |