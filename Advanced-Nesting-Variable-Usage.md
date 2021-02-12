
```ini
[Variables]
VAR=0
```
> `#VAR#` Normal variables syntax to be referenced  
> `[#VAR]` Nested variables syntax to be referenced  

> [Variables](https://docs.rainmeter.net/manual/variables/) - Rainmeter Docs  
> [Nesting Variables](https://docs.rainmeter.net/manual/variables/nesting-variables/) - Rainmeter Docs  

***

### Nesting Variables in a [Rainmeter] section  

<img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/DynamicVariables.0.png" alt="left" align="left" width="160" height="40">  
Skin: Change the font size by scrolling the mouse wheel button.  

```
```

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
</details>

***

### !SetVariable and Nesting Variables  

<img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/SetVariable.NestedVariables.png" alt="left" align="left" width="60" height="40">  
Skin: Left-click to toggle OFF/ON status. The status is saved by `!WriteKeyValue` bang.

```
```

<details><summary>!SetVariable and Variable</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1

[Variables]
TOGGLE_STATE=0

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
LeftMouseUpAction=[!SetVariable TOGGLE_STATE "(1-#TOGGLE_STATE#)"][!WriteKeyValue Variables TOGGLE_STATE "(1-#TOGGLE_STATE#)"][!UpdateMeasure MeasureToggle]
```
</details>

<details><summary>!SetVariable and Nesting Variable</summary>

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

Sets a new value by `!SetVariable` bang and the new value can be resolved by using `[#TOGGLE_STATE]` (Nestede Variable) in the same Action.
</details>
