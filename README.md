# Neon Rift: how to join

Neon Rift is a modded survival server you can join from **Java Edition** (PC) or **Bedrock Edition** (phone, tablet, Windows, Xbox, PlayStation, Switch). Pick your platform below.

This repository holds the Java modpack. It updates automatically whenever the server's mods change, so you never copy mods by hand.

## Contents

**Pick your platform:**

| I play on… | Go to |
| --- | --- |
| PC, Java Edition | [Java Edition (PC)](#java-edition-pc) |
| PC, Java, with Prism or MultiMC (recommended) | [Prism Launcher or MultiMC](#prism-launcher-or-multimc-recommended-mods-update-automatically) |
| PC, Java, with Modrinth App, CurseForge or ATLauncher | [Other launchers](#modrinth-app-curseforge-atlauncher-or-other-launchers) |
| Phone, tablet or Windows (Bedrock) | [Bedrock on phone, tablet or Windows](#bedrock-on-phone-tablet-or-windows) |
| Xbox, PlayStation or Switch | [Bedrock on consoles](#bedrock-on-xbox-playstation-or-switch) |

**Also:** [Server details](#server-details) · [What's in the pack](#whats-in-the-pack) · [What to expect on Bedrock](#what-to-expect-on-bedrock) · [Can't connect?](#cant-connect)

## Server details

| | |
| --- | --- |
| Address | `ginganinjamc.duckdns.org` |
| Java port | 25565 (the default, no need to type it) |
| Bedrock port | 19132 |
| Version | Minecraft 26.3, Fabric |

The server is whitelisted. Ask Ryan to add you before your first join. If the address stops working, check with Ryan that the server is running.

## Java Edition (PC)

Java players need the same mods as the server. In Prism Launcher or MultiMC the pack updates itself every time you press Play.

### Prism Launcher or MultiMC (recommended: mods update automatically)

1. Install **Prism Launcher** from [prismlauncher.org](https://prismlauncher.org) and sign in with your Microsoft account.
2. Click **Add Instance**, choose **Import** on the left, paste `https://ryan-beavon.github.io/ginganinjamc-modpack/GingaNinjaMC.mrpack` and click OK. This makes a 26.3 Fabric instance with all the mods.
3. Download `packwiz-installer-bootstrap.jar` from the [packwiz-installer-bootstrap releases page](https://github.com/packwiz/packwiz-installer-bootstrap/releases). Right-click the new instance, choose **Folder**, open the `minecraft` (or `.minecraft`) folder, and put the jar there.
4. Right-click the instance, choose **Edit**, then **Settings**, then **Custom commands**. Tick the box and set **Pre-launch command** to:
   ```
   "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://ryan-beavon.github.io/ginganinjamc-modpack/pack.toml
   ```
5. Press **Play**. A small window checks for mod updates first. The first time, it asks whether you want the optional mods (JEI and Sound Physics).
6. Go to **Multiplayer**, **Add Server**, and enter `ginganinjamc.duckdns.org`.

From then on, whenever the server's mods change, your copy updates the next time you press Play.

### Modrinth App, CurseForge, ATLauncher or other launchers

These can't update by themselves, but they can import the same pack:

1. Download [GingaNinjaMC.mrpack](https://ryan-beavon.github.io/ginganinjamc-modpack/GingaNinjaMC.mrpack) and import it into your launcher as a new modpack or profile.
2. Join `ginganinjamc.duckdns.org`.
3. When the mods change, download and import the new file again. A "mod mismatch" error when joining usually means it's time to.

### What's in the pack

- [Balm](https://modrinth.com/mod/balm)
- [Beautify: Refabricated](https://modrinth.com/mod/beautify-refabricated)
- [Biomes O' Plenty](https://modrinth.com/mod/biomes-o-plenty)
- [Blahaj - Replushed](https://modrinth.com/mod/blaha-replushed)
- [Cloth Config API](https://modrinth.com/mod/cloth-config)
- [Fabric API](https://modrinth.com/mod/fabric-api)
- [FerriteCore](https://modrinth.com/mod/ferrite-core)
- [GlitchCore](https://modrinth.com/mod/glitchcore)
- [Just Enough Items (JEI)](https://modrinth.com/mod/jei) (optional)
- [Lithium](https://modrinth.com/mod/lithium)
- [Macaw's Doors](https://modrinth.com/mod/macaws-doors)
- [Macaw's Fences and Walls](https://modrinth.com/mod/macaws-fences-and-walls)
- [Macaw's Furniture](https://modrinth.com/mod/macaws-furniture)
- [Macaw's Lights and Lamps](https://modrinth.com/mod/macaws-lights-and-lamps)
- [Macaw's Paths and Pavings](https://modrinth.com/mod/macaws-paths-and-pavings)
- [Macaw's Stairs](https://modrinth.com/mod/macaws-stairs)
- [Macaw's Windows](https://modrinth.com/mod/macaws-windows)
- [MezzConfig](https://modrinth.com/mod/mezzconfig)
- [Shogi](https://modrinth.com/mod/shogi)
- [Simple Voice Chat](https://modrinth.com/mod/simple-voice-chat)
- [Sound Physics Remastered](https://modrinth.com/mod/sound-physics-remastered) (optional)
- [TerraBlender](https://modrinth.com/mod/terrablender)
- [Waystones](https://modrinth.com/mod/waystones)

**Optional, your choice:** JEI (recipe viewer) and Sound Physics Remastered. The pack asks about these the first time you launch.

Don't install Geyser, Floodgate or Hydraulic. They only belong on the server.

**Voice chat:** press V in game to open its settings. It uses push-to-talk on Caps Lock by default.

## Bedrock on phone, tablet or Windows

No mods needed. The server converts the modded blocks for you.

1. Open Minecraft and go to **Play**, then the **Servers** tab.
2. Scroll down and tap **Add Server**.
3. Name: anything you like. Address: `ginganinjamc.duckdns.org`. Port: `19132`.
4. Save and join.

You sign in with your usual Microsoft account. You don't need Java Edition.

## Bedrock on Xbox, PlayStation or Switch

Consoles only allow the built-in featured servers, so you need a free phone app called **BedrockTogether** to make this server show up as a LAN game.

1. Install **BedrockTogether** on a phone (iOS or Android).
2. Connect the phone to the **same Wi-Fi** as the console.
3. In the app, enter address `ginganinjamc.duckdns.org` and port `19132`, then tap **Run**. Leave the app open.
4. On the console, open Minecraft and go to **Play**, then the **Friends** tab. The server appears under **LAN Games**. Join it.
5. Once you're in, you can close the app.

Use **BedrockTogether** itself. Other LAN-relay apps such as PrimeBlocks find the server but fail to hand the console over to it.

To be whitelisted, give Ryan your **full gamertag, including any numbers** (for example Steve1234, not just Steve).

## What to expect on Bedrock

- Most modded blocks and biomes show with their proper textures. Some faces show pink and black, mainly the log-wood sides of Macaw's furniture. They still work as normal blocks, and a fix is being tested.
- Voice chat only works for Java players.
- The first time you join, the server sends a resource pack. Accept it, or modded blocks will look wrong.

## Can't connect?

| Problem | Try this |
| --- | --- |
| Java: "Mod mismatch" or missing registry entries | Your mod list doesn't match. Check it against the list above, or re-import the pack. |
| Java: "Outdated client" | Make sure the instance is on 26.3. |
| Any: "You are not white-listed" | Ask Ryan to add you. Bedrock players: give your full gamertag. |
| Bedrock: "Unable to connect to world" | Check the port is 19132, update Minecraft, and ask Ryan whether the server is running. |
| Console: server not under LAN Games | The phone must be on the same Wi-Fi as the console, and BedrockTogether must still be running. |
| Console: "Door" error and it never connects | Use BedrockTogether, not another LAN app. |
| Worked yesterday, not today | The server may be off. Ask Ryan. |

_Pack version 2026.12.25.1131._
