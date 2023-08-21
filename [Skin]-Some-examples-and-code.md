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

Download: [MenusDemo.zip](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2022-03-18/MenusDemo.zip) (2 KB, GitHub.com)
<details><summary>Code</summary>

<p><br></p>

```cmd
MenusDemo
│  Skin.ini
└─@ContextMenus
        Icon1.inc
        Icon2.inc
        Menu.ini
```
**Skin.ini**
```ini
[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

[Variables]
ACT0=[!WriteKeyValue Variables SRC_CONFIG "#CURRENTCONFIG#" "[#*INC*]"][!WriteKeyValue Variables SRC_FILE "#CURRENTFILE#" "[#*INC*]"]
ACT1=[!DeactivateConfigGroup "#ROOTCONFIG#\@ContextMenus"][!WriteKeyValue Rainmeter @Include "[#*INC*]" "#ROOTCONFIGPATH#@ContextMenus\Menu.ini"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "Menu.ini"]
ACT2=[!SetVariable INC "#ROOTCONFIGPATH#@ContextMenus\[#*CURRENTSECTION*].inc"]

[Background]
Meter=Image
W=140
H=80
SolidColor=333333CC

[Icon1]
Meter=Image
X=20
Y=20
W=40
H=40
SolidColor=FF00FFCC
RightMouseUpAction=#ACT2##ACT0##ACT1#

[Icon2]
Meter=Image
X=80
Y=20
W=40
H=40
SolidColor=00FFFFCC
RightMouseUpAction=#ACT2##ACT0##ACT1#
```
> 💡 `[#VariableName]` is a [Nested Variable](https://docs.rainmeter.net/manual/variables/nesting-variables/) and `[#*VariableName*]` is a escaped notation.  

<p><br></p>

**Menu.ini**
```ini
[Rainmeter]
Update=-1
Group=#CURRENTCONFIG#
OnRefreshAction=[!SkinCustomMenu]
OnUnfocusAction=[!DeactivateConfig]
@Include=

[MeterDummy]
Meter=String

[Metadata]
Information=This is NOT a skin.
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

[Variables]
SRC_CONFIG=
SRC_FILE=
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
ContextTitle6=&Help
ContextAction6=[]

[Variables]
SRC_CONFIG=
SRC_FILE=
```
</details>

<details><summary>Example</summary>

<p><br></p>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/menudemo.2022-03-18.gif)  
Download: [MenusDemo.2022-03-18.zip](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2022-03-18-example/MenusDemo.2022-03-18.zip) (5 KB, GitHub.com)  

</details>

<p><br></p>

> [ContextTitle](https://docs.rainmeter.net/manual/skins/rainmeter-section/#ContextTitle), [!SkinCustomMenu](https://docs.rainmeter.net/manual/bangs/#SkinCustomMenu), [!SetVariable](https://docs.rainmeter.net/manual/bangs/#SetVariable), [!WriteKeyValue](https://docs.rainmeter.net/manual/bangs/#WriteKeyValue), [RightMouseUpAction](https://docs.rainmeter.net/manual/mouse-actions/#RightMouseUpAction), [@Include option](https://docs.rainmeter.net/manual/skins/include-option/), [Nesting Variables](https://docs.rainmeter.net/manual/variables/nesting-variables/)  
> [#CURRENTCONFIG#](https://docs.rainmeter.net/manual/variables/built-in-variables/#CURRENTCONFIG), [#CURRENTFILE#](https://docs.rainmeter.net/manual/variables/built-in-variables/#CURRENTFILE), [#CURRENTSECTION#](https://docs.rainmeter.net/manual/variables/built-in-variables/#CURRENTSECTION), [#ROOTCONFIG#](https://docs.rainmeter.net/manual/variables/built-in-variables/#ROOTCONFIG), [#ROOTCONFIGPATH#](https://docs.rainmeter.net/manual/variables/built-in-variables/#ROOTCONFIGPATH), [#SKINSPATH#](https://docs.rainmeter.net/manual/variables/built-in-variables/#SKINSPATH) - [Built-In Variables](https://docs.rainmeter.net/manual/variables/built-in-variables/)  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

## Resize by dragging  
Skin: Resize the picture by mouse dragging  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/imageview_resizing.gif)  
Download: [Demo.ImageViewer.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-08-21/Demo.ImageViewer.rmskin) (240 KB, GitHub.com)  

<details><summary>Code</summary>

<p><br></p>

**Skin.ini**  

```ini
[Variables]
;; Skin scaling | 1.00 for 96 dpi, 1.50 for 144 dpi, 2.00 for 192 dpi 4K
$=1.0

PATH_TO_IMAGE_FILE=#CURRENTPATH#DownloadFile\nasa.jpg
IMAGEVIEW_W=200
IMAGEVIEW_H=100

;;
;; # Temporary Variables
;;
;; ANCHOR, HW_RATIO, NEW_NUM_VALUE
;; MOUSE_X_FROM, MOUSE_X_FROM, MOUSE_X_TO, MOUSE_Y_TO
;; SKIN_X_FROM, SKIN_Y_FROM, IMAGEVIEW_W_FROM, IMAGEVIEW_H_FROM
;;
ACT_FINISHUP=[!ShowMeterGroup gBackground][!ShowMeterGroup gGrip][!CommandMeasure I "background_update()"][!Redraw]
ACT_STARTUP=[!HideMeterGroup gBackground][!HideMeterGroup gGrip][!SetVariable NEW_NUM_VALUE "-1"]

[Metadata]
Name=Demo Image Viewer
Author=https://github.com/nek7u
Version=2023-08-21
License=MIT License
Information=Demo Image Viewer - resize by mouse dragging.|Feel free to copy code and use it for any purposes.

[Rainmeter]
Update=-1
; DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=nasa.jpg
ContextAction=[!WriteKeyValue Variables PATH_TO_IMAGE_FILE "#*CURRENTPATH*#DownloadFile\nasa.jpg"][!Refresh]
ContextTitle2=cup.png
ContextAction2=[!WriteKeyValue Variables PATH_TO_IMAGE_FILE "#*CURRENTPATH*#DownloadFile\cup.png"][!Refresh]
DefaultKeepOnScreen=0
DefaultSnapEdges=0
MouseActionCursor=0
OnRefreshAction=[!EnableMeasureGroup gAction]

[I]
Measure=Script
ScriptFile=#@#Scripts\init.lua
Disabled=1

;;
;; Aspect ratio is preserved.
;; Resizing behavior is the same as `picture in picture` window of a chrome web browser.
;;
[aMouseDragging]
Measure=String
DynamicVariables=1
Group=gAction
IfConditionMode=1
;; bottom left | width = height / HW_RATIO
IfCondition=-4=#ANCHOR#
IfTrueAction=[!SetVariable NEW_NUM_VALUE "(Round(Clamp((#IMAGEVIEW_H_FROM#+[#MOUSE_Y_FROM]-[#MOUSE_Y_TO]),(64*#$#),(2*#VSCREENAREAHEIGHT#))/#HW_RATIO#))"]
IfCondition2=(-4=#ANCHOR#)&&([#IMAGEVIEW_W]<>[#NEW_NUM_VALUE])
IfTrueAction2=[!SetVariable IMAGEVIEW_W "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move #CURRENTCONFIGX# (#SKIN_Y_FROM#+#IMAGEVIEW_H_FROM#-[ImageView:H])]
;; top left | width = height / HW_RATIO
IfCondition3=-1=#ANCHOR#
IfTrueAction3=[!SetVariable NEW_NUM_VALUE "(Round(Clamp(#IMAGEVIEW_H_FROM#-[#MOUSE_Y_FROM]+[#MOUSE_Y_TO],(64*#$#),(2*#VSCREENAREAHEIGHT#))/#HW_RATIO#))"]
IfCondition4=(-1=#ANCHOR#)&&([#IMAGEVIEW_W]<>[#NEW_NUM_VALUE])
IfTrueAction4=[!SetVariable IMAGEVIEW_W "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw]
;; top left | width
IfCondition5=1=#ANCHOR#
IfTrueAction5=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_FROM#-[#MOUSE_X_FROM]+[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition6=(1=#ANCHOR#)&&([#IMAGEVIEW_W]<>[#NEW_NUM_VALUE])
IfTrueAction6=[!SetVariable IMAGEVIEW_W "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw]
;; top right | width
IfCondition7=2=#ANCHOR#
IfTrueAction7=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_FROM#+[#MOUSE_X_FROM]-[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition8=(2=#ANCHOR#)&&([#IMAGEVIEW_W]<>[#NEW_NUM_VALUE])
IfTrueAction8=[!SetVariable IMAGEVIEW_W "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move (#SKIN_X_FROM#+#IMAGEVIEW_W_FROM#-[ImageView:W]) #CURRENTCONFIGY#]
;; bottom right | width
IfCondition9=3=#ANCHOR#
IfTrueAction9=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_FROM#+[#MOUSE_X_FROM]-[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition10=(3=#ANCHOR#)&&([#IMAGEVIEW_W]<>[#NEW_NUM_VALUE])
IfTrueAction10=[!SetVariable IMAGEVIEW_W "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move (#SKIN_X_FROM#+#IMAGEVIEW_W_FROM#-[ImageView:W]) (#SKIN_Y_FROM#+#IMAGEVIEW_H_FROM#-[ImageView:H])]
;; bottom left | width
IfCondition11=4=#ANCHOR#
IfTrueAction11=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_FROM#-[#MOUSE_X_FROM]+[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition12=(4=#ANCHOR#)&&([#IMAGEVIEW_W]<>[#NEW_NUM_VALUE])
IfTrueAction12=[!SetVariable IMAGEVIEW_W "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move #CURRENTCONFIGX# (#SKIN_Y_FROM#+#IMAGEVIEW_H_FROM#-[ImageView:H])]
Disabled=1

;;
;; Mouse.dll plugin is not good at dealing with nested variables. `[#VAR]`
;; Mouse.dll by NighthawkSLO | https://github.com/NighthawkSLO/Mouse.dll/wiki/Documentation
;;
[pMouse]
Measure=Plugin
Plugin=Mouse
RelativeToSkin=0
RequireDragging=1
LeftMouseDragAction=[!SetVariable MOUSE_X_TO $MouseX$][!SetVariable MOUSE_Y_TO $MouseY$][!UpdateMeasure aMouseDragging]
LeftMouseUpAction=[!CommandMeasure #CURRENTSECTION# "Stop"]#ACT_FINISHUP#

[Background]
Meter=Image
X=(10*#$#)
Y=(10*#$#)
W=#IMAGEVIEW_W#
H=#IMAGEVIEW_H#
SolidColor=111111
Group=gBackground

[ImageView]
Meter=Image
X=(10*#$#)
Y=(10*#$#)
W=#IMAGEVIEW_W#
ImageName=#PATH_TO_IMAGE_FILE#
PreserveAspectRatio=1

[tGrip]
Group=gGrip
MouseActionCursor=1
SolidColor=00000001
;; @debug
; SolidColor=FFFF004D
;; @debug
[GripLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=(10*#$#)
W=(10*#$#)
H=#IMAGEVIEW_H#
MouseActionCursorName=SIZE_WE
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR 3][!SetVariable SKIN_X_FROM [#CURRENTCONFIGX]][!SetVariable SKIN_Y_FROM [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripTop]
Meter=Image
MeterStyle=tGrip
X=(10*#$#)
Y=0
W=#IMAGEVIEW_W#
H=(10*#$#)
MouseActionCursorName=SIZE_NS
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR -4][!SetVariable SKIN_Y_FROM [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_Y_FROM ([#CURRENTCONFIGY]+[#CURRENTSECTION#:Y]+$MouseY$)][!CommandMeasure pMouse "Start"]
[GripRight]
Meter=Image
MeterStyle=tGrip
X=(10*#$#+#IMAGEVIEW_W#)
Y=(10*#$#)
W=(10*#$#)
H=#IMAGEVIEW_H#
MouseActionCursorName=SIZE_WE
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR 1][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripBottom]
Meter=Image
MeterStyle=tGrip
X=(10*#$#)
Y=(10*#$#+#IMAGEVIEW_H#)
W=#IMAGEVIEW_W#
H=(10*#$#)
MouseActionCursorName=SIZE_NS
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR -1][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_Y_FROM ([#CURRENTCONFIGY]+[#CURRENTSECTION#:Y]+$MouseY$)][!CommandMeasure pMouse "Start"]
[GripTopLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=0
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NWSE
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR 3][!SetVariable SKIN_X_FROM [#CURRENTCONFIGX]][!SetVariable SKIN_Y_FROM [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripTopRight]
Meter=Image
MeterStyle=tGrip
X=(10*#$#+#IMAGEVIEW_W#)
Y=0
W=(10*#$#)
H=(10*#$#)
MouseActionCursorName=SIZE_NESW
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR 4][!SetVariable SKIN_Y_FROM [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripBottomLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=#IMAGEVIEW_H#
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NESW
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR 2][!SetVariable SKIN_X_FROM [#CURRENTCONFIGX]][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripBottomRight]
Meter=Image
MeterStyle=tGrip
X=#IMAGEVIEW_W#
Y=#IMAGEVIEW_H#
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NWSE
LeftMouseDownAction=#ACT_STARTUP#[!SetVariable ANCHOR 1][!SetVariable IMAGEVIEW_W_FROM [ImageView:W]][!SetVariable IMAGEVIEW_H_FROM [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_FROM]/[#IMAGEVIEW_W_FROM])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]

[Ninja]
Meter=String
Hidden=1
OnUpdateAction=[!CommandMeasure I "background_update()"]
```

**init.lua**  

```lua
function Initialize()
	-- Global Variables
	imageview = SKIN:GetMeter('ImageView')
end

function background_update()
	local imageview_height = imageview:GetH()
	if 0<imageview_height then
		SKIN:Bang('!SetVariable', 'IMAGEVIEW_H', imageview_height)
		SKIN:Bang('!SetOptionGroup', 'gBackground', 'DynamicVariables', 0)
		SKIN:Bang('!UpdateMeterGroup', 'gBackground')
		SKIN:Bang('!SetOptionGroup', 'gGrip', 'DynamicVariables', 0)
		SKIN:Bang('!UpdateMeterGroup', 'gGrip')		
	end
end
```
</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>
