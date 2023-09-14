## Toggle numbers
Skin: Toggle numbers by scrolling the mouse wheel.  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/ToggleN.png) 
<details><summary>Code</summary>

<p><br></p>

```ini
[Rainmeter]
Update=-1
AccurateText=1

[Variables]
VAR01=0
VAR03=0
VAR14=1

[Style1]
X=4R
W=40
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=EFEFEFFF
StringAlign=Center

; Toggle 0..1
[MeterToggle01]
Meter=String
Text=#VAR01#
X=20
MeterStyle=Style1
ToolTipText=0..1
MouseScrollDownAction=[!SetVariable VAR01 "(1-#VAR01#)"][!SetOption #CURRENTSECTION# Text "[#VAR01]"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseScrollUpAction=[!SetVariable VAR01 "(1-#VAR01#)"][!SetOption #CURRENTSECTION# Text "[#VAR01]"][!UpdateMeter #CURRENTSECTION#][!Redraw]

; Loop 0..1..2..3
[MeterToggle03]
Meter=String
Text=#VAR03#
MeterStyle=Style1
ToolTipText=0..3
MouseScrollDownAction=[!SetVariable VAR03 "((0=#VAR03#)?3:(#VAR03#-1))"][!SetOption #CURRENTSECTION# Text "[#VAR03]"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseScrollUpAction=[!SetVariable VAR03 "((3=#VAR03#)?0:(#VAR03#+1))"][!SetOption #CURRENTSECTION# Text "[#VAR03]"][!UpdateMeter #CURRENTSECTION#][!Redraw]

; Loop 1..2..3..4
[MeterToggle14]
Meter=String
Text=#VAR14#
MeterStyle=Style1
ToolTipText=1..4
MouseScrollDownAction=[!SetVariable VAR14 "((1=#VAR14#)?4:(#VAR14#-1))"][!SetOption #CURRENTSECTION# Text "[#VAR14]"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseScrollUpAction=[!SetVariable VAR14 "((4=#VAR14#)?1:(#VAR14#+1))"][!SetOption #CURRENTSECTION# Text "[#VAR14]"][!UpdateMeter #CURRENTSECTION#][!Redraw]

```

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>



## Context menus
Skin: Custom context menus for skin and meters. It can have sub-menus.  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/menudemo.gif)  

Download: 📦 [ContextMenus.Demo.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-09-14/ContextMenus.Demo.rmskin) (3 KB, GitHub.com)
<details><summary>Code</summary>

<p><br></p>

```cmd
ContextMenus.Demo
│  Skin.ini
└─@Contexts
        Icon1.inc
        Icon2.inc
        Menu.ini
```
**Skin.ini**
```ini
[Variables]
ACT1=[!SetVariable INC "#ROOTCONFIGPATH#@Contexts\[#*CURRENTSECTION*].inc"]
ACT2=[!DeactivateConfigGroup "#ROOTCONFIG#\@Contexts"][!WriteKeyValue Rainmeter @Include "[#*INC*]" "#ROOTCONFIGPATH#@Contexts\Menu.ini"][!WriteKeyValue Variables SRC_CONFIG "#CURRENTCONFIG#" "#ROOTCONFIGPATH#@Contexts\Menu.ini"][!WriteKeyValue Variables SRC_FILE "#CURRENTFILE#" "#ROOTCONFIGPATH#@Contexts\Menu.ini"][!ActivateConfig "#ROOTCONFIG#\@Contexts" "Menu.ini"]

[Rainmeter]
Update=-1
; DefaultUpdateDivider=-1
AccurateText=1
MouseActionCursor=0

[Background]
Meter=Image
W=280
H=160
SolidColor=171717B3

[Icon1]
Meter=Image
X=40
Y=40
W=80
H=80
SolidColor=FF00FFCC
RightMouseUpAction=#ACT1##ACT2#

[Icon2]
Meter=Image
X=160
Y=40
W=80
H=80
SolidColor=00FFFFCC
RightMouseUpAction=#ACT1##ACT2#
```

<p><br></p>

**Menu.ini**
```ini
[Rainmeter]
Update=-1
Group=#CURRENTCONFIG#
OnRefreshAction=[!SkinCustomMenu]
OnUnfocusAction=[!DeactivateConfig]
@Include=

[Variables]
SRC_CONFIG=
SRC_FILE=

[Dummy]
Meter=String
```

**Icon1.inc**
```ini
[Rainmeter]
ContextTitle=Icon1
ContextAction=[]
ContextTitle2=-
ContextAction2=[]
ContextTitle3=Settings[\x0009][\x23F5]
ContextAction3=[]
ContextTitle4=-
ContextAction4=[]
ContextTitle5=Selected  [\x2714]
ContextAction5=[]
ContextTitle6=&Edit skin
ContextAction6=[!EditSkin "#SRC_CONFIG#" "#SRC_FILE#"]
```

**Icon2.inc**
```ini
[Rainmeter]
ContextTitle=Icon2
ContextAction=[]
ContextTitle2=-
ContextAction2=[]
ContextTitle3=Light mode
ContextAction3=[]
ContextTitle4=Dark mode  [\xE1F5]
ContextAction4=[]
ContextTitle5=-
ContextAction5=[]
ContextTitle6=&Refresh skin
ContextAction6=[!Refresh "#SRC_CONFIG#"]
ContextTitle7=&Unload skin
ContextAction7=[!DeactivateConfig "#SRC_CONFIG#"]
```
<p><br></p>

> **[Rainmeter]**  
> &nbsp;&nbsp;[Update](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Update), [DefaultUpdateDivider](https://docs.rainmeter.net/manual/skins/rainmeter-section/#DefaultUpdateDivider), [AccurateText](https://docs.rainmeter.net/manual/skins/rainmeter-section/#AccurateText), [Context options](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Context), [!SkinCustomMenu](https://docs.rainmeter.net/manual/bangs/#SkinCustomMenu), [@Include option](https://docs.rainmeter.net/manual/skins/include-option/)  
> **Variables**  
> &nbsp;&nbsp;[#CURRENTSECTION#](https://docs.rainmeter.net/manual/variables/built-in-variables/#CURRENTSECTION), [Nesting Variables](https://docs.rainmeter.net/manual/variables/nesting-variables/)  
> **Meters**  
> &nbsp;&nbsp;[Image Meter](https://docs.rainmeter.net/manual/meters/image/), [RightMouseUpAction](https://docs.rainmeter.net/manual/mouse-actions/#RightMouseUpAction)  
> **Bangs**  
> &nbsp;&nbsp;[!SetVariable](https://docs.rainmeter.net/manual/bangs/#SetVariable), [!WriteKeyValue](https://docs.rainmeter.net/manual/bangs/#WriteKeyValue), [!ActivateConfig](https://docs.rainmeter.net/manual/bangs/#ActivateConfig), [!DeactivateConfigGroup](https://docs.rainmeter.net/manual/bangs/#DeactivateConfigGroup)  

</details>

<details><summary>Example</summary>

<p><br></p>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/menudemo.2022-03-18.gif)  
Download: 📦 [ContextMenus.Example.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-09-14/ContextMenus.Example.rmskin) (9 KB, GitHub.com)  

</details>


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>




## Resize by dragging  
Skin: Resize the picture by mouse dragging  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/imageview_resizing.gif)  
Download: 📦 [Demo.ImageViewer.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-09-14/Demo.ImageViewer.rmskin) (241 KB, GitHub.com)  

<details><summary>Code</summary>

<p><br></p>

**Skin.ini**  

```ini
[Variables]
;; Skin scaling | 1.00 for 96dpi, 1.50 for 144dpi, 2.00 for 192dpi/4K
$=1.00

PATH_TO_IMAGE_FILE=#CURRENTPATH#DownloadFile\nasa.jpg
IMAGEVIEW_W=(400*#$#)
IMAGEVIEW_H=(200*#$#)

ACT_STARTUP=[!HideMeterGroup gBackground][!HideMeterGroup gGrip]
ACT_FINISHUP=[!ShowMeterGroup gBackground][!ShowMeterGroup gGrip][!CommandMeasure I "background_update()"][!Redraw]

[Metadata]
Name=Demo Image Viewer
Author=https://github.com/nek7u
Version=2023-09-14
License=MIT License
Information=Demo Image Viewer - resize by mouse dragging.|Feel free to copy code and use it for any purposes.

[Rainmeter]
Update=-1
; DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=nasa.jpg
ContextAction=[!SetVariable PATH_TO_IMAGE_FILE "#CURRENTPATH#DownloadFile\nasa.jpg"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!CommandMeasure I "background_update()"][!Redraw]
ContextTitle2=cup.png
ContextAction2=[!SetVariable PATH_TO_IMAGE_FILE "#CURRENTPATH#DownloadFile\cup.png"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!CommandMeasure I "background_update()"][!Redraw]
DefaultKeepOnScreen=0
DefaultSnapEdges=0
MouseActionCursor=0
OnRefreshAction=[!KeepOnScreen 0][!SnapEdges 0]

[I]
Measure=Script
ScriptFile=#@#Scripts\init.lua
Disabled=1

;;
;; Aspect ratio is preserved.
;; Resizing behavior is the same as `picture in picture` window of a chrome web browser.
;;
;; Mouse.dll plugin is not good at dealing with nested variables. `[#VAR]`
;; Mouse.dll by NighthawkSLO | https://github.com/NighthawkSLO/Mouse.dll/wiki/Documentation
;;
[pMouse]
Measure=Plugin
Plugin=Mouse
RelativeToSkin=0
RequireDragging=1
LeftMouseDragAction=[!CommandMeasure I "grip_drag($MouseX$, $MouseY$, [#IMAGEVIEW_W])"]
LeftMouseUpAction=[!CommandMeasure #CURRENTSECTION# "Stop"]#ACT_FINISHUP#

[Background]
Meter=Image
X=(10*#$#)
Y=(10*#$#)
W=#IMAGEVIEW_W#
H=#IMAGEVIEW_H#
SolidColor=171717
Group=gBackground

;;
;; Tips: Optimizing skin code 
;;
;;   Keep in mind You should not use the `DynamicVariables=1` or `MeasureName=something` option
;;   on an Image Meter that displays an image file, if the Image Meter is in a Skin frequent
;;   (Update=10000 or less) update cycle.
;;
[ImageView]
Meter=Image
X=(10*#$#)
Y=(10*#$#)
W=#IMAGEVIEW_W#
ImageName=#PATH_TO_IMAGE_FILE#
PreserveAspectRatio=1

;;
;;  anchor  1: top-left, 2: top-right, 3: bottom-right, 4: bottom-left
;;         -1: top-left (width=height*wh_ratio), -4: bottom-left (width=height*wh_ratio)
;; 
;;          1  +-------+  2
;;             | image |
;;          4  +-------+  3
;;
[tGrip]
Group=gGrip
MouseActionCursor=1
;; @debug
; SolidColor=FFFF004D
;; @debug
SolidColor=00000001
[GripLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=(10*#$#)
W=(10*#$#)
H=#IMAGEVIEW_H#
MouseActionCursorName=SIZE_WE
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=3; skin_x_from=[#CURRENTCONFIGX]; skin_y_from=[#CURRENTCONFIGY]; imageview_w_from=[ImageView:W]; imageview_h_from=[ImageView:H]; mouse_x_from=([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)"][!CommandMeasure pMouse "Start"]
[GripTop]
Meter=Image
MeterStyle=tGrip
X=(10*#$#)
Y=0
W=#IMAGEVIEW_W#
H=(10*#$#)
MouseActionCursorName=SIZE_NS
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=-4; skin_x_from=[#CURRENTCONFIGX]; skin_y_from=[#CURRENTCONFIGY]; imageview_w_from=[ImageView:W]; imageview_h_from=[ImageView:H]; wh_ratio=([ImageView:W]/[ImageView:H]); mouse_y_from=([#CURRENTCONFIGY]+[#CURRENTSECTION#:Y]+$MouseY$)"][!CommandMeasure pMouse "Start"]
[GripRight]
Meter=Image
MeterStyle=tGrip
X=(10*#$#+#IMAGEVIEW_W#)
Y=(10*#$#)
W=(10*#$#)
H=#IMAGEVIEW_H#
MouseActionCursorName=SIZE_WE
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=1; imageview_w_from=[ImageView:W]; mouse_x_from=([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)"][!CommandMeasure pMouse "Start"]
[GripBottom]
Meter=Image
MeterStyle=tGrip
X=(10*#$#)
Y=(10*#$#+#IMAGEVIEW_H#)
W=#IMAGEVIEW_W#
H=(10*#$#)
MouseActionCursorName=SIZE_NS
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=-1; imageview_h_from=[ImageView:H]; wh_ratio=([ImageView:W]/[ImageView:H]); mouse_y_from=([#CURRENTCONFIGY]+[#CURRENTSECTION#:Y]+$MouseY$)"][!CommandMeasure pMouse "Start"]
[GripTopLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=0
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NWSE
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=3; skin_x_from=[#CURRENTCONFIGX]; skin_y_from=[#CURRENTCONFIGY]; imageview_w_from=[ImageView:W]; imageview_h_from=[ImageView:H]; mouse_x_from=([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)"][!CommandMeasure pMouse "Start"]
[GripTopRight]
Meter=Image
MeterStyle=tGrip
X=(10*#$#+#IMAGEVIEW_W#)
Y=0
W=(10*#$#)
H=(10*#$#)
MouseActionCursorName=SIZE_NESW
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=4; skin_x_from=[#CURRENTCONFIGX]; skin_y_from=[#CURRENTCONFIGY]; imageview_w_from=[ImageView:W]; imageview_h_from=[ImageView:H]; mouse_x_from=([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)"][!CommandMeasure pMouse "Start"]
[GripBottomLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=#IMAGEVIEW_H#
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NESW
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=2; skin_x_from=[#CURRENTCONFIGX]; skin_y_from=[#CURRENTCONFIGY]; imageview_w_from=[ImageView:W]; mouse_x_from=([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)"][!CommandMeasure pMouse "Start"]
[GripBottomRight]
Meter=Image
MeterStyle=tGrip
X=#IMAGEVIEW_W#
Y=#IMAGEVIEW_H#
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NWSE
LeftMouseDownAction=#ACT_STARTUP#[!CommandMeasure I "anchor=1; imageview_w_from=[ImageView:W]; mouse_x_from=([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)"][!CommandMeasure pMouse "Start"]

[Ninja]
Meter=String
Hidden=1
UpdateDivider=-1
OnUpdateAction=[!CommandMeasure I "background_update()"]
```

**init.lua**  

```lua
anchor, wh_ratio, mouse_x_from, mouse_y_from = 0, 1, 0, 0
skin_x_from, skin_y_from, imageview_w_from, imageview_h_from = 0, 0, 400, 200

local SKIN
local imageview, imageview_w_min, imageview_w_max
local math_ceil, math_floor = math.ceil, math.floor

function Initialize()

	SKIN = (_G[1] and _G[1]['SKIN']) or (getfenv and getfenv(1)['SKIN'])
	imageview = SKIN:GetMeter('ImageView')
	imageview_w_min = math_floor(0.03125 * SKIN:GetVariable('VSCREENAREAWIDTH', 1920))
	imageview_w_max = 2 * SKIN:GetVariable('VSCREENAREAWIDTH', 1920)

end

--
-- Resizing image view
--
--  (x=0,y=0) +----------+
--            |          |
--            |  screen  |
--            |          |
--            +----------+ (x=#VSCREENAREAWIDTH#,y=#VSCREENAREAHEIGHT#)
--
--
--  anchor  1: top-left, 2: top-right, 3: bottom-right, 4: bottom-left
--         -1: top-left (width=height*wh_ratio), -4: bottom-left (width=height*wh_ratio)
-- 
--          1  +-------+  2
--             | image |
--          4  +-------+  3
--
function grip_drag(mouse_x_to, mouse_y_to, imageview_w)

	local new_value

	if 1==anchor or 4==anchor then
		new_value = imageview_w_from - mouse_x_from + mouse_x_to
	elseif -1==anchor then
		new_value = math_ceil((imageview_h_from - mouse_y_from + mouse_y_to) * wh_ratio)
	elseif -4==anchor then
		new_value = math_ceil((imageview_h_from + mouse_y_from - mouse_y_to) * wh_ratio)
	else  -- elseif 2==anchor or 3==anchor then
		new_value = imageview_w_from + mouse_x_from - mouse_x_to
	end

	new_value = imageview_w_min<=new_value and new_value or imageview_w_min
	new_value = new_value<=imageview_w_max and new_value or imageview_w_max

	if imageview_w~=new_value then
		SKIN:Bang('!SetVariable', 'IMAGEVIEW_W', new_value)
		SKIN:Bang('!SetOption', 'ImageView', 'DynamicVariables', 0)
		SKIN:Bang('!UpdateMeter', 'ImageView')
		SKIN:Bang('!Redraw')
		if -4==anchor or 4==anchor then
			SKIN:Bang('!Move', skin_x_from, (skin_y_from + imageview_h_from - imageview:GetH()))
		elseif 2==anchor then
			SKIN:Bang('!Move', (skin_x_from + imageview_w_from - new_value), skin_y_from)
		elseif 3==anchor then
			SKIN:Bang('!Move', (skin_x_from + imageview_w_from - new_value), (skin_y_from + imageview_h_from - imageview:GetH()))
		end
	end

end

--
-- Note:  `[!SetOption SectionName DynamicVariabls 0][!UpdateMeasure(or !UpdateMeter) SectionName]`
--        is a very useful technique for one time resolving dynamic variables of the option values.
--
function background_update()

	local imageview_h = imageview:GetH()
	if 0<imageview_h then
		SKIN:Bang('!SetVariable', 'IMAGEVIEW_H', imageview_h)
		SKIN:Bang('!SetOptionGroup', 'gBackground', 'DynamicVariables', 0)
		SKIN:Bang('!UpdateMeterGroup', 'gBackground')
		SKIN:Bang('!SetOptionGroup', 'gGrip', 'DynamicVariables', 0)
		SKIN:Bang('!UpdateMeterGroup', 'gGrip')
	end

end
```
<p><br></p>

> **[Rainmeter]**  
> &nbsp;&nbsp;[Update](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Update), [DefaultUpdateDivider](https://docs.rainmeter.net/manual/skins/rainmeter-section/#DefaultUpdateDivider), [AccurateText](https://docs.rainmeter.net/manual/skins/rainmeter-section/#AccurateText), [Context options](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Context)  
> **Variables**  
> &nbsp;&nbsp;[#CURRENTSECTION#](https://docs.rainmeter.net/manual/variables/built-in-variables/#CURRENTSECTION), [Nesting Variables](https://docs.rainmeter.net/manual/variables/nesting-variables/), [Monitor Variables](https://docs.rainmeter.net/manual/variables/built-in-variables/#MonitorVariables)  
> **Meters**  
> &nbsp;&nbsp;[Image Meter](https://docs.rainmeter.net/manual/meters/image/), [DynamicVariables](https://docs.rainmeter.net/manual/variables/#DynamicVariables), [MouseActionCursorName](https://forum.rainmeter.net/viewtopic.php?t=40127), [Mouse Actions](https://docs.rainmeter.net/manual/mouse-actions/)  
> **Measures**  
> &nbsp;&nbsp;[Script measure](https://docs.rainmeter.net/manual/measures/script/)  
> **Plugins**  
> &nbsp;&nbsp;[Mouse.dll](https://github.com/NighthawkSLO/Mouse.dll/wiki/Documentation) by [NighthawkSLO](https://github.com/NighthawkSLO)  
> **Bangs**  
> &nbsp;&nbsp;[!SetVariable](https://docs.rainmeter.net/manual/bangs/#SetVariable), [!SetOption](https://docs.rainmeter.net/manual/bangs/#SetOption), [!UpdateMeter](https://docs.rainmeter.net/manual/bangs/#UpdateMeter), [!CommandMeasure](https://docs.rainmeter.net/manual/lua-scripting/#CommandMeasure)  
> **Lua**  
> &nbsp;&nbsp;[SKIN:Bang](https://docs.rainmeter.net/manual/bangs/), [SKIN:GetVariable](https://docs.rainmeter.net/manual/lua-scripting/#GetVariable), [SKIN:GetMeter](https://docs.rainmeter.net/manual/lua-scripting/#GetMeter)  
> &nbsp;&nbsp;[Lua Tutorial](http://lua-users.org/wiki/TutorialDirectory), [Lua Math Library](http://lua-users.org/wiki/MathLibraryTutorial), [Lua Performance](https://springrts.com/wiki/Lua_Performance)  

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

