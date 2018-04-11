`!` will be considered as your prefix.

# Say cog guide

This cog will allow you to make your bot send messages where you want. Here are all of the commands available for now:

## say

**Synopsis:** 

`!say [#channel] <text>`

**Description:** 

Make your bot send `text` in the mentioned channel. If no channel is given, the message will be sent in the current channel. You can also link files, they will be uploaded too.

**Arguments:**

`[#channel=ctx.channel]` The channel where you want to send your message. If not specified, will be equal to the context channel.

`text` The text you want to send as the bot.

## sayd

**Synopsis:**

`![sayd|sd] [#channel] <text>`

**Description:**

Same as above command, except it will delete your message that triggered the command.
`Manage messages` permission is needed for that.

**Arguments:**

`[#channel=ctx.channel]` The channel where you want to send your message. If not specified, will be equal to the context channel.

`text` The text you want to send as the bot.

## interact

**Synopsis:**

`!interact [#channel]`

**Description:**

Speak as the bot in a channel through DM. He will send any message from the channel and what you send him in DM will be sent in the channel. Useful if your bot is slow to delete your message using `!sayd`.

**Arguments:**

`[#channel]` The channel where the interaction starts. Can be global and not server-wide if used in DM. You may use the ID to make sure it will get send in the good channel.