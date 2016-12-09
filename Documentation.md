Want to write your own plugins? Check this out!

# API Bindings

`mattata.sendMessage(chat_id, text, parse_mode, disable_web_page_preview, disable_notification, reply_to_message_id, reply_markup)`
* **chat_id** - _String or integer_ - Chat ID to send the message to
* **text** - _String_ - Text to send
* **parse_mode** - _String_ - Either 'Markdown' or 'HTML'
* **disable_web_page_preview** - _Boolean_ - Toggles if it should preview links if available
* **disable_notification** - _Boolean_ - Sends the message silently
* **reply_to_message_id** - _integer_ - Message ID to reply to
* **reply_markup** - _Array_ - Custom Keyboard