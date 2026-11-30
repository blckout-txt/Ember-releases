# Ember

Ember is a mod for **Ancient Dungeon VR on Meta Quest** (standalone, not PC). It adds an in-headset
menu with three sections:

- **QoL**: a quick menu, refresh rate and foveation settings, a wrist HUD with performance stats and a run
  timer, a notification feed, an on-menu keyboard, a laser pointer and a wrist-mounted menu option.
- **Utilities**: text chat with other Ember players, your Meta friends online and Meta invites, a session
  page with your lobby code and players, a recently-played-with list, a lobby browser that shows public lobbies the game
  normally hides, a VR version of the game's debug console, host permissions and lobby bans, lifetime
  stats, and a room-code word-filter check.
- **Cheats**: Max HP, Bring to me, fog, follow maze, spawning, builds, uncapped run modifiers, Tag mode
  and Jimmy the spider.

Cheats only work in **solo play or when you host the lobby**. A host can grant some of them to guests
who also run Ember. They switch off by themselves the moment that stops being true, and the menu says
why. Ember never kicks anyone from a lobby you don't host, has no anti-kick, and no way into private
lobbies.

Ember runs on [Lime Loader](https://github.com/Lime-Loader/LimeLoader). This repository holds release
builds; the source is at [blckout-txt/Ember](https://github.com/blckout-txt/Ember) (GPL-3.0).

## Install

1. Install [Ember Installer](https://github.com/blckout-txt/Ember-Installer/releases) on the headset and
   pair it with the headset's Wireless debugging (its README walks through it).
2. Run **Setup**. It backs up your saves, downloads the latest release from this repository, checks it
   against your installed game version, patches the game with the Lime Loader version that release was
   built for, restores your saves and installs the mod. Releases ship the interop assemblies, so the
   first launch does not have to generate them.
3. After every headset restart, accept **Perform Startup Task**: it reinstalls the game from the store so
   its Meta sign-in (and multiplayer) keeps working, then puts Ember back.
4. Press **X** for the Ember menu, or the **Menu button (≡)** on the left controller for the quick menu.
   Point with the right controller. Both can be changed on the menu's QoL > Menu page.

Each release lists the game version it supports. If the game updates, wait for a matching Ember
release before patching again.

### Manual install

Patch the game with [LimeLoader Installer](https://github.com/Lime-Loader/LimeLoaderInstaller) using the
release's `limeloader-<version>-quest.zip` as the custom `melon_data.zip`. Then unzip
`Ember-<version>-quest.zip` into
`/sdcard/Android/data/de.erthu.ancientdungeonfull/files/` on the headset.

## Changelog

### 0.1.1

- Built for the current game build (ea0.1.10.2, versionCode 386). 0.1.0 was built for the earlier
  versionCode 326 build, so Ember Installer refused to install it on updated headsets.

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
- Quick wheel on the left Menu button (the full menu is X): hold it, move your hand onto an option, let
  go. A tap opens the quick menu panel, with live toggles, pinned pages and chat phrases. Any page can be
  pinned from its header, and either menu can sit on your left wrist.
- Text chat with other players who run Ember: editable quick phrases, muting, the game's word filter.
- Friends: your Meta friends and who is online, and Meta invites to your lobby (if Meta allows them for
  this game).
- Session page: your lobby code in large print, region, and players with ping, host and Ember marks.
- Notification feed on the HUD for joins, leaves, chat, switched-off features and low battery.
- Recently played with: names of players you met, kept only on your headset.
- Controller buzz when pointing at or clicking menu controls.
- On-menu keyboard for every text field, and a laser pointer to the menu.
- Display: pick the headset refresh rate and foveated rendering level, which the game has no settings for.
- HUD on your wrist or in view: FPS, frame time, GPU load and battery, a run timer with floor splits
  and best times, and optionally your lobby code and the player list.
- Menu page: size, distance, height, buttons and hands, without editing the config file.
- Lifetime stats page, and settings are remembered between sessions (cheats always start off).
- Hosts can kick, or ban a player from every lobby they host: banned players are recognised by account
  (not name) and kicked again whenever they rejoin.
- Report a player to any Ember staff in the lobby, from the Session page.
- Owner and Mod tags for Ember staff, who can hide them. The Session page shows your own Photon ID.
- Gore (off by default): enemies spray blood when hit, burst and pool when they die, and stain where
  they were struck. Only you see it.
