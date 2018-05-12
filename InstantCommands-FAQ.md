These are the most frequently asked questions regarding the InstantCommands package.

## It's written in the help message that I can add a listener. How can I do so?

The following feature is not implemented yet. Please wait for future releases.

## My command was added but doesn't respond when invoked.

If a command is not invoked, this is most likely due to missing arguments. Please check that you only have the `ctx` argument and **no self argument**.

## Can I use Config in my command?

Nope, because there's no `self` argument in the commands. A future release may make Config compatible.

## How can limit a command for some users?

You can use the `redbot.core.checks` module, like in a normal cog. Just do the following:

```Py
@commands.command()
@checks.admin_or_permissions(administrator=True)
async def command(ctx):
    # your code
```

## The bot tells me I gave more than one function, which is false

The bot, when getting your function, register the defined values, execute your code, then get the new defined value. If there is more than one value, that means that you put two functions or some code outside of the function (value, import, ...)

## How can I import a module without problem?

Just import, but inside the function, like this:

```Py
@commands.command()
async def command(ctx):
    import os
    await ctx.send("Your path is " + os.path)
```