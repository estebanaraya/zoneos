Crash hotfix for 0.5.3-alpha: fixes a crash to desktop, FATAL ERROR "pure virtual function call" in SetTextureColor (utils_pdar_kit_hud_paint / utils_pdar_glass_fx in the stack). It could happen after the HUD startup switched between the ROMEO logo and another one, for example after changing the PDA Theme while a startup was waiting for a menu to close.

The only change from 0.5.3-alpha is gamedata/scripts/ui_pdar_hud_boot.script, plus the version in meta.ini, README.md, CREDITS.md and MANIFEST.txt. Anyone on 0.5.3-alpha can install this over it in MO2. Saves are unaffected.
