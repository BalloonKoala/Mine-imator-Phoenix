<p align="center">
  <img src="https://mineimator-phoenix.up.railway.app/readme/banner.png" alt="Mine-imator Phoenix: the Reborn Update" width="1000"/>
</p>

<p align="center">
  <b>The 3D movie maker based on Minecraft, rising from the ashes.</b><br/>
  Same Mine-imator you know, same look and layout, brought back to life with fixes and quality-of-life updates.<br/>
  And it updates itself straight from GitHub.
</p>

<p align="center">
  <a href="https://mineimator-phoenix.up.railway.app"><img src="https://mineimator-phoenix.up.railway.app/readme/website-button.png" alt="Open the Mine-imator Phoenix website" width="380"/></a>
</p>

<p align="center">
  <a href="../../releases/latest/download/Mine-imator-Phoenix-Setup.exe"><b>⬇️ Download the installer</b></a>
  &nbsp;·&nbsp;
  <a href="https://mineimator-phoenix.up.railway.app"><b>🌐 Website &amp; guide</b></a>
  &nbsp;·&nbsp;
  <a href="#-whats-new"><b>✨ What's new</b></a>
  &nbsp;·&nbsp;
  <a href="#-how-updates-work"><b>🔄 How updates work</b></a>
  &nbsp;·&nbsp;
  <a href="https://mineimator-phoenix.up.railway.app/guide/report-a-bug"><b>🐞 Report a bug</b></a>
</p>

<p align="center">
  <img src="https://mineimator-phoenix.up.railway.app/readme/editor.png" alt="Phoenix in dark mode: the new mobs from Minecraft 26.3 in the editor, with the copper golem selected and keyframes on the timeline" width="900"/>
</p>

## 🎬 What is this?

[Mine-imator](https://www.mineimator.com) is a 3D movie maker based on the sandbox game Minecraft, with over 10 million downloads since 2012. **Mine-imator Phoenix** brings it back to life. It picks up from version 2.0.2 and keeps improving it in small, careful steps:

- **A fresh, modern look.** Same layout you know, with a cleaner finish: rounded buttons, fields, menus and popups, project cards with framed thumbnails, pill-shaped switches and scrollbars, and calmer colors in both light and dark mode.
- **Dark mode in one click.** The moon button in the top right corner (on the start screen and in the editor) switches to dark mode, and turns into a sun to switch back. Your choice is remembered.
- **Easier to navigate with the keyboard.** <kbd>Esc</kbd> closes popups and menus (and first stops typing in a field), <kbd>Enter</kbd> presses a popup's main button, the arrow keys and <kbd>Enter</kbd> work in right-click menus, and <kbd>↑</kbd> <kbd>↓</kbd> step through the timeline list.
- **A friendlier start screen.** Search your recent projects, pick one with the arrow keys and open it with <kbd>Enter</kbd>, or press <kbd>Ctrl</kbd>+<kbd>N</kbd> / <kbd>Ctrl</kbd>+<kbd>O</kbd> for a new or existing project. <b>What's new</b> and <b>Report a bug</b> are one click away, a tip at the bottom teaches a shortcut, and the top right says when you're up to date.
- **Shows what changed.** After an update, a <b>What's new</b> window lists what the new build fixes and adds, once. You can open it again from the start screen or <b>Help › What's new</b>.
- **Updates itself.** When a new build is out, an **Update available** button shows up on the start screen. One click and you're on the latest version, no website needed.
- **Shader packs on the timeline.** Pick **Shaders** in the add menu to get a 3 second shader clip at the marker. Drag its ends to make it longer or shorter, and stack clips on different rows: where clips overlap, the top one is used. Scrub the timeline and the viewport switches between shaders and no shaders as you go. Select the row and its properties list your installed packs and the 50 most popular on [Modrinth](https://modrinth.com/shaders), in the same searchable list Mine-imator uses for models and blocks. Click one to put it on the clip (packs you don't have yet are downloaded in the app), or upload a `.zip` of your own. The pack's settings appear below it, with each of its screens as a collapsible group. Iris, Oculus and OptiFine packs work (they all use the same OpenGL format). Each clip has a **Renderer** choice: **Auto** picks what the pack was made for, and you can override it for packs you upload. Vanilla "core shader" packs (Blaze3D) are recognized but can't run yet, and Phoenix says so. Phoenix tells packs the ground is at Minecraft's usual height, so their clouds, fog and sky sit where they would in the game.
- **Minecraft block grid.** Hold <kbd>Q</kbd> while dragging an object (blocks, items, characters) and it snaps from block to block, lined up with Minecraft's grid and the ground tiles. Tap <kbd>Q</kbd> to keep grid snapping on, and tap it again to turn it off. While it's on, a grid shows under the selected object, and new objects you place snap too.
- **Copy and paste objects.** With no keyframes selected, <kbd>Ctrl</kbd>+<kbd>C</kbd> copies the selected objects and <kbd>Ctrl</kbd>+<kbd>V</kbd> pastes them. With grid snapping on, the copy (and <kbd>Ctrl</kbd>+<kbd>D</kbd> duplicates) lands on the block right next to the original, on the side facing you, like placing a block in Minecraft. Paste again and the next one goes one further.
- **Clouds like in the game.** Clouds use Minecraft's own shading (brightest on top, darkest underneath), stay solid-looking instead of showing their back faces through each other, and turn dark at night instead of fading away.
- **Runs on OpenGL.** Phoenix now draws with OpenGL instead of DirectX, which is what lets it run Minecraft shader packs.
- **Newer Minecraft blocks and mobs.** Blocks, items and mobs go up to Minecraft 26.3: pale oak and poplar woods, copper doors, trapdoors, bulbs, grates, lanterns, chains, bars and chests, the pale garden, resin, tuff, cinnabar and sulfur blocks, wool and concrete stairs and slabs, shelves, the vault, the trial spawner and more. New mobs include the armadillo, breeze, creaking, happy ghast, copper golem, nautilus, sulfur cube, bogged and parched, plus cold and warm cows, pigs and chickens and every wolf breed. Projects made with the older 1.20.2 blocks still open.
- **Blockbench models.** Import a `.bbmodel` file with **File › Import Blockbench model…**, the **Import from Blockbench** button on the workbench's Model page, or by dragging it onto the window. Groups become parts you can pose, each turning around its Blockbench pivot, and cubes keep their rotation and inflate. Models that use Minecraft's skin layout keep their texture; models with a picture per face get a texture laid out for Mine-imator. Mesh shapes and Blockbench animations are left out.
- **Browse blocks and items like the creative inventory.** **Browse blocks** and **Browse items** in the workbench open a window with Minecraft's creative tabs (building blocks, colored blocks, natural blocks and the rest) and a picture of every block and item. Hover for the name, click to use it.
- **Search that forgives typos.** Searching for "lantren" finds lanterns and "dimond" finds diamond. Smart search also finds things that mean something close: "hay" brings up the hay bale, "lamp" the redstone lamp and lanterns, "rock" stone. It's a small word table (about 8 MB) that ships with the app and runs on your PC, so it never goes online. The other search boxes in the app forgive typos too when nothing matches exactly.
- **Installs like any other program.** One small installer asks where to put Phoenix and where your projects should go, downloads it from GitHub, and adds it to the desktop and Start menu. It shows up in **Settings › Apps**, so removing it is as easy as installing it, and your projects are always kept.
- **Free, with nothing locked.** There is no trial and no upgrade key. Phoenix starts in Advanced mode, custom render settings are open to everyone, and exports have no watermark.

## 📸 Screenshots

<table>
  <tr>
    <td width="50%"><img src="https://mineimator-phoenix.up.railway.app/readme/start.png" alt="The start screen in dark mode, with recent projects as cards"/></td>
    <td width="50%"><img src="https://mineimator-phoenix.up.railway.app/readme/blocks.png" alt="The Browse blocks window, laid out like the creative inventory"/></td>
  </tr>
  <tr>
    <td align="center">The start screen, with your recent projects as cards</td>
    <td align="center"><b>Browse blocks</b>, laid out like Minecraft's creative inventory</td>
  </tr>
</table>

## ⬇️ Download

1. Download **[Mine-imator-Phoenix-Setup.exe](../../releases/latest/download/Mine-imator-Phoenix-Setup.exe)** (it's also on the [latest release](../../releases/latest) page).
2. Run it. Pick where to install Phoenix and where your projects should go, then click **Install**. It downloads the program from this repository's releases page and checks it against the SHA-256 checksum in [`update.json`](update.json).
3. Open **Mine-imator Phoenix** from the desktop or the Start menu.

Windows 10 or 11, 64-bit. The installer sets Phoenix up for you only, in your own user folder, so it never asks for administrator rights. Windows may say it "protected your PC" the first time, because the installer isn't signed with a paid certificate: click **More info**, then **Run anyway**.

To remove Phoenix, use **Settings › Apps** like any other program. Your projects stay where they are.

After this you never need to come back here to update. The other file on each release, `…-update.zip`, is the package the installer and the in-app updater download. You don't need it yourself.

New to Mine-imator, or stuck? The [Phoenix Guide](https://mineimator-phoenix.up.railway.app/guide) explains everything, from your first animation to shader packs.

## ✨ What's new

Newest first. This list is updated automatically with every release.

<!-- WHATSNEW:START -->

### Build 1: First release (2026-12-16)

**Fixes**
- Mob skins and chest textures are sharp again instead of blurry
- Clouds use Minecraft's own shading, look solid, and turn dark at night instead of fading away

**Adds**
- An installer: pick where Phoenix and your projects go, and it downloads Phoenix from GitHub, adds shortcuts, and can be removed from Settings > Apps
- Shader packs on the timeline: Iris, Oculus and OptiFine packs, with the most popular ones from Modrinth a click away
- Minecraft 26.3 blocks and items: pale oak and poplar woods, copper doors, bulbs, lanterns and chests, the pale garden, resin, tuff, cinnabar, sulfur, wool and concrete stairs, and more
- Minecraft 26.3 mobs: armadillo, breeze, creaking, happy ghast, copper golem, nautilus, sulfur cube, bogged and parched, cold and warm cows, pigs and chickens, and every wolf breed
- Import Blockbench models: File > Import Blockbench model, or Import from Blockbench on the workbench's Model page. Groups become parts you can pose
- Browse blocks and items like Minecraft's creative inventory, with its tabs and a picture of each one
- Search forgives typos ("lantren" finds lanterns), and smart search finds related things ("hay" finds the hay bale, "lamp" finds lanterns)
- Minecraft block grid: hold Q while dragging to snap objects from block to block
- Copy and paste objects with Ctrl+C and Ctrl+V
- A fresh, modern look, and a dark mode button in the top right corner
- Esc closes popups and menus, and Enter presses a popup's main button
- Right-click menus work with the arrow keys and Enter, and Up and Down select the timeline above or below
- A new start screen: search your projects, open them with the keyboard, What's new and tips
- Update available button: updates straight from GitHub
- No trial: Phoenix starts in Advanced mode, exports have no watermark, and custom render settings are open to everyone
- Runs on OpenGL instead of DirectX, which is what lets it run shader packs

### Build 0: Starting point

Based on Mine-imator 2.0.2 by David Andrei and the Mine-imator team.

<!-- WHATSNEW:END -->

## 🔄 How updates work

> **Short version:** the app reads one small file from this GitHub repository every 15 seconds. That's it. There is no server of our own, no account, and no tracking, and nothing is installed until you click **Update**.

Here is every step:

1. **Check.** Every 15 seconds, Mine-imator downloads [`update.json`](update.json) from this repository through `raw.githubusercontent.com`, GitHub's own file host. The request carries nothing about you: no ID, no version number, no system info, only the file's address.
2. **Compare.** If `update.json` lists a higher build number than the app has, an **Update available** button appears on the start screen, the page with your recent projects.
3. **You decide.** Clicking the button shows what the update fixes and adds. Nothing is downloaded until you click **Update**.
4. **Download.** The new version is downloaded from this repository's [Releases](../../releases) page. The app refuses any download address that is not a release file of this repository.
5. **Check and install.** Mine-imator starts `Data\updater.ps1` from its own folder, a short PowerShell script you can open and read in a minute, and closes. The script:
   - compares the download's SHA-256 checksum with the one in `update.json`, and stops without changing anything if they differ,
   - copies the new files over the program folder. It never deletes anything, and never touches your settings, recent projects list, projects or skins,
   - starts Mine-imator again.

**Is checking every 15 seconds a lot?** Each check is a few hundred bytes. If you are offline or GitHub asks the app to slow down, it waits longer between checks, up to 10 minutes. GitHub caches the file for a few minutes, so a new release can take a little while to show up.

**Don't want it?** Turn it off in **Settings › Program › Check GitHub for updates**. You can still download new versions from the [Releases](../../releases) page yourself.

### Every connection the app makes

The installer and the updater only ever talk to GitHub. The shader pack browser talks only to Modrinth, and only while you have a shader clip open. A few older features from the original Mine-imator also go online, and they are listed here too so nothing is hidden. Every request says it comes from `Mine-imator-Phoenix` and nothing more.

| When | Address | Why |
|---|---|---|
| When you run the installer | `raw.githubusercontent.com/`*this repository*`/master/update.json` | Find the newest build |
| When you click **Install** in the installer | `github.com/`*this repository*`/releases/download/…` | Download the program. The installer refuses any address that is not a release file of this repository, and checks the SHA-256 |
| Every 15 seconds, unless turned off | `raw.githubusercontent.com/`*this repository*`/master/update.json` | Check for updates |
| When you click **Update** | `github.com/`*this repository*`/releases/download/…` | Download the update |
| When you click **All releases** | `github.com/`*this repository*`/releases` | Opens the page in your web browser. The app itself sends nothing |
| When you click **Report a bug** | `mineimator-phoenix.up.railway.app/guide/report-a-bug` | Opens the Phoenix guide's bug report page in your web browser. The app itself sends nothing |
| When you first open a shader row's properties, or search its pack list | `api.modrinth.com/v2/search?…project_type:shader…` | List the 50 most downloaded shader packs (or the ones matching your search). Sends only the search text |
| When you pick a shader pack you don't have yet | `api.modrinth.com/v2/project/`*pack*`/version` | Find the pack's newest file |
| Right after that | `cdn.modrinth.com/data/…` | Download the pack's `.zip`. The app refuses any address that is not on Modrinth's file server |
| At startup *(from the original Mine-imator)* | `www.mineimator.com/assets/versions.midata` | Check for new Minecraft assets. Phoenix only offers versions newer than the Minecraft it comes with |
| **Never.** Turned off in Phoenix | `www.mineimator.com/news.php` | The original Mine-imator asked this for news at startup, sending the app version, platform and OS name. Its messages are about the original app and point to its downloads, so Phoenix does not ask |
| When you accept new Minecraft assets *(original)* | `www.mineimator.com/assets/…` | Download them |
| When you download a player skin *(original)* | `www.mineimator.com/skin?username=…` | Get the skin |
| When a world you import has custom player heads *(original)* | The address saved in the world, usually Mojang's `textures.minecraft.net` | Get the head textures |

## ❤️ Credits

Mine-imator was created by David Andrei ([stuffbydavid](https://github.com/stuffbydavid)) together with the Mine-imator team and community. All credit for the program goes to them. Get the official version at [mineimator.com](https://www.mineimator.com).

Smart search uses a word table made from [potion-base-8M](https://huggingface.co/minishlab/potion-base-8M) by Minish Lab, under the MIT License (see `Data/Search/LICENSE.txt`).

**Mine-imator Phoenix is an unofficial continuation.** It is not made, endorsed or supported by the Mine-imator team, Mojang or Microsoft. Minecraft is a trademark of Mojang Synergies AB.
