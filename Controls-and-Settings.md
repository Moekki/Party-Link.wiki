# Controls & Settings

## Keys

All keys can be changed in **Options → Controls → Key Binds → PartyLink**.

| Key | Default | Action |
|---|---|---|
| Open Party Settings | **P** | Open the settings screen |
| Send Party Ping | **G** | Normal ping at the block you look at |
| Send Danger Ping | *unbound* | Red danger ping |
| Send Target Ping | *unbound* | Yellow "go here" ping |
| Send Loot Ping | *unbound* | Green loot ping |
| Open HUD Settings | *unbound* | Open the [HUD settings](HUD-Settings) directly, also without a party |

> **P and Social Interactions:** vanilla also uses **P** for *Social Interactions*. On a server with PartyLink, PartyLink wins and opens its own screen. On servers without PartyLink, P works as in vanilla.

## Settings screen

Open it with **P** or `/party settings`. It has three areas.

### Party rules

Shared by the whole party. Owner and managers can change them; members see them read-only.

| Setting | Effect |
|---|---|
| Level / HP / Distance / XP / Missing XP | Which values the HUD shows for every member |
| Shared XP | Split picked-up XP between members (see [Features](Features#shared-xp)) |
| Party PvP | **ON** = members can hurt each other, **OFF** = protected |
| Public | Anyone can join with `/party join` (owner only) |
| Mode | XP share mode: Radius, Current World, All Worlds |
| −10 / +10 | XP share radius (10 up to the server's `maxSharedXpRadius`) |

Settings that the server disabled (shared XP, party PvP, public parties) are greyed out or hidden.

### Personal HUD

Two buttons lead to your personal HUD settings (since 2.0.0 they are saved on your computer, not on the server):

| Button | Effect |
|---|---|
| **HUD & Design...** | Opens the [HUD settings](HUD-Settings): design, displayed values, size, position, pings and glow |
| **Move HUD...** | Opens the [HUD editor](HUD-Settings#moving-the-hud) to drag the HUD with the mouse |

### Members

Shows every member with role and online status. The owner can promote/demote managers; owner and managers can kick. **Leave** leaves the party.
