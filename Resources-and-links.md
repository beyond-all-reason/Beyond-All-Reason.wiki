# Table Of Contents:

***
<!-- TODO: Figure out better grouping / layout or if one is needed -->
1. [For Users](#forUsers)
    - [BAR Offline LAN](#BAR_LAN)
    - [BAR Website](#BAR_Website)
    - [BAR Discord](#BAR_Discord) - Where we all communicate both offically and unofficially
1. [Software/Game-Documentation](#SOFTWARE)
    - [+Game Design Document](#GDT)
2. [Testing & Performance Profiling](#PERF)
5. [Art, Promotion, Content Creation](#ART)
    - [BAR Promo Kit](#BAR_PROMO)
    - [Green Screen](#GREEN)
3. [Modeling](#3D)
4. [Animation](#ANIM)

***

<br><br><br><br><br><br>

***

<a name="forUsers"></a>
## For Users

<a name="BAR_LAN"></a>
### BAR Offline LAN
- For setting up BAR multiplayer see the following BAR LAN setup guides:<br>
    https://github.com/Yaribz/SPADS/wiki#beyond-all-reason-specific

<a name="BAR_Website"></a>
### Offical BAR Website
https://www.beyondallreason.info/

<a name="BAR_Discord"></a>
### Offical BAR Discord
- This is where our community is, and where we are, for we are a part of our community and playerbase. <br>
    You are most likely to get help of whatever varity you may need here, ranging from game issues, to getting guidance on contributing to the project. <br>
    https://discord.gg/beyond-all-reason <br>

***

<br><br><br><br><br><br>

***

<a name="SOFTWARE"></a>
## Software/Game Documentation:

### Code Documentation
- [Recoil documentation](https://beyond-all-reason.github.io/RecoilEngine/guides)
- [Old spring gamedev references](https://springrts.com/wiki/Gamedev:Main)
- [Old Spring Lua documentation](https://springrts.com/wiki/Lua:Main)

### General Code Information
- [Campaign documentation](https://docs.google.com/spreadsheets/d/1pE9qlWpst1b6GjsU08VbogjvuD7GwDkKm-VTIuuap8A/edit#gid=499140755)
- [Code Quality Standards](https://docs.google.com/document/d/1aNethH48OPHycJgDBveIusOv2OrKMxNGF36dnwaZtwg/edit?usp=sharing)
<a name="GDT"></a>
- [Game Design Team Document](https://docs.google.com/document/d/1XdTLPgvAr7e1_PKf536Qomsa-3Mj67FVYRBBoK3oINg)

***

<br><br><br><br><br><br>

***

<a name="PERF"></a>
## Testing Performance Profiling

### Testing & Framework / Documentation
- https://github.com/beyond-all-reason/Beyond-All-Reason/wiki/Writing-tests-for-the-test-runner

### A Study on Lua Performance
- https://springrts.com/wiki/Lua_Performance <br>
    It compares several methods of doing the same thing providing what is the fastest.<br>
    For those who don't understand it, bigger number worse, slower.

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

***

<br><br><br><br><br><br>

***

<a name="ART"></a>
## Art, Promotion, Content Creation

<a name="BAR_PROMO"></a>
### Promo Kit
- High Quality Screenshots, Renders, Game Logo(s), and many other assets you may wish for when making a Video about BAR <br>
    https://drive.google.com/drive/folders/1oT_PVzho0Y5K2v_611K9bPAAg1dwMqCF
<a name="GREEN"></a>
### Green Screen Effect
- For when you wish to take screenshots of things without the background. <br>
    https://gist.github.com/Beherith/07f2f44e6593009b90ccefd97abd4760

***

<br><br><br><br><br><br>

***

<a name="3D"></a>
## Modeling

- Blender Plugin for Import/Export of S3O:<br>
    https://github.com/ChrisFloofyKitsune/s3o-blender-tools/tree/main?tab=readme-ov-file#install-instructions
- Blender Unit Making Template (~500MB):<br>
    https://mega.nz/file/bIxSHRBI#ihBXd27YbGVWFkM8edpbZ-1L351Me9VgbWKXXl4HAM0
- Old Conveter Obj2S3O:<br>
    https://github.com/beyond-all-reason/OBJ2S3O
- Art Direction and Refrance: <br>
    https://www.figma.com/file/aKpoYwJnOfGzOQ0JfkdBOaTm/BAR_units?type=design&node-id=0-1&mode=design&t=atbukbPglrxlypyv-0

***

<br><br><br><br><br><br>

***

<a name="ANIM"></a>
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

***

<br><br><br><br><br><br>
