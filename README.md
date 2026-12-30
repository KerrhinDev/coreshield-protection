![Coreshield Protection](https://coreshield.cc/img/curse/protection/01-cover.jpg)

**English** · [Italiano](README.it.md)

# Coreshield Protection

Keep a build, a road or a whole town safe. Only the server needs it: players install nothing.

Each zone has nine rules, all on by default:

| Rule | What it stops |
|---|---|
| `build` | Players breaking, building, pouring or planting |
| `explosions` | Block damage from explosions |
| `fire` | Fire being lit or spreading in |
| `liquids` | Water and lava coming from outside |
| `pistons` | Pistons pushing or pulling across the border |
| `creatures` | Creatures moving or eating blocks |
| `machines` | Machines outside working inside |
| `hangings` | Changes to paintings, item frames and armor stands |
| `nature` | Falling sand, decaying leaves, spreading plants |

Doors, levers and chests keep working. Tools and machines from other mods are stopped too: the mod looks at the block that is about to change, not at a list of items.

## Commands

| Command | What it does |
|---|---|
| `/protection` | Tells you whether the spot you're standing on is protected |
| `/protection create NAME RADIUS` | A round zone around you, from bedrock to sky |
| `/protection create NAME from X Y Z to X Y Z` | A box between two corners |
| `/protection free NAME RADIUS` | A spot inside a protected zone where everyone can build |
| `/protection rule ZONE RULE true/false` | Turns one rule on or off |
| `/protection friend ZONE PLAYER true/false` | Lets a player build in that zone |
| `/protection remove ZONE` | Removes a zone |
| `/protection zones` | Lists the zones |
| `/protection show` | Shows the border as red dots for twenty seconds |
| `/protection work` | Turns your own permission off and on, to try the zone as a normal player |
| `/protection log [PLAYER or all]` | Who tried to break what, and where |

Every command also exists in Italian, as `/protezione`. Players read messages in their own Minecraft language, English or Italian; the console is in English.

## Permissions

Operators can use everything. With [LuckPerms](https://luckperms.net) (optional) you choose who:

- `coreshield.protection.build`: build anywhere, see borders
- `coreshield.protection.manage`: create and change zones, read the log

Zones are saved in `config/coreshield-protection.json`, attempts in `logs/coreshield-protection.log`.

## Download

Get it from the [releases page](https://github.com/KerrhinDev/coreshield-protection/releases). There are two files: one for Fabric, one for NeoForge.

You need:

- Minecraft 1.21.1
- Fabric (with Fabric API) or NeoForge 21.1
- A dedicated server

## Reporting a problem

[Open an issue](../../issues/new/choose) or tell us on [Discord](https://discord.coreshield.cc). If the game or the server closed, attach the newest file in the `crash-reports` folder.

## License

All Rights Reserved. You can use the mod on servers and in modpacks, with credit and a link to its page. See [LICENSE](LICENSE). This repository holds the releases, the changelog and the issue tracker, not the source code.

Code and artwork were made with the help of artificial intelligence and tested in the game.
