These are the most frequently asked questions regarding the Say package.

### Can I send messages in another channel than the one where I typed the command?

Yes, by giving the channel as the first argument, like that:

- `[p]say #my-channel Hello!`
- `[p]say my-channel Hello!`

You can also use the command in DM. It is recommended to give the channel ID as argument, since there may be many channels that has the same name in the bot servers.

- `[p]say 363031186504941578 Hello!`

Get the ID by enabling the developer mode (User settings -> Appearance), then by right-clicking on the channel.

### Can I make the bot upload links?

Yes, just attach a file to your message, it will be reposted with the same content. You can also add or not a comment.

### Can I make the bot delete my message?

Yes, there's a command called `[p]sayd` (for say delete) that will delete your message before posting.

### My bot is slow to delete messages

You should use the `[p]interact` command, that let you tell what the bot should say in DM, so users won't see you typing.

### I am not allowed to use the command

The command is only available for server owners and bot owner by default. You can modify this by using the core permissions cog.

## Your question is not in the list or you got an unexpected issue?

You should join the [Discord server](https://discord.gg/WsTGeQM) or [post an issue](https://github.com/retke/Laggrons-Dumb-Cogs/issues/new) on the repo.