# Commands

All commands work with `/party`, `/partylink` and `/pl`. `/pc` is a shortcut for party chat. Every player can use them (no permission needed) unless noted. `<member>` must be a member of your own party; tab completion suggests names.

## Party management

| Command | Who | Description |
|---|---|---|
| `/party` | everyone | Short help |
| `/party help` | everyone | Full command list |
| `/party invite <player>` | owner, manager, or anyone not in a party | Invite an online player. Creates the party when the invite is accepted |
| `/party accept` | invited player | Accept the newest invite |
| `/party deny` | invited player | Decline the newest invite |
| `/party create [name]` | not in a party | Create a party with only you in it, optionally with a name |
| `/party leave` | member | Leave your party |
| `/party kick <member>` | owner, manager | Remove a member. Managers cannot kick other managers |
| `/party promote <member>` | owner | Make a member a manager |
| `/party demote <member>` | owner | Make a manager a normal member |
| `/party transfer <member>` | owner | Make the member the new owner; you become a manager |
| `/party rename [name]` | owner | Set the party name (max. 24 characters). Without a name: remove it |
| `/party disband` | owner | Disband the party |
| `/party list` | member | Show the members, roles and online status |

## Public parties

| Command | Who | Description |
|---|---|---|
| `/party public` | owner | Toggle between public and private |
| `/party public on` / `off` | owner | Make the party public / private |
| `/party browse` | everyone | List public parties with a **[JOIN]** button |
| `/party join <party>` | everyone | Join a public party by its name or its owner's name. You leave your current party |

## Chat, pings and teleport

| Command | Description |
|---|---|
| `/pc <message>` or `/party chat <message>` | Send a message to your party |
| `/pc` or `/party chat` | Toggle party chat mode (all normal chat goes to the party) |
| `/party ping [normal\|danger\|target\|loot]` | Ping the block you look at (default `normal`) |
| `/party tp <member>` | Ask a member to let you teleport to them |
| `/party tpaccept [player]` | Accept the newest (or the named) teleport request |
| `/party tpdeny [player]` | Decline the newest (or the named) teleport request |

## HUD and settings

| Command | Description |
|---|---|
| `/party settings` | Open the settings screen (same as key **P**) |
| `/party hud` / `/party hud toggle` | Show or hide your party HUD |
| `/party hud on` / `off` | Show / hide your party HUD |

## Admin commands

Require permission level 2 (operators).

| Command | Description |
|---|---|
| `/party admin list` | List every party on the server with members (`*` = owner, `(off)` = offline) |
| `/party admin disband <player>` | Disband the party of that player (online or offline name) |
| `/party admin reload` | Reload `config/partylink.properties` without a restart |

## Command blocks and other mods

Commands that act "as a player" need a player as the source, for example `execute as <player> run party ping`. Admin commands also work from the console and RCON.
