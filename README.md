<p align="center"><img src="icons/icon.svg" alt="" width="160"></p>

# Amethyst Viewer

Amethyst Viewer watches Beat Saber replays and autoplays Beat Saber maps, competitive (ranked)
maps first, the way a top player would. Its autoplay, the bot, writes the play as a
[BSOR](https://github.com/BeatLeader/BS-Open-Replay) replay, the format BeatLeader records
players' plays in, which the viewer's own replayer plays beside theirs.

![The viewer playing the bot's replay of a map](screenshots/player.jpg)

Each release on the [Releases](../../releases) page provides:

- **Installer** (`.exe`): installs the app. It is unsigned, so Windows SmartScreen may warn on
  first launch.
- **Archive** (`.zip`): the app alone, to extract and run without installing.

## Screenshots

![Picture-in-picture views and note style settings](screenshots/player-views.jpg)

<p align="center">
  <img src="screenshots/explore.jpg" alt="Exploring ranked maps" height="300">
  <img src="screenshots/start.jpg" alt="Start screen" height="300">
</p>

## ChroMapper plugin

The [ChroMapper](https://github.com/Caeden117/ChroMapper) plugin `Amethyst-Viewer-Sync.dll`
opens the map you are editing in Amethyst Viewer, so you can watch the bot play your work in
progress beside the editor.

1. Put `Amethyst-Viewer-Sync.dll` in the `Plugins` folder next to `ChroMapper.exe` (with the CM
   Launcher, under its `chromapper` folder) and restart ChroMapper.
2. In the editor, press <kbd>Tab</kbd> to show the sidebar and click the Amethyst Viewer button.

   <img src="screenshots/chromapper-button.png" alt="The Amethyst Viewer button in ChroMapper's sidebar" height="300">

3. Check **Open in Amethyst Viewer**. If you installed the viewer with the installer, leave
   **Amethyst Viewer path** empty; if you use the archive, enter the path of its
   `Amethyst Viewer.exe` or choose it with **Browse...**.

   <img src="screenshots/chromapper-options.png" alt="The plugin's options" width="480">

From then on, opening a difficulty in the editor starts the viewer with it, and each save (not
autosaves) reloads the map there. The viewer follows the editor's playback: it plays, pauses,
seeks and changes speed as the editor does.

## Usage policy

Amethyst only computes replays locally. It never submits replays or scores and never makes a
POST or any other write request to any service. It makes only read-only GET requests, one per
action of its user, to download maps from BeatSaver and a difficulty's top scores and their
replays from BeatLeader or ScoreSaber, with a project User-Agent, a cache and throttling.
