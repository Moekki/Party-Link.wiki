# PartyLink

**PartyLink** is a multiplayer party mod for Minecraft (Fabric, Forge and NeoForge). Players team up in parties, see each other in an MMO-style HUD, talk in party chat, ping places, teleport to each other and share XP. Server owners control everything through one config file, and other mods can build on PartyLink through its API.

![Version](https://img.shields.io/badge/version-2.0.0-blue) ![Loaders](https://img.shields.io/badge/loaders-Fabric%20%7C%20Forge%20%7C%20NeoForge-green)

## Highlights

- **Parties** with owner, managers and members, invites with clickable accept/deny buttons, names and public parties
- **Party HUD** with player heads, health, level, XP and distance
- **Your own HUD design** – three styles, any color, compact or detailed, every value on/off, free size and position: drag the HUD wherever you want
- **Party chat** – `/pc <message>` or switch all your chat to the party with `/pc`
- **Pings** – normal, danger, target and loot markers, plus automatic death markers
- **Party teleport** – request, accept, short warmup, cooldown
- **Glow** – party members are outlined through walls (only for you)
- **Shared XP** in a radius, the same world or across all worlds
- **Party PvP protection**
- **Admin tools** and a fully commented server config
- **API** for other mods: cancellable events, party control, custom party data, client HUD lines, hiding the HUD

## Pages

| For players | For server owners | For developers |
|---|---|---|
| [Features](Features) | [Installation](Installation) | [API overview](API) |
| [Commands](Commands) | [Configuration](Configuration) | [Server API](API-Server) |
| [Controls & Settings](Controls-and-Settings) | [Compatibility & FAQ](Compatibility-and-FAQ) | [Events](API-Events) |
| [HUD Settings](HUD-Settings) | [Changelog](Changelog) | [Client API](API-Client) |

## Quick start

1. Install PartyLink on the **server and every client** (see [Installation](Installation)).
2. Invite a friend: `/party invite <player>` – they click **[ACCEPT]**.
3. Press **P** to open the party settings, **G** to ping where you look.
4. Click **HUD & Design...** in the party settings to style and place your HUD.
5. Chat with your party: `/pc hello!`
