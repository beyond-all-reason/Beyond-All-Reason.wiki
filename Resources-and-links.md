# Table Of Contents:

***

1. [BAR Offline LAN](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Resources-and-links#BAR-Offline-LAN)
1. [Software/Game-Documentation](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Resources-and-links#softwaregame-documentation)
2. [Performance Profiling](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Resources-and-links#performance-profiling)
3. [Modeling](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Resources-and-links#modeling)
4. [Animation](https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Resources-and-links#animation)

***

<br><br><br>

***

## BAR Offline LAN

- BAR LAN setup guides:<br>
    https://github.com/Yaribz/SPADS/wiki#beyond-all-reason-specific

<br><br>

***

## Software/Game Documentation:

- [Recoil documentation](https://beyond-all-reason.github.io/RecoilEngine/guides)
- [Old spring gamedev references](https://springrts.com/wiki/Gamedev:Main)
- [Old Spring Lua documentation](https://springrts.com/wiki/Lua:Main)
- [Campaign documentation](https://docs.google.com/spreadsheets/d/1pE9qlWpst1b6GjsU08VbogjvuD7GwDkKm-VTIuuap8A/edit#gid=499140755)

<br><br>

***

## Performance Profiling

### Gadget Profiling

- For Gadget (and engine) Profiling you can use Tracy and Tracy Zones, see:<br>
    https://github.com/beyond-all-reason/RecoilEngine/wiki/Tracy-Profiling <br>
- (Not Recommended) Alternatively, If you wish to avoid using Tracy,<br>
    you may consider calling into unsynced and have unsynced time and log, see:<br>
    https://springrts.com/wiki/Lua_sync_to_unsync

### Widget and Unsynced Gadget Profiling

- For Widgets we have a Profiler Widget, to acess it:

    1\. open the widgets menu: `/widgetselector`, or /F11 if you have previously used the widget selector<br>
    2\. Find Widget Profiler and/or Profiler Histograms

- Alternatively, you can use the GetTimer or GetTimerMicros to measure time to complete of the function
    <details>

    <summary><b>[EXPAND]</b> Sample Code with GetTimer/GetTimerMicors</summary>

    Code Written by Badosu:

    ```lua
    -- Get the timer
    local spGetTimer = Spring.GetTimer
    
    -- Try to swap the timer for a more accurate one
    local highres = nil
    if Spring.GetTimerMicros and  Spring.GetConfigInt("UseHighResTimer", 0) == 1 then
    	spGetTimer = Spring.GetTimerMicros
    	highres = true
    end
    
    function widget:Update()
    	local startTimer = spGetTimer()
    
    	update()
    
    	Spring.Echo('Update time:', Spring.DiffTimers(spGetTimer(), startTimer, nil, highres))
    end
    
    ```
    
    </details>

<br><br>

***

## Modeling

- Blender Plugin for Import/Export of S3O:<br>
    https://github.com/ChrisFloofyKitsune/s3o-blender-tools/tree/main?tab=readme-ov-file#install-instructions
- Blender Unit Making Template (~500MB):<br>
    https://mega.nz/file/bIxSHRBI#ihBXd27YbGVWFkM8edpbZ-1L351Me9VgbWKXXl4HAM0
- Old Conveter Obj2S3O:<br>
    https://github.com/beyond-all-reason/OBJ2S3O

<br><br>

***

## Animation

### Code editing:

- Code Compiler:<br>
    https://github.com/beyond-all-reason/BARScriptCompiler
- VSCode bos Syntax Highligh:<br>
    https://marketplace.visualstudio.com/items?itemName=chesiren.bos-language-support

### Documentation:

- Code Doc, COB Animations (Antiquated):<br>
    https://springrts.com/wiki/Gamedev:Main#Animation_of_units
- Video Guide:<br>
    https://www.youtube.com/watch?v=DaMLNfOR6KU&feature=youtu.be 
- Walking Animations / Inverse Kinematics:<br>
    https://docs.google.com/document/d/1-oMLkWHBhfN6a3a5aEZU6X02lY4aZE52nZRtrvIe4cM/edit?pli=1&tab=t.0#heading=h.1inhxwxdpmtt

<br><br>
