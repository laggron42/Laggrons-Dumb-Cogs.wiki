This cog creates an autorole system for your server. The roles given depends on the invite the new member used. Here are all of the commands available for now:

## roleset

**Synopsis:** 

`!roleset`

**Description:** 

Main command used for setting up the cog.

## roleset add

**Synopsis:**

`!roleset add <invite> <role>`

**Description:**

Create a new link between the invite and the role. The autorole system will give the role to the new member **only if he joined using that invite**. You can add more roles to the link by typing the command with the same invite and the role to add.

**Arguments:**

`<invite>` The invite that will be linked to the autorole system. Can be the URL (https://discord.gg/example) or the code (example). If you specify `main` instead of an invite, the roles will be linked to the default autorole (unknown invite used).

`<role>` The role to link to the invite. More roles can be added by typing the command again. **Give the exact role name or ID to make it work**.

If the help message shows, that means that one of the needed arguments is wrong (verify the invite and the role name).

## roleset remove

**Synopsis:**

`!roleset remove <invite> [role]`

**Description:**

Remove one role from the invite links, or the invite itself from the autorole system if no role is provided.

**Arguments:**

`<invite>` The invite that will be edited. You can specify `main` to edit the default autorole.

`[role]` The role to remove from the invite links. If not provided, the invite link will be removed from the autorole system.

## roleset list

**Synopsis:**

`!roleset list`

**Description:**

Show all invites linked to the autorole system, with its roles.