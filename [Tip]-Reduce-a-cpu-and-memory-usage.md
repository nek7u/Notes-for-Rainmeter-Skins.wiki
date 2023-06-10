## How to reduce a cpu and memory usage of Rainmeter skins. - Staying calm -  
**Something about Rainmeter skins for creators, who knows how to write a basic skin codes.**

* [Defines a skin update interval](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/%5BTips%5D-Reduce-a-cpu-and-memory-usage#defines-a-skin-update-interval)  
* [Defines a `DefaultUpdateDivider=-1`](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/%5BTips%5D-Reduce-a-cpu-and-memory-usage#defines-a-defaultupdatedivider-1)  
* [Avoid using `DynamicVariables=1` and `MeasureName` option on an Image Meter](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/%5BTips%5D-Reduce-a-cpu-and-memory-usage#avoid-using-dynamicvariables1-and-measurename-option-on-an-image-meter)
* [Use a `DynamicVariables=1` only when necessary](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/%5BTips%5D-Reduce-a-cpu-and-memory-usage#use-a-dynamicvariables1-only-when-necessary)  
* [Disable the Script measure if possible](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/%5BTips%5D-Reduce-a-cpu-and-memory-usage#disable-the-script-measure-if-possible)  
* Remove the unnecessary `measures` and `meters`  
* Don't load a lot of high resolution images.  

***

### Defines a skin update interval
```ini
[Rainmeter]
Update=1000
```
Default value `1000` (milliseconds, 1000ms = 1sec)  

|Update (ms)　　|UpadateDivider<br />(core measure)|Skin Type|
|:---:|:-:|------|
|-1|-|lanuncher, static panel, static wallpaper, image viewer, search box, volume controller|
|16~100|1|audio visualizer, accurate clock with (milli)seconds|
|<1000|-|
|1000|1|clock, calendar, audio player|
|1000|2|cpu usage, gpu usage|
|1000|5|memory usage, network stats|
|1000|10|disk usage|
|60000|10|weather, rss feed (`UpdateRate=10` to WebParser measure)|

> [Update](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Update) - Rainmeter Docs  
> **[How a skin is updated](https://forum.rainmeter.net/viewtopic.php?t=34774)** - Rainmeter Forum, [void Skin::Update(bool refresh)](https://github.com/rainmeter/rainmeter/blob/master/Library/Skin.cpp#L3124) - Github Rainmeter Skin.cpp  
> [About a `Update=1000`](https://forum.rainmeter.net/viewtopic.php?t=28548#p148890) - Rainmeter Forum  


<details><summary>Advanced - External actions</summary>

　  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/external_actions.png)
</details>

***

### Defines a `DefaultUpdateDivider=-1`
```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
```

Rainmeter skins are defined a `Update=1000` `DefaultUpdateDivider=1` by default.  
This means that all measures and meters are updating once every 1 second.  
<details><summary>code</summary>

```ini
[Rainmeter]
Update=1000

[MeasureCalc]
Measure=Calc

[MeasureString]
Measure=String

[MeterText]
Meter=String
Text=Something
```
**is equal to**

```ini
[Rainmeter]
Update=1000

[MeasureCalc]
Measure=Calc
UpdateDivider=1

[MeasureString]
Measure=String
UpdateDivider=1

[MeterText]
Meter=String
Text=Something
UpdateDivider=1
```

</details>

To change this behavior, defines a **`DefaultUpdateDivider=-1`** in the [Rainmeter] section, and defines a **`UpdateDivider=1`** to the core measure.  

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/DefaultUpdateDivider.Clock.png)
Skin: Digital clock

ONLY 1 measure: [MeasureTime] requires to be defined the **`UpdateDivider=1`**  

> All measures and meters are only updated once when the skin is loaded or refreshed by [Rainmeter] section **`DefaultUpdateDivider=-1`** `Rainmeter Docs`  

```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
AccurateText=1

[MeasureTime]
Measure=Time
Format=%H:%M
OnChangeAction=[!UpdateMeter "MeterTime"]
UpdateDivider=1
;; Update every 1 second.

[MeterTime]
Meter=String
MeasureName=MeasureTime
Text=%1
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=24
SolidColor=00000001
;; Update every 60 seconds.
```

> [DefaultUpdateDivider](https://docs.rainmeter.net/manual/skins/rainmeter-section/#DefaultUpdateDivider), [OnChangeAction](https://docs.rainmeter.net/manual/measures/general-options/#OnChangeAction), [Time measure Format Codes](https://docs.rainmeter.net/manual/measures/time/#FormatCodes) - Rainmeter Docs  

***
### Avoid using `DynamicVariables=1` and `MeasureName` option on an Image Meter
```ini
[Rainmeter]
Update=1000
;DefaultUpdateDivider=-1
AccurateText=1

[MeterImage]
Meter=Image
ImageName=off.png
DynamicVariables=1
```
This code cause Rainmeter.exe to access the same image file every 1 second. It is wasting computer resources.  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/ImageMeterDynamicVariables.png)  
> [Process Monitor](https://docs.microsoft.com/en-us/sysinternals/downloads/procmon) by Sysinternals(Microsoft)  

The result is the same as the code above.  
```ini
[Rainmeter]
Update=1000
;DefaultUpdateDivider=-1
AccurateText=1

[MeasureString]
Measure=String
String=off.png

[MeterImage]
Meter=Image
MeasureName=MeasureString
;ImageName=off.png
;DynamicVariables=1
```  
> If you are "binding" a measure to a meter with the MeasureName option, you don't need either [] or DynamicVariables. - Rainmeter Docs  

> Note: When ImageName is hard-coded with an image file name, the image will be loaded and "cached", to avoid reloading the image from disk on every meter update. If there is an external process that is changing the image file, while leaving the name the same, use DynamicVariables=1 on the meter to force the image to be reloaded from disk on every meter update. [Image Meter ImageName](https://docs.rainmeter.net/manual/meters/image/#ImageName) - Rainmeter Docs  

***
### Use a `DynamicVariables=1` only when necessary

> When a meter or measure has dynamic variables enabled, Rainmeter uses marginally more processor power. --snip-- , it is recommended to use dynamic variables only when necessary, and use alternatives such as !SetOption in other cases. - Rainmeter Docs

> [Dynamic Variables](https://docs.rainmeter.net/manual/variables/#DynamicVariables), [Dynamic Cheat Sheet](https://docs.rainmeter.net/tips/dynamiccheatsheet/) - Rainmeter Docs  

<details><summary>1. Using a !SetOption bang</summary>

　  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/DynamicVariables.0.png)
Skin: Changing the font size by scrolling the mouse wheel button.  

#### BEFORE: with `DynamicVariables=1`

```ini
[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

[Variables]
FONT_SIZE=24

[MeterGreeting]
Meter=String
Text=Hello World
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=#FONT_SIZE#
SolidColor=00000001
MouseScrollDownAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#-1,10,48))"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseScrollUpAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#+1,10,48))"][!UpdateMeter #CURRENTSECTION#][!Redraw]
DynamicVariables=1
```

#### AFTER: use !SetOption bang to modify the FontSize
```ini
[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

[Variables]
FONT_SIZE=24

[MeterGreeting]
Meter=String
Text=Hello World
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=#FONT_SIZE#
SolidColor=00000001
MouseScrollDownAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#-1,10,48))"][!SetOption #CURRENTSECTION# FontSize "[#FONT_SIZE]"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseScrollUpAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#+1,10,48))"][!SetOption #CURRENTSECTION# FontSize "[#FONT_SIZE]"][!UpdateMeter #CURRENTSECTION#][!Redraw]
;DynamicVariables=1
```

> `Clamp(x, low, high)`: Restricts value x to low and high limits.  
> [!SetOption](https://docs.rainmeter.net/manual/bangs/#SetOption), [!SetOption Guide](https://docs.rainmeter.net/tips/setoption-guide/) - Rainmeter Docs  

> A measure has `Initialize()` `Reload()` `Update()` `Finalize()` in the source code. `DynamicVariables=1` causes both `Reload()` and `Update()` to be run on each update, instead of just Update().  
> What !SetOption does is in effect set DynamicVariables=1 on the measure or meter for the next update, then it is turned back off again. [Rainmeter - Forum](https://forum.rainmeter.net/viewtopic.php?t=31266&hilit=DynamicVariables#p158648)  
> Tips: Force a measure or meter to resolve and re-read the option values at the next update, `[!SetOption SomeSection DynamicVariables 0]` [Rainmeter - Forum](https://forum.rainmeter.net/viewtopic.php?t=31266&start=10&hilit=!SetOption#p158668)  

</details>

<!--
<details><summary>2. Defines a MeasureName option to the meter</summary>

　  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/DynamicVariables.MeasureName.1.png)
Skin: Displays a counter value of the skin.  

#### BEFORE: with `DynamicVariables=1`

```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
AccurateText=1

[MeasureCounter]
Measure=Calc
Formula=Counter
OnChangeAction=[!UpdateMeter "MeterCounter"]
UpdateDivider=1

[MeterCounter]
Meter=String
Text=[MeasureCounter]
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=24
SolidColor=00000001
DynamicVariables=1
```
> Section variables are always dynamic. DynamicVariables=1 will always be needed on a measure or meter section where the variable is used in an option value. `Rainmeter Docs`  


#### AFTER: difines a `MeasureName` option to the meter.

```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
AccurateText=1

[MeasureCounter]
Measure=Calc
Formula=Counter
OnChangeAction=[!UpdateMeter "MeterCounter"]
UpdateDivider=1

[MeterCounter]
Meter=String
MeasureName=MeasureCounter
Text=%1
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=24
SolidColor=00000001
;DynamicVariables=1
```
> If you are "binding" a measure to a meter with the MeasureName option, you don't need either [] or DynamicVariables.  
> Counter: The number of update cycles from the time the skin is loaded. `Rainmeter Docs`  

> [MeasureName](https://docs.rainmeter.net/manual/meters/general-options/#MeasureName) - Rainmeter Docs 
</details>
-->

<details><summary>2. Force dynamically resolve the variables at the next measure or meter update.</summary>

　  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/DynamicVariables.1time.png)
Skin: Lock/Unlock the skin (Draggable or not) by context menu.  

#### BEFORE: with `DynamicVariables=1`

```ini
[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=#MENU1#
ContextAction=[!WriteKeyValue Variables LOCK_SKIN (1-#LOCK_SKIN#)][!SetVariable LOCK_SKIN (1-#LOCK_SKIN#)][!UpdateMeasure msAction_LOCK_SKIN]
ContextTitle2=-
ContextAction2=[]
ContextTitle3=Skin menu...
ContextAction3=[!SkinMenu]
ContextTitle4=&Edit skin
ContextAction4=[!EditSkin]
ContextTitle5=&Refresh skin
ContextAction5=[!Refresh]
ContextTitle6=&Unload skin
ContextAction6=[!DeactivateConfig]
RightMouseUpAction=[!SkinCustomMenu]

[Variables]
LOCK_SKIN=0

[msAction_LOCK_SKIN]
Measure=String
IfCondition=1=#LOCK_SKIN#
IfTrueAction=[!Draggable 0][!SetVariable MENU1 "&Lock the skin [\x2714]"]
IfFalseAction=[!Draggable 1][!SetVariable MENU1 "&Lock the skin"]
DynamicVariables=1

[MeterString]
Meter=String
Text=Right-click
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
```

#### AFTER: `[!SetOption measure/meter DynamicVariables 0]`

```ini
[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=#MENU1#
;ContextAction=[!WriteKeyValue Variables LOCK_SKIN (1-#LOCK_SKIN#)][!SetVariable LOCK_SKIN (1-#LOCK_SKIN#)][!UpdateMeasure msAction_LOCK_SKIN]
ContextAction=[!WriteKeyValue Variables LOCK_SKIN (1-#LOCK_SKIN#)][!SetVariable LOCK_SKIN (1-#LOCK_SKIN#)][!SetOption msAction_LOCK_SKIN DynamicVariables 0][!UpdateMeasure msAction_LOCK_SKIN]
ContextTitle2=-
ContextAction2=[]
ContextTitle3=Skin menu...
ContextAction3=[!SkinMenu]
ContextTitle4=&Edit skin
ContextAction4=[!EditSkin]
ContextTitle5=&Refresh skin
ContextAction5=[!Refresh]
ContextTitle6=&Unload skin
ContextAction6=[!DeactivateConfig]
RightMouseUpAction=[!SkinCustomMenu]

[Variables]
LOCK_SKIN=0

[msAction_LOCK_SKIN]
Measure=String
IfCondition=1=#LOCK_SKIN#
IfTrueAction=[!Draggable 0][!SetVariable MENU1 "&Lock the skin [\x2714]"]
IfFalseAction=[!Draggable 1][!SetVariable MENU1 "&Lock the skin"]
;DynamicVariables=1

[MeterString]
Meter=String
Text=Right-click
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
```

> [!Draggable](https://docs.rainmeter.net/manual/bangs/#Draggable) - Rainmeter Docs  
> [force a one-time dynamic reading of options](https://forum.rainmeter.net/viewtopic.php?t=31266&start=10#p158668) - Rainmeter Forum  

</details>


***

### Disable the Script measure if possible

```ini
[MeasureScript]
Measure=Script
ScriptFile=#@#Script.lua
Disabled=1
;Paused=1
;UpdateDivider=-1
```

**Q. In what cases can it be disabled or paused?**  
**A.** If there is not a `function Update()` in the Script.lua, it can be disabled the Script measures.  
`function Initialize()` will be executed once when the skin is loaded or refreshed,  
and other functions are executabled when called, even if the Script measure is disabled.

```lua
-- Script.lua

function Initialize()
  SKIN:Bang('!Log', 'Hello World', 'Debug')
end
-- `SKIN INITIALIZE`. Initialize() will be executed after Variables are defined while the skin is loading.

-- function Update()
-- end
-- `SCRIPT MEASURE UPDATE`. Update() will be executed while the script measure is updating.
```

Setting a measure `UpdateDivider=-1`, it will be updated once when the skin is loaded or refreshed.  
Setting a measure `Disabled=1` or `Paused=1`, it doesn't be updated.  

> [Script measure](https://docs.rainmeter.net/manual/measures/script/), [Lua Scripting](https://docs.rainmeter.net/manual/lua-scripting/) - Rainmeter Docs  

***
