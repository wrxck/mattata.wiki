Want to write your own plugins? Check this out!

***

# API Bindings

`mattata.sendMessage(chat_id, text, parse_mode, disable_web_page_preview, disable_notification, reply_to_message_id, reply_markup)`
* **chat_id** - _String or integer_ - Chat ID to send the message to
* **text** - _String_ - Text to send
* **parse_mode** - _String_ - Either 'Markdown' or 'HTML'
* **disable_web_page_preview** - _Boolean_ - Toggles if it should preview links if available
* **disable_notification** - _Boolean_ - Sends the message silently
* **reply_to_message_id** - _integer_ - Message ID to reply to
* **reply_markup** - _Array_ - Custom Keyboard


***

# Configuration Setup


	**botToken** - _String_ - This is the bottoken you received from @BotFather
        **admins** - _Array_ - This array contains a list of integers with all admins, which will have full control over your bot
        **language** - _String_ - two character locale, default language
        **adminGroup** - _Integer_ - This is the Group/Channel/UserID where the errors are logged
        **commandPrefix** - _String_ - The symbool which prefixes the commands for the bot (default: '/')
        **fileDownloadLocation** - _String_ - The location to save all downloaded media to
        **processEdits** - _Boolean_ - This makes Mattata process messages again if they are edited
        **announceMigration** - _Boolean_ - Should Mattata announce migration information?
        **respondToMemes** - _Boolean_ - This setting determines whether your copy of Mattata will respond to certain memes
        **respondToLyrics** - _Boolean_ - This setting determines whether your copy of mattata will respond to certain lyrics
        **maximumCopypastaLength** - _Integer_ - This value determines the maximum amount of characters a message, used for /copypasta, can be
        **debugMode** - _Boolean_ - Sets the debug mode
        **plugins** - _Array_ - An array with all the plugins, the names represent the corresponding plugin file (/plugins/*.lua)
        **inlinePlugins** - _Array_ - An array with all the plugins with inline capabilities
        **administrationPlugins** - _Array_ - An array with all the plugins which are used for administration purposes
        **channelPlugins** - _Array_ - An array with all the plugins with channel capabilities
        **groups** - _Array_ - An array containing the default groups (Example: ['Groupname'] = 'https://telegram.me/joinchat/Link')
        **redis** - _Array_ - An array with all the redis settings, don't change unless you know what you are doing
        **keys** - _Array_ - An array containing all the api-keys
        **joinChatMessages** - _Array_ - An array containing all the welcome messages Mattata sends you upon joining a group
        **leftChatMessages** - _Array_ - An array containing all the leaving messages Mattata sends you upon leaving a group
        **errors** - _Array_ - Messages which provide a better way to understand the error
        **dice** - _Array_ - Settings for the dice (dice.lua) plugin
        **bing** - _Array_ - Settings for the bing (bing.lua) plugin
	**remind** - _Array_ - Settings for the remind (remind.lua) plugin
        **eightball** - _Array_ - Settings for the 8ball (8ball.lua) plugin
	**faces** - _Array_ - Default reactions for default triggers

