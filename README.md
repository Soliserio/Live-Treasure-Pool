LIVE TREASURE POOL   |   Windower 4 for FINAL FANTASY XI
Standalone edition 1.18   /   Soliserio

FIRST INSTALL
1. Use Windower 4 on Windows with its standard Lua libraries. No Battle Boxer,
   Treasury, custom Treasury files or external service is required.
2. Extract this ZIP first. Copy the entire LiveTreasurePool folder into the
   addons folder of the Windower installation you launch. Check the path:
   Windower\addons\LiveTreasurePool\LiveTreasurePool.lua
   Avoid a second nested LiveTreasurePool folder. Keep the folder writable.
3. Start FFXI through Windower. After logging in, enter in game chat:
   //lua load LiveTreasurePool
   //ltp preview
   A panel should appear even with an empty pool for about 90 seconds.
   Try this with an empty pool first. Preview shows the real controls.
   Nothing should lot or pass automatically on a clean installation.
4. For automatic loading, add this line once to Windower\scripts\init.txt
   (without the chat slashes), then save the file:
   lua load LiveTreasurePool
   Do not replace the rest of init.txt. Otherwise load manually per session.

OTHER LOOT ADD-ONS
This edition does not change, import, or unload any other add-on. Avoid running
overlapping automatic lot/pass rules in Treasury, PoolPreview, or other tools.
If two panels overlap, hide the other one. Check existing auto-drop rules in
other add-ons before using this one. Live Treasure Pool never drops inventory.

SOLO OR GROUP
Leave roster.txt as supplied for solo use. Only this character will act.
For multiple clients on the same PC using the same Windower folder, enter
your own character names in roster.txt, one per line, without punctuation.
Example only (replace both names):
Aldric
Mirelle
Include your leader and each participating character. Save as plain text.
Run //lua reload LiveTreasurePool on each participating client after edits.
Names absent from the roster remain solo. Do not add other people's names.
Group actions use Windower's local IPC, not a remote party control service.
Each participating client must load the same edition, have a matching
roster, be in the same party/alliance and zone, and see the matching drop.
A sent message is not confirmation. Check each client's YOU column.
Saved group rules share one list in this install, including for newly added
members. Inspect those lists before expanding a roster. Solo Everyone lists
are separate per character. Personal rules stay with that character.

USING THE PANEL
* The panel appears on drops and normally hides when empty. LEFT is time
  remaining, HIGH LOT shows reported high rolls, YOU shows your decision.
  Select a drop before using its actions. Re-select if the pool changes.
* Lot Once / Pass Once applies to the selected drop on this character.
* I Lot, Others Pass is a one-time action for one selected drop. Click it on
  the character who should lot. Once your roll registers, the other linked
  characters are asked to pass that exact copy, even if they already rolled.
  If you already rolled, the pass request can go out immediately. If you
  passed, no one else is asked to pass. No saved rules are changed.
  With no linked teammates, only your own character lots. For group setup
  see SOLO OR GROUP above. Check YOU on each client to verify the result.
* Always Lot / Always Pass saves a rule for that item ID on this character
  and attempts the current drop. Clear Rule removes the personal rule.
* Lot All / Pass All applies to the current pool on this character. Click
  again within five seconds to confirm. Pass can give up an existing lot.
* Everyone Lot / Everyone Pass immediately acts on ALL current drops for
  participating clients, not just the highlighted item. No saved rule.
* Always Everyone Lot / Pass saves the selected item for FUTURE drops.
  Confirm within five seconds. These rules apply even when a roster member
  plays alone. Remove an opposite personal or shared rule first.
* View List opens saved items. Click the same entry twice within five
  seconds to remove it. Use Back to Pool when finished. Use //ltp preview
  to inspect lists between drops. Removing a rule cannot undo a lot or pass.
* Drag the title to move. Use the size controls, fold arrow and transparency
  slider to adjust the panel. Position and appearance save per character.

COMMANDS AND STOPPING
//ltp preview                   Open the panel with or without loot.
//ltp hide                      Hide only. Saved rules STILL RUN.
//ltp show                      Return to normal display with active drops.
//lua unload LiveTreasurePool   Stop actions on this client immediately.
//lua reload LiveTreasurePool   Read the roster again and reset the panel.
The X hides the interface only. To stop the entire group, unload on every
client. Remove the optional startup line to prevent loading on restart.

TROUBLESHOOTING AND UPGRADES
* Unknown command: check the exact folder and Lua filename above, update
  Windower, then run the load command and preview after logging in. In the
  Windower console omit the two leading slashes. Check for Lua errors.
* Off-screen panel: unload, rename the affected position-<name>.txt file
  for backup, then load again. Check the preview.
* Rule save failed: verify the folder is writable. If group actions fail,
  check the same roster on all clients, the current zone and the live pool.
  Expired or replaced drops are ignored. Do not retry a pass blindly.
* For updates, unload all copies. Back up the entire add-on folder. Keep
  your roster.txt, rules-*.txt, *-everyone-*.log and position-*.txt files.
  Replace the Lua and documentation only unless a release says otherwise.
  These generated files are private. Share the original ZIP, not your folder.
* To reset rules, unload on every client first. Move rules-*.txt and
  *-everyone-*.log to a backup folder, then reload. For removal, unload,
  delete the startup line and move the LiveTreasurePool folder out of addons.

Testing: Lua 5.1 simulations with mock treasure pools and local group messages.
A live in-game test on another Windower installation is still recommended.
Check the game and platform rules applicable to your use.
