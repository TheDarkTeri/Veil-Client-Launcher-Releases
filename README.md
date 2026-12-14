# Veil Client Launcher

The easiest way to play [Veil Client](https://github.com/TheDarkTeri/Veil-Client-Releases): install the launcher,
sign in with Microsoft and press **Play**. It sets up Java 8, Minecraft 1.8.9, Forge and the newest Veil Client by
itself, and keeps Veil updated. It also plays any other Minecraft version, with Fabric, NeoForge, Forge or none.

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

**[Download the launcher at veilclient.pages.dev](https://veilclient.pages.dev)**

## Requirements

- Windows 10 or 11, 64-bit
- A Microsoft account that owns Minecraft: Java Edition
- About 700 MB of free space (the launcher, Java 8 and the game files), and about 1 GB more for each other Minecraft
  version you add

## Installing

1. Download `VeilClient-Setup-<version>.exe` from [veilclient.pages.dev](https://veilclient.pages.dev) (or this page's
   [Releases](https://github.com/TheDarkTeri/Veil-Client-Launcher-Releases/releases/latest)).
2. Run it. The launcher isn't code-signed yet, so Windows may show **"Windows protected your PC"**. Click
   **More info**, then **Run anyway**.
3. Choose **Only for me** (recommended) and click **Install**.
4. Open **Veil Client** from your desktop, click **Sign in with Microsoft** and press **Play**. The first launch
   downloads about 220 MB.

If Windows says **Smart App Control** blocked the installer, your PC only runs signed apps and won't let you start
it. Until the launcher is signed, you can still play with the mod jar from
[Veil-Client-Releases](https://github.com/TheDarkTeri/Veil-Client-Releases).

## What it does

- **Signs you in with Microsoft.** Your login is saved encrypted on your PC (Windows DPAPI) and is only ever sent
  to Microsoft and Mojang. Veil's online features check who you are with keys Mojang signs, so your login never
  goes to Veil.
- **Installs everything for you:** Minecraft 1.8.9 from Mojang, Forge 1.8.9, Java 8 (Eclipse Temurin) and the
  newest Veil Client.
- **Keeps Veil updated.** Every time you press Play it checks for a new Veil release and swaps it in.
- **Stays separate** from your normal `.minecraft`: everything lives in `%APPDATA%\.veilclient`.
- **Plays other versions too.** The profile picker above **Play** chooses what it starts. **Veil Client** is
  Minecraft 1.8.9 with Forge and Veil. **New profile** adds any other version: plain Minecraft (Vanilla, from 1.8),
  Fabric, NeoForge or Forge (from 1.13). The launcher installs the loader and the Java that version needs (8, 17, 21
  or 25), and each profile keeps its own mods, settings and worlds in `profiles` inside the launcher's folder.
  Removing a profile moves its folder to the Recycle Bin.
- **Veil on Fabric 1.21.11 and 26.4 too.** Fabric profiles for Minecraft 1.21.11 and 26.4 come with the Veil mod
  (the mod menu, HUD, modules including Crystal PvP ones, profiles, friends, chat, capes and badges). The launcher installs it together with Fabric API and keeps Veil
  updated. To play plain Fabric, turn off the **Veil Client mod** switch at the top of the profile's **Mods** page.
  Other versions get Veil as it comes out for them.
- **Finds and installs mods.** The **Mods** page (the box button in the sidebar, or **Mods** on Home) lists mods
  for the selected profile's Minecraft version and loader from [Modrinth](https://modrinth.com). **Install** puts a mod, and any mods it
  needs, in your mods folder; files come straight from Modrinth and are checked before they're kept. CurseForge is
  coming soon. **Installed** lists the profile's mods: each has a switch to turn it off without deleting it, **Remove**
  moves one to the Recycle Bin, and **Add from file…** adds jars you downloaded yourself. **Check for updates** looks
  every mod up on Modrinth (mods you added by hand too) and offers **Update** or **Update all** for the newest version
  for your Minecraft version, never a beta in place of a full release. The launcher talks to Modrinth directly for
  this and sends nothing about your account. Mods run code on your PC, so only install ones you trust, and check what
  the servers you play on allow.
- **Resource packs and shader packs.** The same page finds packs on Modrinth: pick **Resource packs** or **Shader
  packs** on the Browse tab, and they install into the profile's own folders. Shader packs are the Iris kind on
  Fabric, NeoForge and Forge and the OptiFine kind on the Veil Client profile. Turn them on in game.
- **Makes OptiFine easy** for the Veil Client profile. Mods → **Installed** opens the official OptiFine download page, and **Add from file…**
  adds the jar you downloaded. OptiFine isn't included in the launcher, because its license only allows downloading
  it from optifine.net.
- **Wardrobe.** The **Wardrobe** page (the shirt button in the sidebar) changes your skin and cape: your saved skins
  with a 3D preview, skin pictures you add or drop on the page, skins copied from other players by name, and your
  Minecraft capes. Changes go to Mojang with your Minecraft login, the same way the official launcher does it; nothing
  goes to Veil. The game has the same Wardrobe and uses the same saved skins.
- **Friends and messages.** The **Friends** page shows your Veil friends and whether they're online, in game or
  on a server, lets you chat with them, and answers friend requests. When a message or invite arrives and the
  launcher isn't in front, Windows shows a notification.
- **Public chat.** **Public chat**, at the top of the Friends page, is one chat for everyone on Veil (the same one
  as in the game's Social screen). Swearing is fine; slurs, hate speech and links are blocked for everyone, and the
  chat filter (on by default, Settings → **Chat**) hides other bad stuff with `***`. Hover a message to add, block
  or report its sender.
- **Play and join.** When a friend invites you, or is playing on a server, **Play and join** starts the Veil Client
  profile and connects straight to that server.
- **Gets out of the way.** The launcher hides while you play and comes back when you close the game; the Veil icon
  in the notification area (next to the clock) brings it back anytime.

Friends, messages, invites and public chat go through the Veil server. What it stores, and how to get it deleted,
is in
[Online features and your data](https://github.com/TheDarkTeri/Veil-Client-Releases#online-features-and-your-data).

## Updating

- **Veil** updates by itself when you press Play.
- **The launcher** updates itself from version 0.3.0 on: it downloads new versions in the background, then installs
  them when you click **Update ready · Restart** or close the launcher. On 0.2.0, download the newest installer from
  [veilclient.pages.dev](https://veilclient.pages.dev) and run it once; your login and settings are kept.

## Uninstalling

**Settings → Apps → Installed apps → Veil Client → Uninstall.** Your game files stay in `%APPDATA%\.veilclient`;
delete that folder to remove them too.

## Only download the launcher from here

The only official launcher downloads are on [veilclient.pages.dev](https://veilclient.pages.dev) and this page's
[Releases](https://github.com/TheDarkTeri/Veil-Client-Launcher-Releases/releases). A launcher from anywhere else may
be modified to steal your account. Nobody from Veil will ever ask for your password.

## Bugs and help

Open an [issue](https://github.com/TheDarkTeri/Veil-Client-Launcher-Releases/issues), or email
[thedarkteriyt@gmail.com](mailto:thedarkteriyt@gmail.com). If the game crashed, use the **Logs** and
**Crash reports** buttons in the launcher's Settings and attach the newest file.

## License

Copyright (c) 2026 TheDarkTeri. All rights reserved. You may download official releases and use them for personal
play. Copying, modifying, re-uploading or redistributing the launcher needs written permission. See
[LICENSE](LICENSE).

The Veil Client launcher is made and maintained by TheDarkTeri, who is responsible for it
([thedarkteriyt@gmail.com](mailto:thedarkteriyt@gmail.com)). It is not affiliated with or endorsed by Mojang Studios,
Microsoft, Hypixel or Discord.
