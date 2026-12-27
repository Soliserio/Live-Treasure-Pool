# Live-Treasure-Pool
Live Treasure Pool
LIVE TREASURE POOL v1.17 | Standalone Edition
Final Fantasy XI • Windower 4 • By Soliserio

INSTALLATION
1. Extract the ZIP. Copy the LiveTreasurePool folder into your Windower addons folder.
2. Check that the file is located here:
   Windower\addons\LiveTreasurePool\LiveTreasurePool.lua
3. Log into FFXI through Windower. Enter these commands in game chat, one at a time:

//lua load LiveTreasurePool
//ltp preview

The preview should appear for about 90 seconds. Try it with an empty pool first. Preview uses the real controls. A fresh installation has no automatic lot or pass rules.

To load automatically, add this line to Windower\scripts\init.txt without replacing the other lines:

lua load LiveTreasurePool

No Battle Boxer or Treasury required. This edition stores its own rules. Check other loot add-ons for conflicting lot, pass or auto-drop rules.

SOLO AND GROUP SETUP
For solo play, leave roster.txt unchanged.

For multiple characters on the same PC, open roster.txt and enter your own character names, one per line. Include the leader and every participating character. Save as plain text, then run this on each client:

//lua reload LiveTreasurePool

Group actions require the same add-on and roster, the same Windower folder, the same party or alliance, the same zone and a matching treasure pool. Characters outside the roster stay in solo mode.

Check each character’s YOU column to confirm their action. A sent message alone does not confirm a lot or pass.

USING THE PANEL
The panel appears when loot drops and normally hides when the pool is empty.

LEFT = Time remaining
HIGH LOT = Highest reported roll
YOU = Your character’s roll or pass

Select a drop before using an individual action. If the pool changes, select it again.

• Lot Once / Pass Once — Act on the selected drop for this character.
• Always Lot / Always Pass — Save a personal rule for that item and attempt the current drop.
• Clear Rule — Remove the selected item’s personal rule.
• Lot All / Pass All — Act on every current drop for this character. Click again within five seconds to confirm. Passing can give up an existing lot.
• Everyone Lot / Everyone Pass — Immediately act on ALL current drops for participating characters. This does not save a rule.
• Always Everyone Lot / Pass — Save a group rule for FUTURE drops of the selected item. Click again within five seconds to confirm. Remove any conflicting rules first.
• View List — Review saved rules. Click the same entry twice within five seconds to remove it. Removing a rule cannot undo a lot or pass.

Saved group rules apply even when a roster member plays alone. Newly added members inherit the group’s rules. Review those lists before expanding your roster.

Drag the title to move the panel. Use the size controls, fold arrow and transparency slider to adjust it. Each character’s layout saves separately.

COMMANDS
//ltp preview — Show the panel even with an empty pool.
//ltp hide — Hide the panel. Saved rules STILL RUN.
//ltp show — Return to normal display.
//lua reload LiveTreasurePool — Reload settings and roster.
//lua unload LiveTreasurePool — Stop the add-on on this client.

The X only hides the panel. To stop the whole group, unload the add-on on every client.

TROUBLESHOOTING
• Unknown command — Check the folder and filename, update Windower, then load the add-on after logging in. In the Windower console, omit the two leading slashes.
• Panel off-screen — Unload the add-on, rename the affected position-<name>.txt file as a backup, then load again and use preview.
• Rules won’t save — Make sure the add-on folder is writable.
• Group actions fail — Check the roster, zone and current drops on every client. Expired or replaced drops are ignored. Check the result before retrying a pass.

UPDATES, RESET AND REMOVAL
Unload all copies before changing files. Back up the add-on folder. For updates, keep roster.txt, rules-*.txt, *-everyone-*.log and position-*.txt. Replace only the Lua file and documentation unless the release says otherwise.

To reset rules, move rules-*.txt and *-everyone-*.log to a backup folder while all copies are unloaded, then reload.

To uninstall, unload the add-on, remove its startup line from init.txt and move the LiveTreasurePool folder out of addons.

Share the original ZIP. Your installed folder may contain private character names and loot rules.

TESTING AND TERMS
Tested in Lua 5.1 simulations with mock treasure pools and local group messages. Not yet live-tested on a second PC.

Free to use and share as the original, unchanged ZIP. You may edit your roster, settings, positions and loot rules. Modifying Soliserio’s program code requires explicit written permission from Soliserio. See LICENSE.txt for full terms.
