## How to read cog guides

`!` is considered as your prefix. Replace it with your own.

`<argument>` means that the argument is **needed** for the command which won't work without it.

`[argument]` means that the argument is optional. It can be specified or not.

`[argument=x]` means that, if the argument isn't specified, it will be equal to `x`. 
Example: `[channel=ctx.channel]` means that, if the channel is not specified, it will be equal to the context channel (where you typed the command).

## How to read API references

Please read carefully the guide on how to call the API first.

`Arguments` is what you need to pass to the function.

`Raises` is what can possibly error from your call. You can prevent it like this

```Py
try:
    api.function()
except cog.errors.AnException:
    print("Something happened!")
```

`Returns` is what you will get if the call was successful.