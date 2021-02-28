### Topics  

* [How to reduce a cpu and memory usage of Rainmeter skins](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Reduce-a-cpu-and-memory-usage)  
* [Sections load order on Skin load](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Sections-load-order-on-Skin-load)  
* [Advanced Usage of Nesting Variables](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Advanced-Usage-of-Nesting-Variables)  
* [Some Rainmeter Skin codes](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Some-Rainmeter-Skin-codes)  
* [What is the best Regular expressions for WebaParser measure to fetch a whole contents?](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-RegExp)  
* [WebParser measure and curl.exe features comparation](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-v.s.-curl.exe)  

***

```ini
[Variables]
VAR=0
```
> `#VAR#` Normal variables syntax to be referenced  
> `[#VAR]` Nested variables syntax to be referenced  

> [Variables](https://docs.rainmeter.net/manual/variables/), [Nesting Variables](https://docs.rainmeter.net/manual/variables/nesting-variables/) - Rainmeter Docs  

***

### Nesting Variables in a [Rainmeter] section  

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/DynamicVariables.0.png)
Skin: Changing the font size by scrolling the mouse wheel button.  

<details><summary>Variables in the Meter.</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1

[Variables]
FONT_SIZE=20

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

There are **`#FONT_SIZE#`** in the Mouse Actions. **`DynamicVariables=1`** is defined to the Meter.  
**This code works.**  
</details>


<details><summary>Variables in the [Rainmeter] section</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1
MouseScrollDownAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#-1,10,48))"][!UpdateMeter MeterGreeting][!Redraw]
MouseScrollUpAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#+1,10,48))"][!UpdateMeter MeterGreeting][!Redraw]

[Variables]
FONT_SIZE=20

[MeterGreeting]
Meter=String
Text=Hello World
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=#FONT_SIZE#
SolidColor=00000001
DynamicVariables=1
```

The variables in the [Rainmeter] section can not be resolved dynamically.  
**This code doesn't work.**  
> The following are sections where dynamic variables cannot be used:  
> [Rainmeter] [Variables] [Metadata] etc. `Rainmeter Docs`  
</details>

<details><summary>Nesting Variables in the [Rainmeter] section</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1
;MouseScrollDownAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#-1,10,48))"][!UpdateMeter MeterGreeting][!Redraw]
MouseScrollDownAction=[!SetVariable FONT_SIZE "(Clamp([#FONT_SIZE]-1,10,48))"][!UpdateMeter MeterGreeting][!Redraw]
;MouseScrollUpAction=[!SetVariable FONT_SIZE "(Clamp(#FONT_SIZE#+1,10,48))"][!UpdateMeter MeterGreeting][!Redraw]
MouseScrollUpAction=[!SetVariable FONT_SIZE "(Clamp([#FONT_SIZE]+1,10,48))"][!UpdateMeter MeterGreeting][!Redraw]

[Variables]
FONT_SIZE=20

[MeterGreeting]
Meter=String
Text=Hello World
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=#FONT_SIZE#
SolidColor=00000001
DynamicVariables=1
```
**BEFORE:** **`#FONT_SIZE#`**  
**AFTER:** **`[#FONT_SIZE]`**  
**This code works.**  
> when the Nesting Variables syntax is used in bangs, the values are always dynamically resolved when they are used, including in the [Rainmeter] section of the skin. `Rainmeter Docs` 

> [MouseScrollDownAction](https://docs.rainmeter.net/manual/mouse-actions/#MouseScrollDownAction), [MouseScrollUpAction](https://docs.rainmeter.net/manual/mouse-actions/#MouseScrollUpAction) - Rainmeter Docs  

See also: [!SetOption bang and avoid using `DynamicVariables=1`](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Reduce-a-cpu-and-memory-usage#use-a-dynamicvariables1-only-when-necessary)  
</details>

***

### !SetVariable and Nesting Variables  

<details><summary>Mouse Action</summary>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/SetVariable.NestedVariables.png) 
Skin: Left-click to toggle the OFF/ON status. The status is saved by `!WriteKeyValue` bang.

```ini
[Rainmeter]
Update=-1
AccurateText=1

[Variables]
TOGGLE_STATE=1

[MeasureToggle]
Measure=String
IfCondition=0=#TOGGLE_STATE#
IfTrueAction=[!SetOption MeterState Text "OFF"]
IfFalseAction=[!SetOption MeterState Text "ON"]
OnUpdateAction=[!UpdateMeter MeterState][!Redraw]
DynamicVariables=1

[MeterState]
Meter=String
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
;LeftMouseUpAction=[!SetVariable TOGGLE_STATE "(1-#TOGGLE_STATE#)"][!WriteKeyValue Variables TOGGLE_STATE "(1-#TOGGLE_STATE#)"][!UpdateMeasure MeasureToggle]
LeftMouseUpAction=[!SetVariable TOGGLE_STATE "(1-#TOGGLE_STATE#)"][!WriteKeyValue Variables TOGGLE_STATE "[#TOGGLE_STATE]"][!UpdateMeasure MeasureToggle]
```

**BEFORE:** `[!WriteKeyValue Variables TOGGLE_STATE "(1-#TOGGLE_STATE#)"]`  
**AFTER:** `[!WriteKeyValue Variables TOGGLE_STATE "[#TOGGLE_STATE]"]`  

Sets a new value by `!SetVariable` bang and the new value can be resolved by using `[#TOGGLE_STATE]` (Nested Variable) in the same Action.

> [IfConditions](https://docs.rainmeter.net/manual/measures/general-options/ifconditions/), [!SetVariable](https://docs.rainmeter.net/manual/bangs/#SetVariable), [!WriteKeyValue](https://docs.rainmeter.net/manual/bangs/#WriteKeyValue), [LeftMouseUpAction](https://docs.rainmeter.net/manual/mouse-actions/#LeftMouseUpAction) - Rainmeter Docs  

</details>

<details><summary>Context Menu</summary>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/SetVariable.NestedVariables.ContextMenu.png) 
Skin: Changing a scale factor of the font size with context menu.

```ini
[Rainmeter]
Update=-1
AccurateText=1
ContextTitle=Scale Factor (#SCALE_FACTOR#)
ContextAction=[]
ContextTitle2=-
ContextAction2=[]
ContextTitle3=1
ContextAction3=[!SetVariable SCALE_FACTOR 1]#ACTIONS1#
ContextTitle4=2
ContextAction4=[!SetVariable SCALE_FACTOR 2]#ACTIONS1#
ContextTitle5=3
ContextAction5=[!SetVariable SCALE_FACTOR 3]#ACTIONS1#
ContextTitle6=-
ContextAction6=[]
ContextTitle7=Skin menu...
ContextAction7=[!SkinMenu]
ContextTitle8=&Edit skin
ContextAction8=[!EditSkin]
ContextTitle9=&Refresh skin
ContextAction9=[!Refresh]
ContextTitle10=&Unload skin
ContextAction10=[!DeactivateConfig]
RightMouseUpAction=[!SkinCustomMenu]

[Variables]
SCALE_FACTOR=1
FONT_SIZE=20
ACTIONS1=[!SetOption MeterString1 FontSize "(#FONT_SIZE#*[#*SCALE_FACTOR*])"][!UpdateMeter MeterString1][!Redraw]

[MeterString1]
Meter=String
Text=Right-Click
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=#FONT_SIZE#
SolidColor=00000001
```

`[#*SCALE_FACTOR*]` Escaping Variable

> [Context options](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Context), [!SkinCustomMenu](https://docs.rainmeter.net/manual/bangs/#SkinCustomMenu), [Escaping Variables](https://docs.rainmeter.net/manual/variables/#Escape) - Rainmeter Docs  

</details>