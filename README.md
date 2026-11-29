# Ember

Ember is a mod for **Ancient Dungeon VR on Meta Quest** (standalone, not PC). It adds an in-headset
menu with three sections:

- **QoL**: comfort, display and menu options.
- **Utilities**: a lobby browser that shows public lobbies the game normally hides, a VR version of the
  game's debug console, host permissions, and a room-code word-filter check.
- **Cheats**: Max HP, Bring to me, fog, follow maze, spawning, builds, uncapped run modifiers, Tag mode
  and Jimmy the spider.

Cheats only work in **solo play or when you host the lobby**. A host can grant some of them to guests
who also run Ember. They switch off by themselves the moment that stops being true, and the menu says
why. Ember has no kicking, no anti-kick, and no way into private lobbies.

Ember runs on [Lime Loader](https://github.com/Lime-Loader/LimeLoader). This repository holds release
builds only.

## Install

1. Back up your Ancient Dungeon saves.
2. Open the installer, connect your Quest, and pick **Ember**. The installer downloads the latest release
   from this repository and checks it against your installed game version. It then patches the game
   with the Lime Loader version that release was built for, and installs the mod.
3. Launch the game and leave it open while Lime Loader prepares its files on first start (this takes a
   while once). Restart the game when it says it is ready.
4. Press **X** on the left controller to open the Ember menu, and point with the right controller.

Each release lists the game version it supports. If the game updates, wait for a matching Ember
release before patching again.

### Manual install

Patch the game with [LimeLoader Installer](https://github.com/Lime-Loader/LimeLoaderInstaller) using the
release's `limeloader-<version>-quest.zip` as the custom `melon_data.zip`. Then unzip
`Ember-<version>-quest.zip` into
`/sdcard/Android/data/de.erthu.ancientdungeonfull/files/` on the headset.

## Changelog

### 0.1.0

First release.

- Ember menu in VR, in three sections: QoL, Utilities and Cheats.
- Cheats work in solo play or when you host the lobby. For guests they switch off by themselves, and
  the menu says why.
- Hosts can grant Tag mode, Jimmy, Follow maze, the debug console, Bring to me and Max HP to guests
  who run Ember.
- Lobby list: public lobbies the game hides because of their size or name now show in red, and
  joining one asks you to confirm first.
- Debug console: the game's developer console and multiplayer quick actions, usable in the headset.
- Max HP is only changed when you edit it, so the game's own max HP changes are no longer overwritten.
