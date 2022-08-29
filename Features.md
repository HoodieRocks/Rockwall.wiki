Below is a list and demonstration of all of Rockwall's features

# Parties
> Parties act similarly to a group chat, where people can chat and invite others.

## Commands

These are the commands related to parties

### /party [help]
> Usage: `/party [help]`

This command opens the help page, which provides a list of all party commands

![rockwall_party_help](https://user-images.githubusercontent.com/62707056/187206279-ab4d72e6-43b8-4c41-b45b-cc41a5c60f02.gif)

### /party create
> Usage: `/party create <name> [normal|admin]`

This command creates a party, the default party is _normal_, but admin can be specified with the admin argument. This makes the party an Admin Party

![rockwall_create](https://user-images.githubusercontent.com/62707056/187205096-accb5519-695a-4663-bd84-f8684447e497.gif)

### /party delete
> Usage: `/party delete`

This command deletes _your_ party. **This is irrecoverable!**

![rockwall_party_delete](https://user-images.githubusercontent.com/62707056/187206804-3c2bf654-a688-4469-a6ba-75a93881a8c8.gif)

### /party leave
> Usage: `/party leave <party_name>`

_Similar_ to `/party delete` but only members of the party can use it, if you own the party, you must use `/party delete`. When a member uses this command they leave the group, and cannot rejoin unless reinvited by the party owner.

### /party members
> Usage: `/party members <party_name>`

This command lists all the members of your party.

![rockwall_party_members](https://user-images.githubusercontent.com/62707056/187208646-c8a67ddc-01f7-4b3e-8ed2-637001b97dfc.gif)

### /party msg
> Usage: `/party msg <party_name>`

This command allows you to message your party members.

![rockwall_party_msg](https://user-images.githubusercontent.com/62707056/187209754-b31533d0-985c-4396-a957-8d90b433ba88.gif)


### /party invite
> Usage `/party invite <player>`

Invites a player to _your_ group.

![rockwall_party_invite](https://user-images.githubusercontent.com/62707056/187211448-f8b44a91-e065-4708-9f40-e11dcc154c77.gif)

### /party accept
> Usage `/party accept <party_name>`

Pressing the accept button in the invite will run this command, accepting the invite

### /party deny
> Usage `/party deny <party_name>`

Pressing the deny button in the invite will run this command, declining the invite

## Permissions

* `rockwall.color` - allows for color to be sent in party chat
* `rockwall.admin.create` - allows for creation of admin-only parties
* `rockwall.admin.join` - allows for the player to join ANY admin-only party

## Differences Between Admin and Normal Parties

There are very crucial and essential differences between normal and admin-only parties

### Normal parties

Normal parties are parties anyone can join (with an invite). These parties expire after x number of seconds (specified in config: `parties.timeout`)

### Admin parties

Admin parties are parties only admins (or people with the `rockwall.admin.join` permission) can join and can join without an invitation. These parties _do not_ expire.

# That's about it, folks!
