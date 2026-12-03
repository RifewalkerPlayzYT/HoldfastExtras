# Holdfast Extras
 
**An all-in-one, client-side fun pack for Holdfast: Nations At War.**
Made by **llstarlessll** (Discord).
 
Kill sounds, headshot effects, menu music, season effects, screenshot mode and Discord status, all in one small mod with its own in-game menu (**F8**).
 
> Everything is cosmetic and runs only on your own screen. Nothing is sent to the server, nothing changes gameplay, and nothing gives an advantage.
 
---
 
## Install
 
1. Install **r2modman** (or the Thunderstore Mod Manager) and choose **Holdfast: Nations At War**.
2. Search for **Holdfast Extras** and click **Install**. BepInEx is installed for you as a dependency.
3. Click **Start modded**, then press **F8** in game or in the main menu.
Manual install: unzip the Thunderstore package into your profile so the files end up in `BepInEx/plugins/HoldfastExtras/`.
 
## Features
 
### Kill sounds and announcer
- Kill streaks are called by **Holdfast's own melee-arena announcer** in every game mode: *Killing spree* (3), *Dominating* (4), *Unstoppable* (5) and *Oh, that's brutal* (6, 9, 12, ...).
- The voice plays straight from your own game files, so none of Anvil's audio ships with the mod. In Melee Arena the game already calls these itself, so the mod stays quiet there.
- A short wood-block tick confirms each kill.
- Only **your own** kills count. Team kills never trigger anything.
### Headshot effects
On your headshot kills, something erupts out of the body and high into the sky:
 
| Effect | What happens |
| --- | --- |
| Powdered wig | A column of wig powder, with a slide whistle |
| Jackpot | A fountain of spinning gold coins |
| Firework | A rocket launches from the body and bursts overhead |
| Champagne | The cork rockets up and golden fizz follows |
| Laurel crown | A wreath flies up and bursts into leaves, with a fanfare |
 
- Pick one, **Random** or **None**.
- Each effect has its own **3D sound**: the further away you are, the quieter it gets. The effect fades with distance, is gone past about 70 m, and is hidden behind walls.
- An optional gold hit-marker and *HEADSHOT* pop at your crosshair.
### Main menu music
- About 100 minutes of public-domain music in three sets: **Napoleonic** fife and drum, **WW1 Entente & USA** and **WW1 Central Powers**.
- Tracks crossfade into each other, and shuffle plays every track before repeating one.
- **Add your own:** F8 → Music → *Open my music folder*, drop in `.mp3`, `.ogg` or `.wav` files, then press *Rescan*.
- Or switch back to the game's own menu music. The game's menu music volume still applies.
### Season effects
| Season | Dates |
| --- | --- |
| Snow | Dec 1 – Jan 6 |
| Fireworks | Dec 31 – Jan 1 and July 4 |
| Embers | Oct 24 – 31 |
 
- They appear **behind the main menu**, over the game's own menu art recoloured for the season, and **behind the scoreboard** while you hold it open in a battle. Never during normal play.
- Turn them off, preview any season, or change the amount in F8 → Seasons.
### Screenshot mode
- **F10** hides the whole HUD until you press it again. Esc also brings it back.
- **F9** saves a screenshot to `Pictures\Holdfast Extras`. It can hide the HUD in the picture and save at up to 4× resolution.
### Discord status
- Shows the server you're on, game mode, map, player count, your class and round time on your Discord profile.
- Choose what's shown in F8 → Discord. If the separate *Holdfast Discord Status* mod is installed too, only one copy runs.
## Keys
 
All keys can be rebound in **F8 → Keys**.
 
| Key | Action |
| --- | --- |
| F8 | Open / close the menu |
| F10 | Screenshot mode |
| F9 | Take a screenshot |
 
## Custom sounds
 
Put a file with the same name as a built-in sound into `BepInEx\config\HoldfastExtras\MySounds` (`.ogg`, `.wav` or `.mp3`), then press **F8 → Keys → Reload sounds**.
 
Built-in names: `kill_tick`, `streak_roll`, `death_thud`, `hs_wig`, `hs_jackpot`, `hs_firework_launch`, `hs_firework_burst`, `hs_champagne`, `hs_laurel`.
 
## Building from source
 
The repo holds only the source code. It builds against your own copy of the game and BepInEx; none of their files are included.
 
1. Install the [.NET SDK](https://dotnet.microsoft.com/download).
2. Run:
```
dotnet build -c Release -p:GameDir="<Holdfast install folder>" -p:ProfileDir="<your r2modman profile folder>"
```
3. The DLL is written to `bin/Release/net472/HoldfastExtras.dll`.
If you leave out the folders, the build looks in the default Steam folder and the `Default` r2modman profile.
 
| File | What it does |
| --- | --- |
| `src/Plugin.cs` | Settings, keys and the main loop |
| `src/Kills.cs` | Kill sounds and the announcer |
| `src/WorldFx.cs` | Headshot effects |
| `src/Music.cs` | Menu music |
| `src/Seasons.cs`, `src/FxSim.cs` | Season effects |
| `src/Shots.cs` | Screenshot mode |
| `src/DiscordStatus.cs` | Discord status |
| `src/Ui.cs` | The F8 menu |
 
## Credits
 
- **Code and sound effects:** llstarlessll.
- **Menu music:** public-domain recordings by the US Marine Band, US Navy Band, Old Guard Fife and Drum Corps and 82nd Airborne Division Band, plus pre-1925 records from the Library of Congress National Jukebox (Victor Military Band, Conway's Band, Sousa's Band and others) and Wikimedia Commons. The full track list is in the Thunderstore README.
## License
 
[MIT](LICENSE) © llstarlessll. The music bundled in the Thunderstore package is public domain and not covered by this licence.
 
*Holdfast: Nations At War belongs to Anvil Game Studios. This is a fan-made mod, not affiliated with Anvil.*
 
