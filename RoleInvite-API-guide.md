If you need to interact with the RoleInvite cog through your cog, this is the easiest way to do so. 

## Call the API

This is needed to use RoleInvite's functions. First, call the RoleInvite cog.

```Py
cog = Client.get_cog('RoleInvite')
```
> Note: `Client` is usually defined as `self.bot` in Red-DiscordBot

Now check if you successfully got it. It should return something like this
```Py
<roleinvite.roleinvite.RoleInvite object at 0x1083aad30>
```
> **Warning:** If it returns `None`, that means that RoleInvite is not loaded/installed. Break the code at this point since you can't go further with that.

Now you can call the API.
```Py
api = cog.api
```

## API Reference

### add_invite(guild: discord.Guild, invite: discord.Invite, roles: list)

This is a coroutine. 

Add an invite link to the autorole system.
        
**Parameters:**
        
- `guild(discord.Guild)`   : The guild to get the invites from.
- `invite(discord.Invite)` : The invite to extend. Get it using `guild.invites()`.
- `roles(list)`            : A list of roles ID to add to the roles list.

**Raises:**

- `roleinvite.errors.CannotGetInvites`  : The bot doesn't have the permission to get the guild's invites.
- `roleinvite.errors.EmptyRolesList`    : The list of roles given is empty.
- `roleinvite.errors.WrongInviteObject` : Cannot get the number of uses due to the use of `Client.get_invite()`. Use `guild.invites()` instead.
- `roleinvite.errors.InviteNotFound`    : The invite given doesn't exist in the guild.

**Example:**

```Py
>>> await api.add_invite(ctx.guild, 'https://discord.gg/example', [987654321234567890, 123456789876543210])
# Add two roles to the invite links. Link the invite to the autorole system if it wasn't
```

### remove_invite(self, guild: discord.Guild, invite: str, roles: list = [])

This is a coroutine.

Remove a list of roles from the invite links.
        
**Parameters:**
        
- `guild(discord.Guild)`   : The guild to get the invites from.
- `invite(discord.Invite)` : The invite to remove roles from.
- `roles(list)`            : A list of roles ID to remove from the roles list. If it's empty, it will remove the invite from the autorole system.

**Raises:**

- `KeyError` : The invite given doesn't exist.

**Example:**

```Py
>>> await api.remove_invite(ctx.guild, 'https://discord.gg/example', [987654321234567890, 123456789876543210])
# Remove two roles from the invite links
>>> await api.remove_invite(ctx.guild, 'https://discord.gg/example')
# Remove the invite with all of its roles from the autorole system
```

### list_invites()

Return a list of the invites linked to the autorole system of the guild.
        
**Parameters:**

- `guild(discord.Guild)` : The guild to get the invites from.
        
**Returns:**
        
A `dict` of invites linked to any role on the guild.

Body:
```Json
{
    "https://discord.gg/abc" : {
        "roles" : [
            012345678987654321
        ],
        "uses" : 42
    }
}
```