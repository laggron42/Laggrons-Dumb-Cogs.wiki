*indev*

This cog allow the bot owner to create a command directly from discord, without writing a whole new cog.

You will be asked to write a code snippet. Just write an async function with all your arguments **except self**, as you would have do in a normal cog. You also need to include the `commands` decorator, as usual. You can also add more decorators, like `checks` or `commands.cooldown`.

Group commands are not available for now. Config isn't available too.

Here are all of the commands available for now:

## instantcmd

**Synopsis:**

`![instacmd|instantcmd|instantcommand]`

**Description:**

Main command used for setting up the cog.

## instantcmd create

**Synopsis:**

`![instacmd|instantcmd|instantcommand] create`

**Description:**

Create a new command from a code snippet. You will be asked to post your code in a message. 

It works almost like normal cogs commands, except that **you do not need to pass `self`**. You will be able to use the bot object using `ctx.bot`. **You shall only include one function without anything else outside** (no values outside of the function).

**Example:**

![](https://github.com/retke/Laggrons-Dumb-Cogs/blob/master/.github/RESSOURCES/EXAMPLES/InstantCommands-example1.png)

## instantcmd delete

**Synopsis:**

`![instacmd|instantcmd|instantcommand] [delete|del|remove] <name>`

**Description:**

Remove a command from the Instant commands created.

**Arguments:**

`<name>`: The command to remove.

## instantcmd list

**Synopsis:**

`![instacmd|instantcmd\instantcommand] list`

**Description:**

List all Instant commands created on the bot.