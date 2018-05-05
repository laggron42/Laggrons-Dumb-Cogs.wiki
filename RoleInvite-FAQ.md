These are the most frequently asked questions regarding the RoleInvite package.

### Can I make it so the bot adds x roles if the invite used is unknown?

Yes, by using the 'main' value instead of using a discord invite when creating a new invite link.

### Can I make it so the bot always adds x roles, regardless of the invite used?

Yes, by using the 'default' value instead of using a discord invite when creating a new invite link.

### Can I make a custom welcome message for each invite link?

Not for now. I'm thinking about interacting with another package for that, but that'll require an API, which is rare with cog creators, and creating my own welcomer system is a lot of work.

### The bot suddenly stopped adding roles to the new members

The bot will automatically turn off the autorole system if he lose the `Manage sever` or the `Add roles` permission, which are absolutely necessary for the cog.

### Some roles are not added to the new members

This can happens if the role hierarchy is modified after the roles got linked. Remember that a bot/member can only add roles that are below him in the role hierarchy. If it still doesn't work, try to link the role again.

### An invite link was removed without any action

Invite links will be deleted if the invite doesn't exist anymore (manual delete or expiration).

### I lost all of my data on the guild

The bot will delete your server's data after a restart if he's not anymore on your server. Don't kick the bot and use the disable function instead.


## Your question is not in the list or you got an unexpected issue?

You should join the [Discord server](https://discord.gg/WsTGeQM) or [post an issue](https://github.com/retke/Laggrons-Dumb-Cogs/issues/new) on the repo.