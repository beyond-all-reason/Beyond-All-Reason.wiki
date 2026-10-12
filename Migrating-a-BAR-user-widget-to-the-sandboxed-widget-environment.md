# Migrating a BAR user widget to the sandboxed widget environment

Instructions for an AI agent. Follow them in order. They describe the widget handler on branch `fix/widget-env-hardening` of Beyond All Reason (`luaui/barwidgets.lua`); if anything here seems to disagree with the code you are given, trust the code and say so in your report.

## 0. What you are changing and why

A user widget is a widget loaded from the player's own `LuaUI/Widgets` folder rather than from the game archive. User widgets now run in a sandbox. The sandbox does not crash a widget on purpose: anything a user widget is no longer allowed to do either does nothing, returns an empty value, or is refused with a log line. The one exception predates this change: when a game disallows unit-control user widgets, `Spring.GiveOrder*` raises an error (section 2.8). A widget that relied on one of the removed things therefore keeps loading but silently loses that feature. Your job is to find every such place, change the widget so the feature works through what is still allowed, and report the places where nothing allowed can replace it.

Hard rules for you:

1. Never work around the sandbox. Do not reach the global environment, other widgets' tables, the real widget handler, removed `debug` functions, or forbidden file paths by any trick. If the widget already contains such a workaround (for example a comment explaining that it sends a console command because the handler is blocked), report it as unsupported; do not repair it.
2. Keep the widget working on older game versions. Every new API in section 3 must be feature-detected, and the old code stays in place as the fallback. This holds even when the old code does something new code must not do, such as calling another widget's call-ins: leave it as the fallback, and never add new calls like it.
3. Make the smallest change that works. Match the file's indentation, quote style, naming and line endings (keep whichever of LF or CRLF the file uses). Do not reformat, rename or reorganise unrelated code.
4. Do not invent game APIs. Only use the ones in section 3. If a widget needs one that does not exist, say so in the report.
5. Fix only what the sandbox changed. If you notice an unrelated problem, such as an include of a game file that no longer exists, leave it and mention it under Notes in the report.
6. Do not write code comments about the migration. The past does not exist in code: no comments about older game versions, where a file used to be saved, what the code did before, or why it changed. The history of a change belongs in your report. The only comments a migration adds are these two:
   - A removal marker on the first line of each block that tries a new game API before the old path, and of each block that still reads a file from its old location: `-- TODO: Remove once widget distribution is stable post-migration.`
   - When a feature check is stored in a variable that decides between two code paths, a short note on that line: `-- used like a feature flag, here`.

## 1. Find every affected site

Search all `.lua` files in the widget's folder with ripgrep (`rg -n -e '<pattern>' <folder>`), whose regex flavor these patterns are written for. GNU `grep -E` also works; `grep -P` can fail on UTF-8 files under some locales. Every hit must appear in your report, either as changed or as checked and unaffected.

```text
handler\s*=\s*true
widgetHandler[:.][A-Za-z_]+
local\s+\w+\s*=\s*widgetHandler\b
actionHandler
\b(getfenv|setfenv)\b
\b(loadstring|loadfile|dofile)\b
\bdebug\.[a-z]+
\bio\.(open|output)\b
\bos\.(remove|rename)\b
table\.save|Spring\.CreateDir|VFS\.CompressFolder
SendCommands
\b(VFS\.Include|require|include)\s*\(
WG\.options|WG\[["']options["']\]
customCommands
string\.dump
GiveOrder
\bsocket\b
\bRmlUi\b
Spring\.(Start|Restart|Reload)\b
\bio\.(input|lines)\b
gl\.SaveImage|ExtractModArchiveFile
SetConfigString
Script\.LuaUI
VFS\.(LoadFile|FileExists|DirList|SubDirs)
```

The third pattern finds aliases such as `local wh = widgetHandler`; when it hits, search for the alias name too.

These hits never need a change, so you can sort them quickly: `handler = true`; `widgetHandler:RemoveWidget(...)`, `RaiseWidget(...)`, `LowerWidget(...)`; `widgetHandler:AddAction`, `RemoveAction`, `UpdateCallIn`, `RemoveCallIn`; `widgetHandler.actionHandler:AddAction(self, ...)` and its `RemoveAction`, `AddSyncAction`, `RemoveSyncAction`; `loadstring`, `loadfile` or `VFS.LoadFile` of the widget's own data files; `VFS.Include` of game files; `WG.options` options without a `widget` field.

Files that the widget includes with `VFS.Include`, `require` or `include` run in the widget's own table, so they are covered by the same rules. Check the widget's own included files the same way. Game files it includes do not need checking.

## 2. Classify each hit and apply the rule

### 2.1 widgetHandler

A user widget always gets a reduced `widgetHandler`, even when `GetInfo` sets `handler = true`. It has exactly these members:

`AddAction`, `RemoveAction`, `UpdateCallIn`, `RemoveCallIn`, `RaiseWidget`, `LowerWidget`, `RemoveWidget`, `GetCommands`, `GetViewSizes`, `GetHourTimer`, `IsMouseOwner`, `DisownMouse`, `OwnText`, `DisownText`, `RegisterUnitCommand`, `RegisterGlobal`, `DeregisterGlobal`, `SetGlobal`, `RegisterModalWindow`, `DeregisterModalWindow`, `IsModalActive`, `ModalAllows`, `GetModalRevision`, `SetWindowsHideInterface`, `SetWindowsPauseGame`, `HideInterface`, `ShowInterface`, `IsInterfaceHidden`, `customCommands` and `actionHandler`.

None of them takes the widget as an argument; each acts on the calling widget. Reading any other member that exists on the real handler gives a do-nothing function that returns nothing, or an empty table, and logs one warning; reading a member the real handler does not have gives nil. A check such as `if widgetHandler.FindWidget then` is therefore now true, and the call that follows returns nothing; code that then checks the result for nil keeps working. Apply these rules:

| Found | Rule |
|---|---|
| `widgetHandler:UpdateWidgetCallIn(name, self)` | Replace with `widgetHandler:UpdateCallIn(name)`. |
| `widgetHandler:RemoveWidgetCallIn(name, self)` | Replace with `widgetHandler:RemoveCallIn(name)`. |
| `widgetHandler:RemoveWidget(self)`, `RaiseWidget(self)`, `LowerWidget(self)` | Leave as is; the argument is ignored. |
| `widgetHandler.textOwner` read or written | Use `widgetHandler:OwnText()`, which returns false when another widget owns text input, and `widgetHandler:DisownText()`. |
| `widgetHandler.mouseOwner` read or written | Use `widgetHandler:IsMouseOwner()` and `widgetHandler:DisownMouse()`. |
| `widgetHandler.configData` or `widgetHandler:SaveConfigData()` | Use the call-ins `widget:GetConfigData()` (return a table) and `widget:SetConfigData(data)`. |
| `widgetHandler.commands` | Use `widgetHandler:GetCommands()`. |
| `widgetHandler:EnableWidget`, `DisableWidget`, `ToggleWidget` and their `Raw` forms | Unsupported, with no replacement: user widgets have no allowed way to turn widgets on or off. Leave the call in place for older games (it now does nothing) and report the lost feature. If the widget turned off another widget that handles the same input, check which of the two now gets that input first (lower `layer` runs first) and describe the effect. |
| `widgetHandler:DeregisterGlobal(name)` for a global that another widget registered | Unsupported: it now returns false, because a widget can only deregister globals it registered itself. Report it. |
| `widgetHandler:FindWidget`, `knownWidgets`, `orderList`, `widgets`, `IsWidgetKnown` | Unsupported as a way to reach another widget. If the other widget publishes what you need in `WG` (section 3), use that first and keep the old code as the fallback; otherwise leave it, and report the degraded feature. |
| Any other real-handler member | Unsupported. Report it. |

### 2.2 actionHandler

`widgetHandler.actionHandler` has `AddAction(widget, cmd, func, data, types)`, `RemoveAction(widget, cmd, types)`, `AddSyncAction(widget, cmd, func, data)` and `RemoveSyncAction(widget, cmd)`. Call them with a colon, `widgetHandler.actionHandler:AddAction(self, ...)`; calling them with a dot shifts every argument. They keep working unchanged; the widget argument is ignored.

`actionHandler:KeyAction(...)` only passes on the actions `blueprint_next`, `blueprint_prev` and `buildfacing`, and only for now. Migrate those calls to `WG.cmd_blueprint` (section 3). Any other action passed to `KeyAction` is dropped with a one-time warning: report it as unsupported. Every other `actionHandler` member is unsupported.

### 2.3 Console commands and command buttons

User widgets have no allowed way to turn widgets on or off or to run code through the console. `Spring.SendCommands` drops, with a one-time warning, any command whose text contains one of these words, in any letter case and anywhere in the text, including `luaui ...`, `/...` and `bind ...` forms: `enablewidget`, `disablewidget`, `togglewidget`, `execute`, `keyload`, `keyreload`, `keysave`, `keybindingfile`, `factoryreset`, `userwidgets`, `runtests`, `runscenario`, and `option` as a whole word. The word `options` is not affected. Other commands in the same call are still sent. `Spring.SetConfigString("KeybindingFile", ...)` is refused the same way.

- A command that turns widgets on or off, runs code, or changes key binds is unsupported. Leave it for older games and report it.
- A harmless command that only contains one of those words by accident, such as chat text sent with `say`, is also dropped. Reword the literal text so it no longer contains the word.
- A command built from text that only exists at run time, such as a key binding the player saved, may contain one of those words. Leave it, and list it under Unsupported as an edge case with the condition that triggers it.

Entries appended to `widgetHandler.customCommands` in `CommandsChanged` still work, except that an entry whose `action`, `actions` or `params` contains one of those words is dropped. Entry keys are read in lowercase, as the engine reads them, so `Action` counts as `action`, and an entry with two keys that differ only in case is dropped with a warning. The append pattern `local cmds = widgetHandler.customCommands; cmds[#cmds + 1] = desc` works unchanged.

### 2.4 WG.options

Options added through `WG.options.addOption` or `addOptions` lose any `widget` field, and `WG.options.applyOptionValue` refuses options that turn a widget on or off. Everything else about custom options works, including `widgetname` for grouping and `WG.options.removeOptions`. If the widget relied on the `widget` field, report it as unsupported.

### 2.5 Environments: getfenv, setfenv and loading code

- `getfenv` returns the widget's own table wherever it would have returned LuaUI's global table or another widget's table. Code that used `getfenv(0)` or a high stack level to find globals must look them up in the widget's own environment or in `WG` instead.
- `setfenv` on a function that runs in LuaUI's global table or in another widget's table logs an error, leaves the environment unchanged and returns the function. `setfenv` on the widget's own functions, or on chunks it loaded, still works. Remove any `setfenv` aimed at foreign functions.
- `loadstring`, `loadfile` and `dofile` run the chunk in the environment of the code that loaded it, normally the widget's own table. Loading the widget's own data files this way is fine. To run a chunk in a separate table, pass it as `loadstring(text, name, env)` or call `setfenv(chunk, env)` on the result.
- Precompiled bytecode is refused with the message `bytecode unsupported`. Replace it with source.
- `VFS.Include`, `require` and `include` read the player's own files before the game's only for paths inside `LuaUI/`. Every other path reads from the game and map archives only. Called through `pcall` or as a tail call, the file runs in the widget's own table.
- `Script.LuaUI` only reaches globals that widgets registered with `RegisterGlobal`. Calls to the registered globals of game widgets work unchanged. Any other name is a do-nothing function, and `Script.LuaUI(name)` returns false.
- Assignments to undeclared globals still land in the widget's own table, as before.
- A copy of a game file placed in the player's data folder no longer replaces the game's own file for game code. A widget that patched the game that way is unsupported; report it.

### 2.6 debug

A user widget's `debug` table has only `traceback` and `getinfo`. Every other `debug` function is now a do-nothing function that returns nothing and logs one warning. Remove uses of them. `debug.getinfo` and `debug.traceback` in `xpcall` handlers keep working.

### 2.7 Reading and writing files

User widgets may only write inside `LuaUI/Config/` and `LuaUI/Widgets/`, and never to the widget handler's config, `LuaUI/Config/<Game.gameShortName>.lua`, to `LuaUI/Widgets/uikeys.txt`, or to `LuaUI/Config/keybind_profiles.json`. This applies to `io.open` in a write or append mode, `io.output`, `os.remove`, `os.rename`, `table.save`, `VFS.CompressFolder`, `Spring.CreateDir`, `gl.SaveImage` and `Spring.ExtractModArchiveFile`.

User widgets may only read loose files inside `LuaUI/`. This applies to `io.open` in a read mode, `io.input`, `io.lines`, `loadfile` and `dofile`. `VFS.LoadFile`, `FileExists`, `DirList`, `SubDirs`, `Include`, `require` and `include` still work for any path, but outside `LuaUI/` they see only the game and map archives, so a loose file there is not found. Files from the archives are always readable.

Paths are relative to the player's data folder, so a bare file name such as `"my_config.lua"` names a file in the data folder's root and is refused. `LuaUI/Config/` always exists, because the widget handler creates it at startup.

Paths are cleaned up first: backslashes become slashes, repeated slashes collapse and `.` components are dropped. These are refused: a NUL character, a colon, a `~`, a leading slash, a `..` component, and a name ending in a dot or space. A refused `io.open`, `os.remove` or `os.rename` returns `nil, "<path>: <reason>"`; a refused `io.output`, `io.input` or `Spring.CreateDir` returns `nil`; a refused `io.lines` returns an iterator that yields nothing; a refused `loadfile` returns `nil, "<path>: <reason>"`; a refused `dofile` raises that reason as an error; a refused `gl.SaveImage` or `Spring.ExtractModArchiveFile` returns `false`; a refused `table.save` or `VFS.CompressFolder` returns nothing. Every refusal logs an error.

When a widget saves outside the allowed folders, move the file into `LuaUI/Config/`. A user widget can no longer read the old location when it is outside `LuaUI/`, so a player's old settings are not carried over on a game version with the sandbox: report that as a loss. Keep the read of the old location as the fallback for older game versions, and only while the new file does not exist yet. The next save then writes the new file, so the old one is read at most once. Keep whatever the original loader returned on its early exits:

```lua
local CONFIG_FILE = "LuaUI/Config/my_widget_config.lua"
local LEGACY_CONFIG_FILE = "my_widget_config.lua"

local function loadConfig()
    local path = CONFIG_FILE
    if not VFS.FileExists(path) then
        -- TODO: Remove once widget distribution is stable post-migration.
        path = LEGACY_CONFIG_FILE
        if not VFS.FileExists(path) then return <the original early-return values> end
    end
    -- read path as before
end
```

Check that the widget actually saves at some point, for example in `Shutdown`; if it never saves on its own, say so in the report. The widget can no longer delete the old file, so a reset command that removes the config now removes only the new file; until the next save, an older game version reads the old file's settings once. Leave such a reset as it is and describe that effect in the report.

### 2.8 Unit orders

Unchanged by this migration: when a game disallows unit-control user widgets, `Spring.GiveOrder*` raises an error for user widgets. Do not route orders through other widgets, actions or command buttons to get around this. A widget built around giving orders is UNAFFECTED by this migration; mention the existing restriction under Notes.

### 2.9 Removed features

- `RmlUi` is nil in user widgets for now. A widget that already checks `RmlUi` before using it needs no change. If it indexes `RmlUi` without a check, add the check at the first use so the widget loads without its interface, and report the lost feature. A widget whose main purpose is an RmlUi interface is UNSUPPORTED.
- `socket` is nil in user widgets. Guard each use the same way and report the lost feature.
- `Spring.Start`, `Spring.Restart` and `Spring.Reload` log an error and return false. Leave the calls for older games and report them as unsupported.

## 3. Game APIs available for migration

Feature-detect every function you call, not just one of them, and keep the old path as the fallback.

| API | Use it for | Notes |
|---|---|---|
| `WG.cmd_blueprint.selectNextBlueprint()` | The `blueprint_next` keypress action | Returns true when it acted, which only happens while a blueprint is being placed. |
| `WG.cmd_blueprint.selectPrevBlueprint()` | The `blueprint_prev` keypress action | Same return value. |
| `WG.cmd_blueprint.rotateBlueprint(direction)` | The `buildfacing` keypress action with `inc` or `dec` | `direction` is `"inc"` or `"dec"`. Same return value. |
| `WG.gridmenu.changeQueueCount(factoryID, unitDefID, change)` | Telling the grid menu that a factory's queue changed without a build command it could see | `change` is signed: the sum of the counts the old code faked, negative for units removed. A faked right-click counted -1, with shift x5 and ctrl x20. Only applies when that factory is the builder the grid menu shows. Replaces calling the Grid menu widget's `UnitCommand` through `FindWidget`. |

When one of these returns false or nothing, do not fall back to the old path: the API runs the same code the old path reached, so the old path would not have acted either.

Example, replacing a faked blueprint key press:

```lua
local function triggerBlueprintAction(action, extra)
    -- TODO: Remove once widget distribution is stable post-migration.
    local api = WG.cmd_blueprint
    if api and api.selectNextBlueprint and api.selectPrevBlueprint and api.rotateBlueprint then
        if action == "blueprint_next" then
            return api.selectNextBlueprint()
        elseif action == "blueprint_prev" then
            return api.selectPrevBlueprint()
        elseif action == "buildfacing" then
            return api.rotateBlueprint(extra)
        end
    end
    -- old KeyAction path unchanged below
end
```

## 4. Check your work

1. Compile every `.lua` file in the widget's folder, changed or not, for example with `luac -p` or by calling `loadstring` on its text in a Lua 5.1 interpreter. BAR runs Lua 5.1 with 32-bit floats, so do not use Lua 5.2+ syntax such as `goto`, `//` or `<const>`.
2. Run the searches from section 1 again and confirm every remaining hit is either allowed or listed as unsupported in your report.
3. For each new API call, confirm the feature detection checks every function you call, so that an older game without them takes the old path instead of calling nil.
4. Confirm the diff touches only the lines you meant to change and keeps the file's line endings.

## 5. Report

Write one report per widget as plain text, not inside a code fence, in this shape:

```text
Widget: <folder id> (<GetInfo name>)
Status: UNAFFECTED | MIGRATED | MIGRATED WITH LOSSES | UNSUPPORTED
Changes:
  - <file>:<line or first-last> <what was there> -> <what it is now> (<section of this guide>)
Unsupported:
  - <file>:<line> <feature> - <why nothing allowed replaces it> - <game API that would be needed, if any>
Checked and unaffected:
  - <file>:<line> <hit> - <why it is fine>
Notes:
  - <anything else worth knowing: unrelated problems, existing restrictions, effects of lost features>
Compatibility: <how the widget behaves on game versions before this change>
Verification: <what you compiled or ran>
```

- Line numbers refer to the file after your edit. Give a range for an inserted block.
- Write `- none` under a heading that has no entries.
- A line whose behavior changed because of an edit elsewhere goes under "Checked and unaffected", with the reason.
- For an UNAFFECTED widget, write `Compatibility: unchanged`.

Choose the status by what the player keeps, whether or not you edited anything:

- UNAFFECTED: every feature works as before, and nothing needed a change.
- MIGRATED: you made changes, and every feature still works.
- MIGRATED WITH LOSSES: some feature is gone or degraded, but the widget's main purpose still works.
- UNSUPPORTED: the widget's main purpose depends on something no longer allowed, such as turning other widgets on or off, or showing an RmlUi interface.

A loss that only happens under an unusual condition, such as a player's own key binding containing a blocked word, does not change the status; list it under Unsupported with the condition.
