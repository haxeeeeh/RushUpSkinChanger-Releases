# RushUp SkinChanger

A client-side cosmetic changer for CS2. The cosmetics only alter the appearance of
items on your own screen — other players cannot see the changes, except RushUp
users in the same match, who see each other's skins automatically. The Assist page
adds match info (hit feedback, extra scoreboard columns, a bomb timer) that is
also shown only to you; each piece can be switched off.

Users receive a single `RushUpSkinChanger-Injector.exe`. On launch it verifies a
licence key, pulls the latest build, and manual-maps it into the game.

## Features

### Weapons
- Weapon skins
- Weapon paint kits
- Wear / float
- Pattern seed
- StatTrak
- StatTrak kill count, counting up with your kills in game
- Custom names
- Default skin support
- Favourite skins, pinned to the top of the skin list
- Weapon images

### Knives
- Knife model changer
- Knife skins
- Wear
- Pattern seed
- StatTrak
- Custom names
- Restore to the original knife on unapply
- Kill feed shows the knife you picked, not the stock one
- Knife images

### Gloves
- Glove model changer
- Glove skins
- Wear
- Pattern seed
- Restore to the original gloves on unapply
- Glove images

### Stickers
- Sticker kit selection
- Up to 5 sticker slots
- Sticker wear
- Sticker rotation
- Sticker scale
- Sticker placement / positioning, measured from the slot the sticker is
  placed from, so imported freely-placed stickers land where the owner put them
- Sticker images

### Charms / keychains
- Charm selection
- Seed
- X / Y / Z positioning
- Charm images

### Agents
- Agent changer (T and CT agents)
- Default agent support
- Agent patches (up to 3), shown in game and in the 3D preview
- Agent voice lines follow the chosen agent (only you hear it)
- Voice preview: play a random line from the agent's voice pack in the menu
- Agent images

### Music kits
- Music kit selection
- StatTrak music kits, counting up with your MVPs in game
- Music kit images

### Pets
- Chick, Catalana, Silkie and Polish chicken next to your character in the main menu
  (only you see it), one at a time
- A look number picks the bird's colours and shape, with a 3D preview that turns
  side to side; changing it swaps the pet in the main menu
- Card images captured from the preview

### Collectibles
- Pins, medals and operation coins (challenge / bronze / silver / gold merged)
- Grade picker per family, categorised like the weapons page
- Collectible images

### Inventory / loadout
- Click a card to select, a button to add — nothing is applied by accident
- Added items show up in the game's own inventory and loadout screens and equip
  like any other item
- Browse your added items by category (weapons, knives, gloves, agents, music
  kits, collectibles, other) with per-item apply / unapply
- Import another player's public CS2 inventory by SteamID, including agent
  patches, collectibles, stickers, graffiti, charms, cases and keys, into a
  config of its own named after the profile (e.g. `tw_eeeeh`)
- Recently loaded inventories drop down under the import box, filtered as you
  type; click one to fill it in
- Import a single item from its inspect link
- Edit the patches on an added agent
- The inventory persists through configs
- Cases tab: every container in the game (weapon cases, souvenir packages, sticker /
  patch / pin / music kit capsules, graffiti boxes) by category with search, each with
  its picture, key, odds per grade and an Add button (up to 100 at once, with or without
  keys, or keys only). Added cases show in CS2's own new-item popup the next time the
  inventory opens, and carry the "new"
  tag in the inventory
- What a case drops, set per case: random with the real odds, or something that case
  really holds (its own knives / gloves included) on the Nth case of that kind from now,
  with wear, pattern and StatTrak - that one case only, or every case after it.
  For a terminal: which offer (1-5) of the Nth terminal unsealed it comes as
- Added terminals (Genesis / Dead Hand) unseal into CS2's own offer laptop: five offers
  one by one with the real odds and their market price (a built-in list of what
  terminals offer, `tools/make_terminal_prices.py`), decline for the next, accept to keep it (never sent to
  Steam, free); declining the last one discards the terminal. A reopened laptop shows
  the same offer again
- Open added cases with CS2's own Unlock button and reel, with the real odds (★ from
  the knives / gloves the case names); the case and key are used up and the drop is
  added like any other item. A real case opened with an added key works too. A line in
  your chat says what came out (in a match, only you see it)
- CS2's own sticker tool works on added guns: apply (free placement, real or added
  stickers - an added one is used up), scrape and remove; the gun shows CS2's "updated"
  popup and tag
- CS2's own patch tool works on added agents too: apply and remove
- Trade-up contracts of added guns: the next grade up from one of their collections,
  at their average float, StatTrak kept; Covert trades up to a knife or gloves
- Injecting mid-match keeps the config's loadout: equips the game refuses in a
  match are retried and go on once back in the main menu, and items dropped
  when the game resends its inventory are added back

### HUD / match info
Each item has its own switch on the Assist page, saved with the config; all are on by
default.
- Hit message in chat: who you hit, for how much and how much they have left
  (local chat, only you see it)
- Damage numbers floating up beside the crosshair, also for the player you are
  spectating; a slider sets their size (10–40 px, 10 by default)
- Team bar at the top: the game's own HP, money, best weapon, grenades, armor
  and defuse-kit panel under every avatar, kept open all round (the game only
  opens it at buy time) and filled in for enemies too
- Scoreboard: enemies' money filled into the money column, and the game's own
  defuse-kit and bomb icons on enemies who carry them
- Bomb timer at the top of the screen: bomb site (A / B), time left with a
  progress bar, and a defuse progress bar that shows whether the defuse will
  finish in time
- Spawn smokes: while you hold a smoke near spawn, marks where pros stand and aim for
  common targets, how to throw it and where it lands (only you see it)
- Styled after the menu, following the current theme's accent colour
- Skin sharing (always on): stores your SteamID and your guns (with
  charms), knife, gloves and agent (with patches) for both sides on the RushUp
  server, and puts those of other RushUp users in your match on them. Both sides are stored, so a player's look is right the
  moment teams swap
- In a party lobby, members see default gear instead of your look ("Hide my changes
  in lobbies" on the Assist page, on by default). Turn it off and they see your agent,
  gloves and the weapon on show (finish only - no wear, seed or stickers) even
  without RushUp

### Profile
Changes what your own main menu and player card show; the GC still has your real
profile. In a party the game itself sends rank, level, commends, Prime and badge to
the other members: "Hide my changes in lobbies" (Assist page, on by default) sends
the real ones while your own view stays the same. Each item has its own switch, saved with the config,
and the main menu updates within a second of a change.
- Premier rating, Competitive rank (every map) and Wingman rank, with wins
  (the season's highest CS Rating follows a custom Premier rating)
- Profile level and XP; at level 40 the Get Service Medal button hands out the
  next service medal locally and starts again from level 1. Like a real upgrade,
  the medal you already have becomes the next one rather than a second medal
- Commends (friendly / teacher / leader)
- Prime status
- XP Overload icon, with how many weeks in a row
- Ban notice (VAC, game ban or account locked) in the main menu's top left
- Matchmaking cooldown with its reason and time left

### World
Visual effects only you see; each has its own switch, saved with the config.
- Weather particles around you that follow you: snow, heavy or light rain, falling
  leaves, embers, sparks or little stars, with a density setting
- Frosted weapons, gloves and arms, like on the winter maps, with an amount setting
  (a winter map keeps its own frost when this is off)
- Wet weapons, gloves and arms with water running down, like on the rainy maps:
  wetness, dryness, rain, wind sway and flow speed
- World colour: tints walls, floors and props (it can only darken - good for a night look)
- Sunlight colour, and the colour of the sun and of the clouds in the sky
- Weapon shine: how brightly your weapon, gloves and arms reflect light (0-5, 1 is normal)
- Fixed exposure (10-300%) instead of the automatic one
- Field of view (60-130; scoping in keeps the game's own zoom)
- Viewmodel field of view (40-120) and left / right, forward / back and up / down
  offsets, beyond the ranges the game's own settings allow
- Third person, with a distance setting (50-300); the camera stops short of walls,
  and scoping in switches back to first person. While dead and watching a teammate in
  first person, the camera sits behind them the same way (they don't need RushUp). An optional toggle key
  switches it in game (not while the menu is open). The camera stays on your line of
  sight so the crosshair is where shots land, and you are hidden - character, carried
  weapons, gloves, charms and the info above your head - so nothing blocks the
  crosshair; a faint outline (brightness 0-100, 0 is off) shows whether you're behind cover.
  The same goes for the teammate you're watching
- Graffiti added by RushUp can be sprayed: it is drawn locally in the tint you picked,
  so only you see it, with a cooldown (0-60 s) and a button that clears what you sprayed

### Match
- Auto-accept (on by default): accepts a found match the moment the popup
  shows. It accepts when you are away too, and not joining then counts
  as abandoning the match
- Assist controls for auto-queueing, reconnecting, post-match rewards and commends,
  and invitations from selected friends
- Players in this match (Premier and Competitive only): commend, translate or
  report each player with their own checkbox; reports repeat at a configurable
  interval and send count
- Chat translation (Google Translate, or Claude with your own API key, stored
  encrypted outside the configs): other players' longer messages in another
  language get a translated line in your chat (only you see it) - short ones like
  `gg` or `ez` are skipped - and `/r`, `/k`, `/v`, `/c` or `/m` before a message sends it
  in Russian, Korean, Vietnamese, Simplified Chinese or Mongolian

### Autoplay
- Configurable navigation, buying, aiming and firing, started or stopped with F8
  by default; the shortcut can be changed in Settings
- Manual takeover: pauses when you use the keyboard or mouse and resumes after
  the configured delay
- Deathmatch pursuit and patrols: follows the selected radar, sound or full-map
  information mode and explores reachable areas when no current target is known
- Target cleanup after death or respawn, timed firing with explicit releases,
  and empty-magazine reloads during engagements
- Local obstacle recovery and route retries when movement is blocked
- Movement, combat and navigation regression checks are in `tools/`

Pro positions, view directions and grenade lineups are derived from
[CounterStrike-1K](https://github.com/AnirudhhRamesh/CounterStrike-Dataset) by Anirudhh Ramesh (CC-BY-NC-4.0).

### 3D model preview
- Weapon preview
- Agent / player preview
- Mouse drag rotation
- Pan
- Zoom
- Reset controls
- Switching between weapon and player previews

### Menu / configuration
- Standalone ImGui menu (toggle with Insert, unload with PageDown)
- Opening the menu in a match goes to the gun or knife in hand
- Rebindable menu and unload keys
- Skin changer tab
- Assist tab (automation on the left, in-match info, translation and reports on the right) and Autoplay tab
- Settings tab
- Theme editor with theme save / load
- Config save / load / delete
- Skin changer settings persist through configs
- English / Chinese UI toggle
- Automatic scaling to the display resolution

### Injector / delivery
- KeyAuth licence check with HWID lock (optional, see [Building](#building))
- Licence key and local state stored under `HKCU\Software\RushUp` (no loose files)
- Splash lightbox with live download progress
- Auto-update: fetches the latest DLL when the published version differs
- Manual-map injection into `cs2.exe`, once the game has finished loading
- Says when another anti-cheat (FACEIT and the like) keeps it out of CS2, and shows an
  error code for other failed injections
- Runs with the current user's permissions; no administrator prompt

### Misc
- Item schema parsing for weapons, skins, knives, gloves, stickers, charms,
  agents, music kits and collectibles
- Skin / sticker / agent / collectible image loading from the game files
- Unicode player-name rendering (multi-script font fallback)
- All game signatures / patterns centralized in `patterns.h`

## Usage

1. Get a licence key.
2. Put `RushUpSkinChanger-Injector.exe` in its own folder and **add that folder to
   your antivirus exclusions** (Windows Security → Virus & threat protection →
   Exclusions). The injector manual-maps a DLL into the game, which heuristic
   scanners flag on sight; without the exclusion the downloaded DLL gets
   quarantined and the injector keeps reporting *First run - downloading...*
   followed by a download failure.
3. Run `RushUpSkinChanger-Injector.exe` from the same Windows user desktop as CS2
   and accept the risk notice. It starts with your current user's permissions.
4. Paste the licence key when prompted (stored after the first successful check).
5. With CS2 running, wait for the splash to report a successful injection.
6. Press **Insert** in-game to open the menu, **PageDown** to unload.

If several Windows users are playing on the same PC, run the injector from each
user's own game desktop. It only selects CS2 processes in that Windows session;
games in other sessions are left alone. If several games are in the same session,
choose one by Windows account and PID. Re-injecting unloads only the selected game.
When upgrading from an older build, unload the old copy with **PageDown** or
restart CS2 before using the new injector and DLL together.

If CS2 itself runs as administrator, the injector can't open it (*Windows error 5*).
Start CS2 and Steam normally, or run the injector as administrator too.

## Building

Open `RushUpSkinChanger.sln` in Visual Studio 2022 and build Release x64; the
injector and the DLL land side by side in `x64/Release`.

A plain build needs no accounts or servers: there is no licence check, the
injector maps the DLL next to it, and skin sharing and auto-update are off. To
turn those on, create `RushUpSkinChanger-Injector/Deployment.local.h` (untracked)
with your own KeyAuth app, download service (`worker/`, configured in
`worker/wrangler.toml`) and releases repo - `RushUpSkinChanger-Injector/Deployment.h`
lists the values.

For testing locally compiled changes with deployment settings present, build the
injector with MSBuild `-p:RushUpLocalBuild=true`. This uses the EXE and adjacent DLL
without downloading replacements; licence checks and service features still follow
your deployment settings. Build and distribute the matching DLL alongside it.

> ⚠️ Tools that modify game memory can be detected by VAC. Account bans are a real
> risk — use at your own discretion, ideally on a test account.


---

This repository only hosts the published builds (injector exe + `version.txt`) that
the auto-updater pulls from. The source code lives elsewhere. Grab the latest exe
from the [Releases](../../releases/latest) page.