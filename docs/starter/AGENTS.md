# AGENTS.md for a zoneOS add-on

## Project

- Mod name: [Your Mod Name]
- MO2 mod folder: [Your Mod Folder]
- Target: S.T.A.L.K.E.R. Anomaly with G.A.M.M.A. and zoneOS 0.5.2 alpha.
- Language: Lua 5.1 scripts and X-Ray UI XML and LTX files.

zoneOS is a UI framework for the PDA, HUD, inventory and crafting screens. It requires Modded Exes 2026.10.11 or later, Wearable Devices 0.10.3 or later and DX11. Place this add-on below `Z_PDA_Redesign` in the MO2 load order. Keep the source here and treat the installed mod folder as build output.

## Integration

Do not edit or ship replacements for zoneOS files, `pda.script`, or base game UI modules. Keep this add-on's settings on its own MCM page. Use only the documented interfaces listed below. Check the [compatibility contract](https://estebanaraya.github.io/zoneos/compatibility/) before calling them.

Use this loader before accessing an optional zoneOS script. `rawget` detects a module already in memory. Checking the script file first lets `_G[name]` load it safely when present.

```lua
local function zoneos_module(name)
    local loaded = rawget(_G, name)
    if loaded then return loaded end
    local ok, found = pcall(function()
        return getFS():exist("$game_scripts$", name .. ".script")
    end)
    if not ok or not found then return nil end
    local success, result = pcall(function() return _G[name] end)
    if success then return result end
    printf("[my add-on] unable to load " .. name .. ": " .. tostring(result))
    return nil
end

local function zoneos_ready()
    local guard = zoneos_module("utils_pdar_guard")
    if not guard or type(guard.VERSION) ~= "string" then return false end
    local major, minor, patch = guard.VERSION:match("^(%d+)%.(%d+)%.(%d+)")
    if not major then return false end
    major, minor, patch = tonumber(major), tonumber(minor), tonumber(patch)
    return major > 0 or minor > 5 or (minor == 5 and patch >= 1)
end

local function zoneos_pda_active()
    local guard = zoneos_module("utils_pdar_guard")
    if not guard or type(guard.enabled) ~= "function" then return false end
    local ok, enabled = pcall(guard.enabled)
    return ok and enabled == true
end
```

Register zoneOS hooks in `on_game_start()`. Call native `pda_dynamic_tabs.register` in `actor_on_first_update` instead. Skip integration when the version or module is unavailable. Check `zoneos_pda_active()` before relying on the PDA shell. The guard does not gate the HUD, inventory or bench. Protect callbacks and log failures.

The 19 documented runtime interfaces are:

1. `ui_pdar_shell.register_tab`
2. `utils_pdar_router.own`
3. `utils_pdar_router.on_route`
4. `utils_pdar_inv_providers.register`
5. `ui_pdar_inv_provided.add_cell_drop`
6. `ui_pdar_inv.add_install`, `wrap`, `wrap_instead`, `wrap_around`
7. `utils_pdar_inv_data.add_marks`
8. `utils_pdar_attach.register`
9. `ui_pdar_bench.register`, `content_pane`
10. `ui_pdar_hud_layers.add_extra`
11. `ui_pdar_hud.add_mult`
12. `utils_pdar_hud_cfg.on_change` and documented readers
13. `utils_pdar_hud_fx.allocate`, `register`
14. `utils_pdar_kit.ctx`
15. `utils_pdar_color` documented readers
16. `utils_pdar_theme.on_change` and documented readers
17. `utils_pdar_skin` documented readers and `use`
18. `utils_pdar_messages.on_news` and documented readers
19. `utils_pdar_map.register`, `set_default`, `create`

The PDA rail fits three extra tabs at current sizes. Replacing a bench driver cannot undo an earlier driver's installation. The documented stability promise covers behaviour demonstrated by the published example add-ons in game.

## UI and engine rules

Follow the [UI rules](https://estebanaraya.github.io/zoneos/ui-rules/) and inspect the [component kit](https://estebanaraya.github.io/zoneos/kit/). Read colours, sizes and type roles from runtime tokens. Use a 4 u spacing grid, pointer targets of at least 44 u, and at least 8 u between controls. Use line and inverse states. Size labels for the longest supported translation. Use the kit's glyphs and whole-pixel icon sizes.

Keep shown `CUIScriptWnd` instances referenced in module scope until hidden. Call `k:update()` each frame and release handles before detaching windows that hold click targets. Restart the game after script or XML edits. The Lua VM is fresh on each save load. PDA tabs in the 3D PDA do not receive keyboard input. `SetActiveSubdialog` does nothing when the requested section is already active.

Use `GetWidth` and `GetHeight` for window dimensions. Verify engine bindings against the API dumps or working code. Concatenate numbers in `printf` messages with `tostring`; do not rely on `%d` formatting. Place scripts directly in `gamedata/scripts/`.

## Checks

Check Lua 5.1 syntax, XML well-formedness, string IDs, texture references and UI paths before launch. Test with zoneOS enabled and disabled. Inspect the game log for errors. Check a colour screen and a one-colour screen. Report a broken documented hook at [GitHub issues](https://github.com/estebanaraya/zoneos/issues) with the zoneOS version, hook name and relevant log lines.
