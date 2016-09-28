# Installing mattata

mattata uses Lua (5.3 is recommended, however it will work with 5.2) and the following Lua libraries: luasocket, luasec, multipart-post, dkjson, lpeg, redis, lua-utf8 and lua-serpent. It is recommended you install these with Luarocks. Luarocks can be installed on Ubuntu by using `sudo apt-get install luarocks`.

To get started, fork and/or clone the repository, and insert the following values into `configuration.lua`:

 - `bot_api_key` as your bot authentication token from the BotFather.
 - `owner_id` as your Telegram ID.
 - `admin_group` as the ID of the group you wish to log errors in.

If you decide you don;t want all of the plugins which mattata offers, you can disable them by removing the corresponding name(s) from the `plugins` table in `configuration.lua`.

When you are ready to start mattata, run the `launch.sh` script. This script will automatically restart the bot three seconds after being stopped.

To stop the bot, send "/shutdown" through Telegram. You can exit with Ctrl-C (or two Ctrl-C if using `launch.sh`), but this is not recommended as you risk losing data.

Please note that certain plugins, such as `messaging.lua`, will require privacy mode to be disabled, if you want it to be useable in any group it isn't an administrator. Additionally, some plugins may require or make use of various API keys and/or other configuration values not set by default. See [Configuration](#configuration) for details.