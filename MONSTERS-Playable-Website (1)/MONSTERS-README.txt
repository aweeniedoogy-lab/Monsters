MONSTERS — Geometry Dash Webport + Mod Manager
===============================================

START
1. Extract the entire ZIP folder.
2. Open the extracted Monsters-main folder.
3. For local testing, run a small local web server in that folder (recommended):
     py -m http.server 8000
4. Open http://localhost:8000 in your browser.
5. The webport loads its Geometry Dash WebAssembly payload and game assets from the upstream hosting URLs, so an internet connection is required for the initial game download/load.

MOD MENU
- Click MODS in the top-right corner, or press TAB.
- MODS tab: enable/disable available entries, choose a profile, import/export your mod list.
- CREATE tab: add and delete custom mod profiles.
- SETTINGS tab: reset local mod settings and open the official Eclipse website.
- Press TAB or ESC to close the panel.
- The FPS Counter built-in entry shows a live browser frame-rate counter when enabled.

IMPORTANT LIMITATIONS
- This package includes the modified webport shell and MONSTERS mod-manager files.
- The upstream Geometry Dash WASM binary and game data are fetched from the upstream webport hosting URLs; they are not bundled in this ZIP.
- The built-in mod manager stores local profile/config entries. It does not execute arbitrary code or provide native gameplay hacks.
- Actual Eclipse is a Geode mod for a compatible installed Geometry Dash game. It cannot be loaded into this browser WebAssembly port. Official site: https://eclipse.menu/

ATTRIBUTION
This project is a user modification of the Geometry Dash Webport project by Ale7208. The supplied source archive did not include a LICENSE file. Check the upstream repository's current licensing/permission terms before redistributing the upstream code or assets: https://github.com/Ale7208/Geometry-Dash-webport
