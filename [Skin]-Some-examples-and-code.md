<!--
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

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

-->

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


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>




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

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

## Localization  
Skin: Localization for a Rainmeter skin with Lua metatable  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/skin/localization_example/localication_example_preview.png)  
Download: 📦 [Localization.Example.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-09-21/Localization.Example.rmskin) (25 KB, GitHub.com)  
> 💡 Skin scaling  
> &nbsp;&nbsp;Right-click on the skin: Menu > Settings > Skin scaling > 100% - 500%  

<details><summary>Code</summary>

<p><br></p>

<p><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/skin/localization_example/localization_file_structure.svg" width="600" /></p>

**Skin.ini**  
```ini
[Variables]
@IncludeConfig=#ROOTCONFIGPATH#Config.inc

[Rainmeter]
Update=-1
; DefaultUpdateDivider=-1
AccurateText=1
MouseActionCursor=0

[tLabel]
Y=0R
AntiAlias=1
DynamicVariables=1
FontColor=171717
FontFace=Segoe UI
FontSize=(Trunc(24*#$#))
FontWeight=500
Padding=(17*24/72*#$#),0,(15*24/72*#$#),(11*24/72*#$#)
SolidColor=F5F5F5

[Label1]
Meter=String
MeterStyle=tLabel
Prefix=[&C:Q('wx_current_conditions')]:[\x0020]
Text=[&C:Q('wx_conditions_rainy')]
[Label2]
Meter=String
MeterStyle=tLabel
Prefix=[&C:Q('wx_temperature')]:[\x0020]
Text=[&C:Q('wx_n_unit_temp_generic', 35)]
```

**Config.inc**  
```ini
[Variables]
;; Language tag. e.g. en-US, es-ES, fr-FR...  If the value is blank, system language will be used.
;; MS-LCID Locale Name | https://learn.microsoft.com/openspecs/windows_protocols/ms-lcid/a9eac961-e77d-41a6-90a5-ce1a8b0cdb9c
LANGUAGE_TAG=

;; Skin scaling
$=1.00
 
[C]
Measure=Script
ScriptFile=#@#Scripts\config.lua
Disabled=1

[rLocaleName]
Measure=Registry
RegHKey=HKEY_CURRENT_USER
RegKey=Control Panel\International
RegValue=LocaleName
Disabled=1
OnUpdateAction=[!DisableMeasure rLocaleName]
```

**config.lua**  
```lua
local select, pcall, string_format = select, pcall, string.format
local SKIN, STRINGTABLE


-----------------------------------------------------------------------------
-- Return true if file exists and is readable.
--
-- @param  {string}  path  a path to the file.
-- @return {boolean}       true or false
--
-- @see                    http://lua-users.org/wiki/FileInputOutput
-----------------------------------------------------------------------------
local function file_exists(path)

	local fh = io.open(path, 'rb')
	if fh then fh:close() end
	return nil ~= fh

end


-----------------------------------------------------------------------------
-- Create a string table for localization/translation.
--
-- @description  String table files (en-US.lua, es-ES.lua...) are located in the @Resources\Locales.
--               If a localized file does not exist, `en-US.lua` is used as a default language.
--               If a key in a table does not exist (lack of the some translations),
--               search from the default table (en-US.lua).
--
-- @see          Lua Metamethods Tutorial | http://lua-users.org/wiki/MetamethodsTutorial
-----------------------------------------------------------------------------
local function create_stringtable()

	-- load `en-US.lua` and create a string table as a default_table.
	local default_tag, path_locales = 'en-US', string_format('%sLocales\\', SKIN:GetVariable('@'))
	local default_table = dofile(string_format('%s%s.lua', path_locales, default_tag))
	assert('table'==type(default_table), string_format('Could not load file: %s.lua', default_tag))
	setmetatable(default_table, { __index = function(_,k) return k:find('^%s*$') and 'undefined' or k end })

	local language_tag = SKIN:GetVariable('LANGUAGE_TAG', '')

	-- if variable `LANGUAGE_TAG` is not exist or the value is blank in the skin [Variables] section,
	-- read a LocaleName value from the Windows registry.
	if ''==language_tag then
		SKIN:Bang('!EnableMeasure', 'rLocaleName')
		SKIN:Bang('!UpdateMeasure', 'rLocaleName')
		language_tag = SKIN:GetMeasure('rLocaleName'):GetStringValue()
	end

	-- if the file `{language_tag}.lua` exists in the `@Resources\Locales`,
	-- create a string table from the file. 
	if ''~=language_tag and default_tag~=language_tag and file_exists(string_format('%s%s.lua', path_locales, language_tag)) then
		STRINGTABLE = dofile(string_format('%s%s.lua', path_locales, language_tag))
	end
	if 'table'~=type(STRINGTABLE) then STRINGTABLE = {} end
	setmetatable(STRINGTABLE, { __index = default_table })

end


function Initialize()

	SKIN = (_G[1] and _G[1]['SKIN']) or (getfenv and getfenv(1)['SKIN'])
	create_stringtable()

end


-----------------------------------------------------------------------------
-- Return a localized/transrated string.
--
-- @param  {string}        k    A key in the string table.
-- @param  {string|number} ...  Optional argument list. [&C:Q('str_n_pixels', 160)]
-- @return {string}             Localized/translated string
--
-- @example for context menus   ContextTitle10=[C:Q('menu_refreshskin')]
--                              (Note: It does not be needed `&`)
--
-- @example for string meters   Text=[&C:Q('button_close')]
--                              (Note: `DynamicVariables=1` must be set on the meter.)
--
-- @description                 String table files (en-US.lua, es-ES.lua...) are located in the @Resources\Locales.
--
-- @see                         Inline Lua          | https://docs.rainmeter.net/manual/lua-scripting/inline-lua/
-- @see                         pcall(f, arg1, ...) | https://www.lua.org/manual/5.1/manual.html#pdf-pcall
--                              > returns {boolean}, {*}  -  (true and `all results`) or (false and `error message`)
-----------------------------------------------------------------------------
function Q(k, ...)

	if STRINGTABLE then
		if 0<select('#', ...) then
			local b, r = pcall(string_format, STRINGTABLE[k], ...)
			if b then return r end
		end
		return STRINGTABLE[k]
	end
	return ''

end
```

**en-US.lua**  
```lua
return {

_tag                            = 'en-US',
_language                       = 'English',
_region                         = 'United States',

-- Weather
wx_weather                      = 'Weather',
wx_current_conditions           = 'Current Conditions',
wx_conditions_sunny             = 'Sunny',
wx_conditions_cloudy            = 'Cloudy',
wx_conditions_windy             = 'Windy',
wx_conditions_rainy             = 'Rainy',
wx_temperature                  = 'Temperature',
wx_n_unit_temp_generic          = '%s°',
wx_n_unit_temp_celsius          = '%s°C',
wx_n_unit_temp_fahrenheit       = '%s°F',

_end                            = nil

}
```

<p><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/skin/localization_example/localization_init_process_flowchart.svg" width="760" /></p>

</details>


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>


## Web Scraping

Skin: An example of Web Scraping with WebParser. **Word of the Day** by `https://www.dictionary.com`  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/skin/webscraping_example/webscraping.preview.png)  
Download: 📦 [WebScraping.Example.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-10-24/WebScraping.Example.rmskin) (8 KB, GitHub.com)  
> 💡 Skin scaling  
> &nbsp;&nbsp;Right-click on the skin: Menu > Settings > Skin scaling > 100% - 500%  

<details><summary>Code</summary>

<p><br></p>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/skin/webscraping_example/webparser.values.png)

**Skin.ini**
```ini
[Variables]
@IncludeConfig=#ROOTCONFIGPATH#Config.inc

FONTSIZE_LABEL1=15
CONTENT_M=10
CONTENT_W=320

SRC_CONFIG=#CURRENTCONFIG#
SRC_FILE=#CURRENTFILE#
ACT1=[!DeactivateConfigGroup "#ROOTCONFIG#\@Contexts"][!WriteKeyValue Rainmeter @Include "[#*INC*]" "#ROOTCONFIGPATH#@Contexts\Menu.ini"][!WriteKeyValue Variables SRC_CONFIG "#SRC_CONFIG#" "#ROOTCONFIGPATH#@Contexts\Menu.ini"][!WriteKeyValue Variables SRC_FILE "#SRC_FILE#" "#ROOTCONFIGPATH#@Contexts\Menu.ini"][!ActivateConfig "#ROOTCONFIG#\@Contexts" "Menu.ini"]

[Metadata]
Name=WebScraping.Example
Author=https://github.com/nek7u
Version=2023-10-24
License=
Information=An example of Web Scraping with WebParser.|"Word of the Day" by https://www.dictionary.com||Feel free to copy code and use it for any purposes.

[Rainmeter]
Update=60000
DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=#CURRENTCONFIG#
ContextAction=["#ROOTCONFIGPATH#"]
ContextTitle2=-
ContextAction2=[]
ContextTitle3=Settings#SYMBOL_SUBMENU#
ContextAction3=[!SetVariable INC "#ROOTCONFIGPATH#@Contexts\Settings.inc"]#ACT1#
ContextTitle4=-
ContextAction4=[]
ContextTitle5=Refresh skin
ContextAction5=[!Refresh]
ContextTitle6=Unload skin
ContextAction6=[!DeactivateConfig]
DefaultSnapEdges=0
DefaultKeepOnScreen=0
MouseActionCursor=0
OnRefreshAction=[!EnableMeasureGroup gAction]
RightMouseUpAction=[!SkinCustomMenu]

;;
;; DefaultUpdateDivider | https://docs.rainmeter.net/manual/skins/rainmeter-section/#DefaultUpdateDivider
;;


[sWebParser]
Measure=WebParser
;; @debug
;; URL=https://www.dictionary.com/e/word-of-the-day/deep-learning-2023-09-02/
;; > https://regex101.com/r/0cXnAR/5
;; URL=https://www.dictionary.com/e/word-of-the-day/eggcorn-2023-09-18/
;; > https://regex101.com/r/0cXnAR/6 | class="luna-pos" is missing | sWebParserChild5
;; @debug
URL=https://www.dictionary.com/e/word-of-the-day/
RegExp=(?siU)<div class="otd-item-headword__word">(.+)<div class="otd-item-headword__pronunciation">(.+)<div class="otd-item-headword__word-list">.+<div class="otd-item-headword__pos">(.+)<div class="otd-item-headword__anchors">(.+)<div class="otd-socials">
Flags=ForceReload|NoCookies|NoCacheWrite
Header=Cache-Control: no-store
Header2=DNT: 1
Header3=Sec-GPC: 1
Header4=Connection: close
UserAgent=Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:118.0) Gecko/20100101 Firefox/118.0
UpdateDivider=1
UpdateRate=60
FinishAction=[!SetOption Label2 Text "%1"][!UpdateMeterGroup gLabel][!UpdateMeasure aUpdateBackground]
OnConnectErrorAction=[!SetOption Label2 Text "Network connection error. Unable to open url."][!UpdateMeter Label2][!UpdateMeasure aUpdateBackground]
OnRegExpErrorAction=[!SetOption Label2 Text "Regular expression error. Failed to parse the web page."][!UpdateMeter Label2][!UpdateMeasure aUpdateBackground]

;;
;; Notes: UpdateRate option
;;
;; getting web page every hour. | Update=60000 * UpdateDivider=1 * UpdateRate=60
;;
;; @see  Update Guide | https://docs.rainmeter.net/tips/update-guide/
;;

;;
;; WebParser measure  | https://docs.rainmeter.net/manual/measures/webparser/
;; !SetOption bang    | https://docs.rainmeter.net/manual/bangs/#SetOption
;; !UpdateMeter bang  | https://docs.rainmeter.net/manual/bangs/#UpdateMeter
;;
;; @see  HTTP headers | https://developer.mozilla.org/docs/Web/HTTP/Headers
;;


;;
;; class="otd-item-headword__word" | https://regex101.com/r/0cXnAR/1
;;
[sWebParserChild1]
Measure=WebParser
URL=[sWebParser]
StringIndex=1
RegExp=<h1[^>]+>\K[^<>]+
;; RegExp=<h1[^>]+>([^<>]+)
;; StringIndex2=1
;; RegExpSubstitute=1
;; > regex101 steps: 61 + 4 + 28 + 19
;; Substitute="<[\s\S]+?>":"", "\A\s+":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N*\n)[\s\S]+|(*FAIL))":"", "^$":"Word of the Day"
;; > regex101 steps: 61 + 4 + 6 + 7
;; Substitute="<[\s\S]+?>":"", "\A\s+":"", "\A\N+\K\n[\s\S]*":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":"", "\A\z":"Word of the Day"
;; > regex101 steps: 61 + 4 + 6 + 9 + 7
;; Substitute="<[\s\S]+?>":"", "\A\s+":"", "\A\N+\K\n[\s\S]*":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":"", "\A\z":"Word of the Day"
;; > regex101 steps: 12 + 4 + 6 + 9 + 7
;; Substitute="<[^>]+?>":"", "\A\s+":"", "\A\N+\K\n[\s\S]*":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":"", "\A\z":"Word of the Day"


;;
;; class="otd-item-headword__pronunciation__text" | https://regex101.com/r/0cXnAR/2
;;
[sWebParserChild2]
Measure=WebParser
URL=[sWebParser]
StringIndex=2
RegExp=\[[^\]]+\]
RegExpSubstitute=1
;; > regex101 steps: 277 + 28 + 4 + 23
;; Substitute="\A[\s\S]*?(\[.+?\])[\s\S]*\z":"\1", "<[\s\S]+?>":"", " {2,}":" ", "\A(?(?!\[.+?\]\z)[\s\S]+|(*FAIL))":""
;; > regex101 steps: 5 + 47 + 28 + 4 + 23
;; Substitute="\]\K[\s\S]+":"", "[\s\S]*\[":"[", "<[\s\S]+?>":"", " {2,}":" ", "\A(?(?=\[\N+?\]\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: 4 + 5 + 8 + 4 + 23
; Substitute="\A[^\[]+":"", "\]\K[\s\S]+":"", "<[^>]+?>":"", " {2,}":" ", "\A(?(?=\[\N+?\]\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: 8 + 4
Substitute="<[^>]+?>":"", " {2,}":" "


;;
;; class="otd-item-headword__pronunciation-audio" | https://regex101.com/r/0cXnAR/2
;;
[sWebParserChild3]
Measure=WebParser
URL=[sWebParser]
StringIndex=2
RegExp=="(https:\/\/static\.sfdict\.com\/audio\/[^\s"]+)
StringIndex2=1
;; RegExpSubstitute=1
;; > regex101 steps: 580 + 15
;; Substitute='\A[\s\S]*?"(https:\/\/static\.sfdict\.com\/audio[^"]+)"[\s\S]*\z':"\1", "\A(?(?!https?:\/\/.+\z)[\s\S]+|(*FAIL))":""
;; > regex101 steps: 34 + 71 + 15
;; Substitute='"https:[^"]+\K[\s\S]*':"", '\A[\s\S]*"https:':"https:", "\A(?(?=https?:\/\/.+\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: 31 + 71 + 38
;; Substitute='"https:[^"]+\K[\s\S]+':"", '\A[\s\S]+"https:':"https:", "\A(?(?=https:\/\/static\.sfdict\.com\/audio\S+\z)(*FAIL)|[\s\S]+)":""


;;
;; class="otd-item-headword__pos" | https://regex101.com/r/0cXnAR/3
;;
[sWebParserChild4]
Measure=WebParser
URL=[sWebParser]
StringIndex=3
RegExpSubstitute=1
;; > regex101 steps: 92 + 40 + 4 + 50 + 155
;; Substitute="<span [\s\S]+?>[\s\S]+?<\/span>":"", "<[\s\S]+?>":"", "\A\s+":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N*\n)[\s\S]+|(*FAIL))":""
;; > regex101 steps: 92 + 40 + 4 + 6 + 21 + 7
;; Substitute="<span [\s\S]+?>[\s\S]+?<\/span>":"", "<[\s\S]+?>":"", "\A\s+":"", "\A\N+\K\n[\s\S]*":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: (42 + 29) + 24 + 4 + 6 + 21 + 7
;; Substitute="<span [^>]+?>[^<]+?<\/span>":"", "<[^>]+?>":"", "\A\s+":"", "\A\N+\K\n[\s\S]*":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: 24 + 32 + 4 + 6 + 21 + 7
; Substitute="<span[^<]+":"", "<[^>]+?>":"", "\A\s+":"", "\A\N+\K\n[\s\S]*":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: 18 + 40 + 4 + 6 + 21 + 7
Substitute='"luna-pos">\K[^<]+':"", "<[^>]+?>":"", "\A\s+":"", "\A\N+\K\n[\s\S]*":"", "\A[\s\S]*\S\K\s+\z":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":"", "\A\z":"Parse Error: String value is empty. (#CURRENTSECTION#)"


;;
;; class="luna-pos" | https://regex101.com/r/0cXnAR/3 | class="luna-pos" is missing in some cases.
;;
[sWebParserChild5]
Measure=WebParser
URL=[sWebParser]
StringIndex=3
RegExpSubstitute=1
;; > regex101 steps: 133 + 7
;; Substitute='\A[\s\S]*?<span class="luna-pos">([^<]+)<\/span>[\s\S]*\z':"\1", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: 133 + 6
; Substitute='\A[\s\S]*?<span class="luna-pos">([^<]+)<\/span>[\s\S]*\z':"\1", "\A(?(?=[^<>]*[<>])[\s\S]+|(*FAIL))":""
;; > regex101 steps: 18 + 9 + 7
Substitute='"luna-pos"[^<]+\K[\s\S]+':"", "\A[\s\S]*>":"", "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":""


;;
;; class="otd-item-headword__anchors-link" | https://regex101.com/r/0cXnAR/4
;;
[sWebParserChild6]
Measure=WebParser
URL=[sWebParser]
StringIndex=4
RegExp=="(https:\/\/www\.dictionary\.com\/browse\/[^\s"]+)
StringIndex2=1
;; RegExpSubstitute=1
;; > regex101 steps: 184 + 15
;; Substitute='\A[\s\S]*?"(https:\/\/www\.dictionary\.com\/browse\/[^"]+)"[\s\S]*\z':"\1", "\A(?(?!https?:\/\/.+\z)[\s\S]+|(*FAIL))":""
;; > regex101 steps: 15 + 60 + 15
;; Substitute='"https:[^"]+\K[\s\S]*':"", '\A[\s\S]*"https:':"https:", "\A(?(?=https?:\/\/.+\z)(*FAIL)|[\s\S]+)":""
;; > regex101 steps: 15 + 60 + 41
;; Substitute='"https:[^"]+\K[\s\S]+':"", '\A[\s\S]+"https:':"https:", "\A(?(?=https:\/\/www\.dictionary\.com\/browse\/\S+\z)(*FAIL)|[\s\S]+)":""


;;
;; Tips: Regular expression in the RegExp and Substitute option.
;;
;; ^     Beginning of string | Beginning of line when (?m) multiline mode
;; $     End of line string | End of line when (?m) multiline mode
;; \A    Very beginning of string
;; \z    Very end of string
;; \s    Whitespace characters [\r\n\t\f\v ]
;; \S    Non-whitespace characters [^\r\n\t\f\v ]
;; \K    Reset current match
;;
;; (?(condition)yes-pattern|no-pattern)
;; (?=...)  positive look ahead
;; (?!...)  negative look ahead
;;
;; @description about (?siU)
;;   s modifier: single line. Dot matches newline characters
;;   i modifier: insensitive. Case insensitive match (ignores case of [a-zA-Z])
;;   U modifier: Ungreedy. The match becomes lazy by default. Now a ? following a quantifier makes it greedy
;;
;;   > `(?U).+` and `.+?` are ungreedy (lazy), `.+` and `(?U).+?' are greedy.
;;   > `[\s\S]+` is equivalent to `(?s).+`
;;
;; 1. Removing html tags.
;;    "<[^>]+?>":""    (better than "(?s)<.+?>":""  "<[\s\S]+?>":"")
;;
;; 2. Trimming whitespace characters at the beginning of the string.
;;    "\A\s+":""
;;
;; 3. Trimming whitespace characters at the end of the string. | https://regex101.com/r/IcCySb/3
;;    "\A[\s\S]*\S\K\s+\z":""    (better than "\s+$":"")
;;    "\A(?(?=\s+\z)\s+\z|[\s\S]*\S\K\s+\z)":""
;;
;; 4. Replace the whole string with blank (empty string) if the string contains `<` or `>` (possibly html tags).
;;    "\A(?(?=[^<>]*[<>])[\s\S]+|(*FAIL))":""
;;
;; 5. Replace the whole string with blank (empty string) if the string contains a new line character.
;;    "\A(?(?=\N+\z)(*FAIL)|[\s\S]+)":""
;;
;; 6. Replace the whole string with blank (empty string) if the string is not a valid url.
;;    '\A(?(?=https?:\/\/[^\s"<>]+\z)(*FAIL)|[\s\S]+)':""
;;    "\A(?(?=https?:\/\/example\.com\/path[^\n"<>]*\z)(*FAIL)|[\s\S]+)":""
;;
;; @see  Measure substitute    | https://docs.rainmeter.net/manual/measures/general-options/substitute/
;; @see  PCRE Regex Cheatsheet | https://www.debuggex.com/cheatsheet/regex/pcre
;; @see  pcresyntax            | https://www.rexegg.com/pcre-doc/08.37/pcresyntax.html
;; @see  Regex Tutorial        | https://www.rexegg.com
;; 
;; @see  Online regex testing  | https://regex101.com
;;       1. Settings for WebParser measure RegExp option | https://regex101.com/r/5AIPKp/1
;;       > FLAVOR: PCRE (PHP <7.3), FUNCTION: Match, REGEX FLAGS: none
;;       2. Settings for measure Substitute option | https://regex101.com/r/5AIPKp/2
;;       > FLAVOR: PCRE (PHP <7.3), FUNCTION: Substitution, REGEX FLAGS: global
;;


[aUpdateBackground]
Measure=String
DynamicVariables=1
Group=gAction
OnUpdateAction=[!SetOption Background H "([Label1:H]+[Label2:H]+2*Trunc(#CONTENT_M#*#$#))"][!SetOption Background W "(Max([Label1:W],[Label2:W])+2*Trunc(#CONTENT_M#*#$#))"][!UpdateMeter Background][!Redraw]
Disabled=1

[Background]
Meter=Image
W=(Trunc(#CONTENT_W#*#$#)+2*Trunc(#CONTENT_M#*#$#))
H=(70*#$#+2*Trunc(#CONTENT_M#*#$#))
SolidColor=171717
LeftMouseDoubleClickAction=["[sWebParserChild6]"]

[ReferencePoint1]
Meter=String
X=(Trunc(#CONTENT_M#*#$#))
Y=(Trunc(#CONTENT_M#*#$#))
Hidden=1

[tLabel]
AntiAlias=1
FontFace=Segoe UI
Group=gLabel
X=0r
Y=0R

[Label1]
Meter=String
MeterStyle=tLabel
MeasureName=sWebParserChild1
MeasureName2=sWebParserChild2
MeasureName3=sWebParserChild5
FontColor=FFFFFF
FontSize=(#FONTSIZE_LABEL1#*#$#)
Padding=(Round(17*#FONTSIZE_LABEL1#/72*#$#)),0,(Round(15*#FONTSIZE_LABEL1#/72*#$#)),(Round(11*#FONTSIZE_LABEL1#/72*#$#))
TooltipText=%2  %3

[Label2]
Meter=String
MeterStyle=tLabel
MeasureName=sWebParserChild4
W=(Trunc(#CONTENT_W#*#$#))
ClipString=2
FontColor=CDCDCD
FontSize=(3/4*#FONTSIZE_LABEL1#*#$#)
Padding=(Round(17*3/4*#FONTSIZE_LABEL1#/72*#$#)),0,(Round(15*3/4*#FONTSIZE_LABEL1#/72*#$#)),(Round(11*3/4*#FONTSIZE_LABEL1#/72*#$#))
Text=Loading...

;;
;; String meter ClipString option | https://docs.rainmeter.net/manual/meters/string/#ClipString
;;

;;
;; Tips: DynamicVariables option
;;
;; If you are "binding" a measure to a meter with the MeasureName option,
;; you don't need either [] or DynamicVariables. (Rainmeter docs)
;;
;; @see  Dynamic Cheat Sheet | https://docs.rainmeter.net/tips/dynamiccheatsheet/
;;
```

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

