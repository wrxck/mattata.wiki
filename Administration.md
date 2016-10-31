As of mattata v3, mattata has had various administration functions implemented as part of an overhaul of updates. These administration functions make use of the (few) administration methods the Telegram API supports.

There are currently 3 main administration plugins you should know about.
* `kick.lua`
* `ban.lua`
* `unban.lua`

Kick and ban both use the same method (kickChatMember), however there is a difference - the kick plugin will automatically unban the targeted user afterwards. This is useful because people often refer to /kick as a 'soft ban'. As per expected, /ban will permanently remove the user from the group, also preventing them from returning (unless you unban them, of course).

Unban is pretty self-explanatory, and will unban the targeted user from the group, allowing them to return via an invite link.