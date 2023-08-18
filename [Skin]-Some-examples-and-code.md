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
Download: [Demo.ImageViewer.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-08-18/Demo.ImageViewer.rmskin) (240 KB, GitHub.com)  

<details><summary>Code</summary>

<p><br></p>

**Skin.ini**  

```ini
[Variables]
;; Skin scaling | 1.00 for 96 dpi, 1.50 for 144 dpi, 2.00 for 192 dpi 4K
$=1.0

PATH_TO_IMAGE_FILE=#CURRENTPATH#DownloadFile\nasa.jpg
IMAGEVIEW_W_CURRENT=200
IMAGEVIEW_H_CURRENT=100

;;
;; # Temporary Variables
;;
;; ANCHOR, HW_RATIO, NEW_NUM_VALUE
;; MOUSE_X_FROM, MOUSE_X_FROM, MOUSE_X_TO, MOUSE_Y_TO
;; SKIN_X_PREVIOUS, SKIN_Y_PREVIOUS, IMAGEVIEW_W_PREVIOUS, IMAGEVIEW_H_PREVIOUS
;;
ACTM=[!ShowMeterGroup gBackground][!ShowMeterGroup gGrip][!CommandMeasure sScript "background_update()"][!Redraw]
ACTN=[!HideMeterGroup gBackground][!HideMeterGroup gGrip][!SetVariable NEW_NUM_VALUE "-1"]

[Metadata]
Name=Demo Image Viewer
Author=https://github.com/nek7u
Version=2023-08-18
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
OnRefreshAction=[!KeepOnScreen 0][!EnableMeasureGroup gAction]

[sScript]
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
;; -4=bottom left | width = height / HW_RATIO
IfCondition=-4=#ANCHOR#
IfTrueAction=[!SetVariable NEW_NUM_VALUE "(Round(Clamp((#IMAGEVIEW_H_PREVIOUS#+[#MOUSE_Y_FROM]-[#MOUSE_Y_TO]),(64*#$#),(2*#VSCREENAREAHEIGHT#))/#HW_RATIO#))"]
IfCondition2=(-4=#ANCHOR#)&&([#IMAGEVIEW_W_CURRENT]<>[#NEW_NUM_VALUE])
IfTrueAction2=[!SetVariable IMAGEVIEW_W_CURRENT "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move #CURRENTCONFIGX# (#SKIN_Y_PREVIOUS#+#IMAGEVIEW_H_PREVIOUS#-[ImageView:H])]
;; -1=top left | width = height / HW_RATIO
IfCondition3=-1=#ANCHOR#
IfTrueAction3=[!SetVariable NEW_NUM_VALUE "(Round(Clamp(#IMAGEVIEW_H_PREVIOUS#-[#MOUSE_Y_FROM]+[#MOUSE_Y_TO],(64*#$#),(2*#VSCREENAREAHEIGHT#))/#HW_RATIO#))"]
IfCondition4=(-1=#ANCHOR#)&&([#IMAGEVIEW_W_CURRENT]<>[#NEW_NUM_VALUE])
IfTrueAction4=[!SetVariable IMAGEVIEW_W_CURRENT "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw]
;; 1=top left | width
IfCondition5=1=#ANCHOR#
IfTrueAction5=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_PREVIOUS#-[#MOUSE_X_FROM]+[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition6=(1=#ANCHOR#)&&([#IMAGEVIEW_W_CURRENT]<>[#NEW_NUM_VALUE])
IfTrueAction6=[!SetVariable IMAGEVIEW_W_CURRENT "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw]
;; 2=top right | width
IfCondition7=2=#ANCHOR#
IfTrueAction7=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_PREVIOUS#+[#MOUSE_X_FROM]-[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition8=(2=#ANCHOR#)&&([#IMAGEVIEW_W_CURRENT]<>[#NEW_NUM_VALUE])
IfTrueAction8=[!SetVariable IMAGEVIEW_W_CURRENT "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move (#SKIN_X_PREVIOUS#+#IMAGEVIEW_W_PREVIOUS#-[ImageView:W]) #CURRENTCONFIGY#]
;; 3=bottom right | width
IfCondition9=3=#ANCHOR#
IfTrueAction9=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_PREVIOUS#+[#MOUSE_X_FROM]-[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition10=(3=#ANCHOR#)&&([#IMAGEVIEW_W_CURRENT]<>[#NEW_NUM_VALUE])
IfTrueAction10=[!SetVariable IMAGEVIEW_W_CURRENT "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move (#SKIN_X_PREVIOUS#+#IMAGEVIEW_W_PREVIOUS#-[ImageView:W]) (#SKIN_Y_PREVIOUS#+#IMAGEVIEW_H_PREVIOUS#-[ImageView:H])]
;; 4=bottom left | width
IfCondition11=4=#ANCHOR#
IfTrueAction11=[!SetVariable NEW_NUM_VALUE "(Clamp(#IMAGEVIEW_W_PREVIOUS#-[#MOUSE_X_FROM]+[#MOUSE_X_TO],(64*#$#),(2*#VSCREENAREAWIDTH#)))"]
IfCondition12=(4=#ANCHOR#)&&([#IMAGEVIEW_W_CURRENT]<>[#NEW_NUM_VALUE])
IfTrueAction12=[!SetVariable IMAGEVIEW_W_CURRENT "[#NEW_NUM_VALUE]"][!SetOption ImageView DynamicVariables 0][!UpdateMeter ImageView][!Redraw][!Move #CURRENTCONFIGX# (#SKIN_Y_PREVIOUS#+#IMAGEVIEW_H_PREVIOUS#-[ImageView:H])]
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
LeftMouseUpAction=[!CommandMeasure #CURRENTSECTION# "Stop"]#ACTM#

[Background]
Meter=Image
X=(10*#$#)
Y=(10*#$#)
W=#IMAGEVIEW_W_CURRENT#
H=#IMAGEVIEW_H_CURRENT#
SolidColor=111111
Group=gBackground

[ImageView]
Meter=Image
X=(10*#$#)
Y=(10*#$#)
W=#IMAGEVIEW_W_CURRENT#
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
H=#IMAGEVIEW_H_CURRENT#
MouseActionCursorName=SIZE_WE
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR 3][!SetVariable SKIN_X_PREVIOUS [#CURRENTCONFIGX]][!SetVariable SKIN_Y_PREVIOUS [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripTop]
Meter=Image
MeterStyle=tGrip
X=(10*#$#)
Y=0
W=#IMAGEVIEW_W_CURRENT#
H=(10*#$#)
MouseActionCursorName=SIZE_NS
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR -4][!SetVariable SKIN_Y_PREVIOUS [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_Y_FROM ([#CURRENTCONFIGY]+[#CURRENTSECTION#:Y]+$MouseY$)][!CommandMeasure pMouse "Start"]
[GripRight]
Meter=Image
MeterStyle=tGrip
X=(10*#$#+#IMAGEVIEW_W_CURRENT#)
Y=(10*#$#)
W=(10*#$#)
H=#IMAGEVIEW_H_CURRENT#
MouseActionCursorName=SIZE_WE
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR 1][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripBottom]
Meter=Image
MeterStyle=tGrip
X=(10*#$#)
Y=(10*#$#+#IMAGEVIEW_H_CURRENT#)
W=#IMAGEVIEW_W_CURRENT#
H=(10*#$#)
MouseActionCursorName=SIZE_NS
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR -1][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_Y_FROM ([#CURRENTCONFIGY]+[#CURRENTSECTION#:Y]+$MouseY$)][!CommandMeasure pMouse "Start"]
[GripTopLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=0
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NWSE
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR 3][!SetVariable SKIN_X_PREVIOUS [#CURRENTCONFIGX]][!SetVariable SKIN_Y_PREVIOUS [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripTopRight]
Meter=Image
MeterStyle=tGrip
X=(10*#$#+#IMAGEVIEW_W_CURRENT#)
Y=0
W=(10*#$#)
H=(10*#$#)
MouseActionCursorName=SIZE_NESW
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR 4][!SetVariable SKIN_Y_PREVIOUS [#CURRENTCONFIGY]][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripBottomLeft]
Meter=Image
MeterStyle=tGrip
X=0
Y=#IMAGEVIEW_H_CURRENT#
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NESW
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR 2][!SetVariable SKIN_X_PREVIOUS [#CURRENTCONFIGX]][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]
[GripBottomRight]
Meter=Image
MeterStyle=tGrip
X=#IMAGEVIEW_W_CURRENT#
Y=#IMAGEVIEW_H_CURRENT#
W=(10*#$#*2)
H=(10*#$#*2)
MouseActionCursorName=SIZE_NWSE
LeftMouseDownAction=#ACTN#[!SetVariable ANCHOR 1][!SetVariable IMAGEVIEW_W_PREVIOUS [ImageView:W]][!SetVariable IMAGEVIEW_H_PREVIOUS [ImageView:H]][!SetVariable HW_RATIO ([#IMAGEVIEW_H_PREVIOUS]/[#IMAGEVIEW_W_PREVIOUS])][!SetVariable MOUSE_X_FROM ([#CURRENTCONFIGX]+[#CURRENTSECTION#:X]+$MouseX$)][!CommandMeasure pMouse "Start"]

[Ninja]
Meter=String
Hidden=1
OnUpdateAction=[!CommandMeasure sScript "background_update()"]
```

**init.lua**  

```lua
function Initialize()
	-- Global Variables
	image_view = SKIN:GetMeter('ImageView')
end

function background_update()
	local image_view_height = image_view:GetH()
	if 0<image_view_height then
		SKIN:Bang('!SetVariable', 'IMAGEVIEW_H_CURRENT', image_view_height)
		SKIN:Bang('!SetOptionGroup', 'gBackground', 'DynamicVariables', 0)
		SKIN:Bang('!UpdateMeterGroup', 'gBackground')
		SKIN:Bang('!SetOptionGroup', 'gGrip', 'DynamicVariables', 0)
		SKIN:Bang('!UpdateMeterGroup', 'gGrip')		
	end
end
```
</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

## Vertical scroll bar
Skin: Displays HTTP response headers and response body. Testing a capability of RunCommand Plugin + curl.exe.  
<img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/RunCommand.curl.png" width="240" height="160" /> 

<details><summary>Animated Preview</summary>

<p><br></p>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/RunCommand.curl.gif)  

</details>

<details><summary>Download</summary>

<p><br></p>

[RunCommand+curl_20210308.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/20210308/RunCommand+curl_20210308.rmskin)  (120 KB, GitHub.com)  
SHA256 `a78ecceb5bc5c9ed2ab06fba6793472600217a781960bddc8b9ff7990fe29fd8`

</details>

<details><summary>A part of codes</summary>

<p><br></p>

* `Update=-1` in the [Rainmeter] section.
* There are not sections having a `DynamicVariables=1`
* Using a Mouse.dll plugin to grab the scrollbar button.
* Advanced context menus with sub-menus.

`RunCommand.curl.ini`

```ini

;;20210308
;;UTF-16LE BOM / UCS-2 LE BOM

[Variables]
CONTENT_HEIGHT=0
CURRENT_CONTENT=msResponseHeader
CRNT_Y=0
FONT_HEIGHT=18
FONT_NAME=Segoe UI
FONT_SIZE=10
FONT_WEIGHT=600
INIT_Y=0
LOCK_SKIN=0
SCROLLBAR_BUTTON_HEIGHT=20
SKIN_HEIGHT=320
SKIN_WIDTH=480
URL=https://checkip.amazonaws.com/
USER_AGENT="-A "Mozilla/5.0 (iPhone; CPU iPhone OS 14_4 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/14.0 Mobile/15E148 Safari/604.1""
ACT0=[!WriteKeyValue Variables CALLER_CONFIG "#CURRENTCONFIG#" "[#*FP*]"][!WriteKeyValue Variables CALLER_FILE "#CURRENTFILE#" "[#*FP*]"]

[msScript]
Measure=Script
ScriptFile=#CURRENTPATH#RunCommand.curl.lua
Disabled=1
;;Script measure | https://docs.rainmeter.net/manual/measures/script/

[msRunCommand]
Measure=Plugin
Plugin=RunCommand
Parameter=curl.exe -s -i -L --url #URL# #USER_AGENT#
OutputType=UTF8
Timeout=-1
FinishAction=[!EnableMeasure msAction_Toggle_ScrollBar][!EnableMeasure msAction_UpdateContent][!EnableMeasureGroup groupResponse][!SetOptionGroup groupResponse String "[#CURRENTSECTION#]"][!UpdateMeasureGroup groupResponse]
;;RunCommand plugin | https://docs.rainmeter.net/manual/plugins/runcommand/

[msResponseHeader]
Measure=String
RegExpSubstitute=1
Substitute="^(?(?!HTTP\/\d)[\s\S]+)":"","^(HTTP\/\d[\s\S]+?)\n{2,}(?!HTTP\/\d)[\s\S]+$":"\1"
Disabled=1
Group=groupResponse
;;Substitute | https://docs.rainmeter.net/manual/measures/general-options/substitute/
;;Newline | https://en.wikipedia.org/wiki/Newline | Unix \n, Windows \r\n, Mac \r
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.

[msResponseBody]
Measure=String
RegExpSubstitute=1
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.
Substitute="^(?(?!HTTP\/\d)[\s\S]+)":"","^HTTP\/\d[\s\S]+?\n{2,}(?!HTTP\/\d)([\s\S]+)$":"\1"
Disabled=1
Group=groupResponse
OnUpdateAction=[!UpdateMeasure msAction_UpdateContent]

[msAction_UpdateContent]
Measure=String
OnUpdateAction=[!SetVariable CRNT_Y "#INIT_Y#"][!CommandMeasure msScript "setHEIGHT('mtFontHeight','FONT_HEIGHT')"][!SetOption mtContent Y #INIT_Y#][!UpdateMeter mtContent][!CommandMeasure msScript "setHEIGHT('mtContent','CONTENT_HEIGHT')"][!SetOption msMouse DynamicVariables 0][!UpdateMeasure msMouse][!SetOption mtVrtScrollBarButton Y "[mtHeader:YH]"][!SetOptionGroup grDynamicMeters DynamicVariables 0][!UpdateMeterGroup grDynamicMeters][!SetOption msAction_Toggle_ScrollBar DynamicVariables 0][!UpdateMeasure msAction_Toggle_ScrollBar][!Redraw]
Disabled=1

[msAction_LOCK_SKIN]
Measure=String
IfCondition=1=#LOCK_SKIN#
IfTrueAction=[!Draggable 0][!SetVariable MENU1 "Lock the skin [\x2714]"]
IfFalseAction=[!Draggable 1][!SetVariable MENU1 "Lock the skin"]
;;IfConditions | https://docs.rainmeter.net/manual/measures/general-options/ifconditions/

[msAction_Toggle_ScrollBar]
Measure=String
IfCondition=#CONTENT_HEIGHT#>[mtContentContainer:H]
IfTrueAction=[!EnableMouseAction mtContentContainer "MouseScrollDownAction|MouseScrollUpAction"][!ShowMeterGroup grScrollBar]
IfFalseAction=[!DisableMouseAction mtContentContainer "MouseScrollDownAction|MouseScrollUpAction"][!HideMeterGroup grScrollBar]
Disabled=1
;;EnableMouseAction | https://docs.rainmeter.net/manual/bangs/#EnableMouseAction

[msMouse]
Measure=Plugin
Plugin=Mouse
RelativeToSkin=1
RequireDragging=1
;;60=[mtBar:H]+[mtHeader:H]
LeftMouseDragAction=[!SetOption mtVrtScrollBarButton Y "(Clamp($MouseY$-#SCROLLBAR_BUTTON_HEIGHT#/2,60,#SKIN_HEIGHT#-#SCROLLBAR_BUTTON_HEIGHT#))"][!UpdateMeter mtVrtScrollBarButton][!Redraw]
LeftMouseUpAction=[!CommandMeasure #CURRENTSECTION# "Stop"][!SetVariable CRNT_Y "(Clamp(-((#CONTENT_HEIGHT#-[mtContentContainer:H])*(([mtVrtScrollBarButton:Y]-60)/([mtVrtScrollBarArea:H]-#SCROLLBAR_BUTTON_HEIGHT#))),(-(#CONTENT_HEIGHT#-[mtContentContainer:H])),#INIT_Y#))"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw][!Delay 100][!EnableMouseAction mtVrtScrollBarArea "LeftMouseUpAction"]
;DynamicVariables=1
;;Mouse plugin | https://github.com/NighthawkSLO/Mouse.dll/wiki/Documentation

[stContent]
FontColor=000000DE
FontFace=#FONT_NAME#
FontSize=#FONT_SIZE#
FontWeight=#FONT_WEIGHT#

[mtFontHeight]
Meter=String
MeterStyle=stContent
Text=.
FontColor=00000000
Hidden=0

[mtBackground]
Meter=Image
W=#SKIN_WIDTH#
H=#SKIN_HEIGHT#
SolidColor=E1E2E1FF

[mtBar]
Meter=Image
W=[mtBackground:W]
H=20
Solidcolor=1C313AFF

[stButton]
AntiAlias=1
FontColor=FFFFFF99
FontFace=Segoe UI
FontSize=10
FontWeight=700
MouseActionCursor=1
MouseLeaveAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFF99"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseOverAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFFDE"][!UpdateMeter #CURRENTSECTION#][!Redraw]
;;Mouse Actions | https://docs.rainmeter.net/manual/mouse-actions/

[mtURL]
Meter=String
MeterStyle=stButton
Text=#URL#
X=10
W=([mtBackground:W]-140)
LeftMouseUpAction=["#URL#"]
ToolTipText=#URL#
ClipString=1
;;Tooltips | https://docs.rainmeter.net/manual/meters/general-options/tooltips/

[mtButtonHeader]
Meter=String
MeterStyle=stButton
Text=Header
X=([mtBackground:W]-95)
W=50
StringAlign=Center
LeftMouseUpAction=[!SetVariable CURRENT_CONTENT "msResponseHeader"][!UpdateMeter mtContent][!UpdateMeasure msAction_UpdateContent]
;;StringAlign | https://docs.rainmeter.net/manual/meters/string/#StringAlign

[mtButtonBody]
Meter=String
MeterStyle=stButton
Text=Body
X=([mtBackground:W]-50-10+25)
W=50
StringAlign=Center
LeftMouseUpAction=[!SetVariable CURRENT_CONTENT "msResponseBody"][!UpdateMeter mtContent][!UpdateMeasure msAction_UpdateContent]

[mtHeader]
Meter=Image
X=0
Y=[mtBar:YH]
W=[mtBackground:W]
H=40
Solidcolor=445963FF

[mtHeaderTitle]
Meter=String
Text=RunCommand plugin & curl.exe
X=0
Y=0r
W=([mtBackground:W]-20)
AntiAlias=1
FontColor=FFFFFFDE
FontFace=Segoe UI
FontSize=20
Padding=10,0,10,0

[mtContentContainer]
Meter=Image
X=10
Y=([mtHeader:YH]+10)
W=([mtBackground:W]-20)
H=([mtBackground:H]-[mtHeader:YH]-20)
Group=grDynamicMeters
SolidColor=FFFFFFFF
MouseScrollDownAction=[!SetVariable CRNT_Y "(#CONTENT_HEIGHT#>[#CURRENTSECTION#:H]?(Clamp(([#CRNT_Y]-(#FONT_HEIGHT#*3)),(-(#CONTENT_HEIGHT#-[#CURRENTSECTION#:H])),#INIT_Y#)):#INIT_Y#)"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!SetOption mtVrtScrollBarButton Y (#CONTENT_HEIGHT#<=[#CURRENTSECTION#:H]?[mtHeader:YH]:(60+([mtBackground:H]-[mtHeader:YH]-#SCROLLBAR_BUTTON_HEIGHT#)*(ABS([#CRNT_Y])/(#CONTENT_HEIGHT#-[#CURRENTSECTION#:H]))))][!UpdateMeter mtVrtScrollBarButton][!Redraw]
MouseScrollUpAction=[!SetVariable CRNT_Y "(#CONTENT_HEIGHT#>[#CURRENTSECTION#:H]?(Clamp(([#CRNT_Y]+(#FONT_HEIGHT#*3)),(-(#CONTENT_HEIGHT#-[#CURRENTSECTION#:H])),#INIT_Y#)):#INIT_Y#)"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!SetOption mtVrtScrollBarButton Y (#CONTENT_HEIGHT#<=[#CURRENTSECTION#:H]?[mtHeader:YH]:(60+([mtBackground:H]-[mtHeader:YH]-#SCROLLBAR_BUTTON_HEIGHT#)*(ABS([#CRNT_Y])/(#CONTENT_HEIGHT#-[#CURRENTSECTION#:H]))))][!UpdateMeter mtVrtScrollBarButton][!Redraw]
;;Container | https://docs.rainmeter.net/manual/meters/general-options/container/

[mtContent]
Meter=String
MeterStyle=stContent
MeasureName=#CURRENT_CONTENT#
Y=#INIT_Y#
W=[mtContentContainer:W]
AntiAlias=1
Container=mtContentContainer
Group=grDynamicMeters
;;If ClipString=1 or 2, It can not get proper CONTENT_HEIGHT with huge strings. `function setHEIGHT(MeterName, VariableName)` always set variable 9985 or 9986.
ClipString=0
;;ClipString | https://docs.rainmeter.net/manual/meters/string/#ClipString
;;Wrapping Text | https://docs.rainmeter.net/tips/wrapping-text/

[mtVrtScrollBarArea]
Meter=Image
X=(#SKIN_WIDTH#-15)
Y=[mtHeader:YH]
W=15
H=(#SKIN_HEIGHT#-[mtHeader:YH])
Group=grScrollBar|grDynamicMeters
Hidden=1
SolidColor=FFFFFF33
LeftMouseDownAction=[]
LeftMouseUpAction=[!SetOption mtVrtScrollBarButton Y "(Clamp(60+$MouseY$-#SCROLLBAR_BUTTON_HEIGHT#/2,60,#SKIN_HEIGHT#-#SCROLLBAR_BUTTON_HEIGHT#))"][!UpdateMeter mtVrtScrollBarButton][!SetVariable CRNT_Y "(Clamp(-((#CONTENT_HEIGHT#-[mtContentContainer:H])*(([mtVrtScrollBarButton:Y]-60)/([mtVrtScrollBarArea:H]-#SCROLLBAR_BUTTON_HEIGHT#))),(-(#CONTENT_HEIGHT#-[mtContentContainer:H])),#INIT_Y#))"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw]

[mtVrtScrollBarButton]
Meter=Image
X=(#SKIN_WIDTH#-14)
Y=[mtHeader:YH]
W=13
H=#SCROLLBAR_BUTTON_HEIGHT#
Group=grScrollBar|grDynamicMeters
Hidden=1
SolidColor=CDCDCDFF
LeftMouseDownAction=[!DisableMouseAction mtVrtScrollBarArea "LeftMouseUpAction"][!CommandMeasure msMouse "Start"]
;;Button Height is fixed.

[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=URL [\x23F5]
ContextAction=[!SetVariable FP "#ROOTCONFIGPATH#@ContextMenus\URL.ini"]#ACT0#[!WriteKeyValue Variables VARIABLE_NAME "URL" "[#FP]"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "URL.ini"]
ContextTitle2=User-Agent [\x23F5]
ContextAction2=[!SetVariable FP "#ROOTCONFIGPATH#@ContextMenus\UserAgent.ini"]#ACT0#[!WriteKeyValue Variables VARIABLE_NAME "USER_AGENT" "[#FP]"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "UserAgent.ini"]
ContextTitle3=-
ContextAction3=[]
ContextTitle4=Font &Name [\x23F5]
ContextAction4=[!SetVariable FP "#ROOTCONFIGPATH#@ContextMenus\FontName.ini"]#ACT0#[!WriteKeyValue Variables VARIABLE_NAME "FONT_NAME" "[#FP]"][!WriteKeyValue Variables CURRENT_VALUE "#FONT_NAME#" "[#FP]"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "FontName.ini"]
ContextTitle5=Font &Size [\x23F5]
ContextAction5=[!SetVariable FP "#ROOTCONFIGPATH#@ContextMenus\FontSize.ini"]#ACT0#[!WriteKeyValue Variables VARIABLE_NAME "FONT_SIZE" "[#FP]"][!WriteKeyValue Variables CURRENT_VALUE "#FONT_SIZE#" "[#FP]"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "FontSize.ini"]
ContextTitle6=Font &Weight [\x23F5]
ContextAction6=[!SetVariable FP "#ROOTCONFIGPATH#@ContextMenus\FontWeight.ini"]#ACT0#[!WriteKeyValue Variables VARIABLE_NAME "FONT_WEIGHT" "[#FP]"][!WriteKeyValue Variables CURRENT_VALUE "#FONT_WEIGHT#" "[#FP]"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "FontWeight.ini"]
ContextTitle7=-
ContextAction7=[]
ContextTitle8=300 x 200
ContextAction8=[!WriteKeyValue Variables SKIN_WIDTH 300][!WriteKeyValue Variables SKIN_HEIGHT 200][!Refresh]
ContextTitle9=480 x 320
ContextAction9=[!WriteKeyValue Variables SKIN_WIDTH 480][!WriteKeyValue Variables SKIN_HEIGHT 320][!Refresh]
ContextTitle10=600 x 400
ContextAction10=[!WriteKeyValue Variables SKIN_WIDTH 600][!WriteKeyValue Variables SKIN_HEIGHT 400][!Refresh]
ContextTitle11=960 x 640
ContextAction11=[!WriteKeyValue Variables SKIN_WIDTH 960][!WriteKeyValue Variables SKIN_HEIGHT 640][!Refresh]
ContextTitle12=1200 x 800
ContextAction12=[!WriteKeyValue Variables SKIN_WIDTH 1200][!WriteKeyValue Variables SKIN_HEIGHT 800][!Refresh]
ContextTitle13=-
ContextAction13=[]
ContextTitle14=&Copy to clipboard
ContextAction14=[!SetClip [#CURRENT_CONTENT#]]
ContextTitle15=#MENU1#
ContextAction15=[!WriteKeyValue Variables LOCK_SKIN (1-#LOCK_SKIN#)][!SetVariable LOCK_SKIN (1-#LOCK_SKIN#)][!SetOption msAction_LOCK_SKIN DynamicVariables 0][!UpdateMeasure msAction_LOCK_SKIN]
ContextTitle16=-
ContextAction16=[]
ContextTitle17=Skin menu...
ContextAction17=[!SkinMenu]
ContextTitle18=&Edit skin
ContextAction18=[!EditSkin]
ContextTitle19=&Refresh skin
ContextAction19=[!Refresh]
ContextTitle20=&Unload skin
ContextAction20=[!DeactivateConfig]
RightMouseUpAction=[!SkinCustomMenu]
MouseActionCursor=0
OnRefreshAction=[!CommandMeasure msRunCommand "Run"]
;;Context options | https://docs.rainmeter.net/manual/skins/rainmeter-section/#Context
;;OnRefreshAction | https://docs.rainmeter.net/manual/skins/rainmeter-section/#OnRefreshAction

[Metadata]
Name=RunCommand+curl
Author=https://github.com/nek7u
Version=20210308
License=Feel free to copy and use these codes.
Information=Displays HTTP response headers and response body.|Testing a capability of RunCommand Plugin + curl.exe.|Requires Windows 10 1803 or later, Rainmeter4.3 or later.
;;Scrolling Text in a Container by jsmorley | https://forum.rainmeter.net/viewtopic.php?t=31531
;;Advanced context menus by jsmorley | https://forum.rainmeter.net/viewtopic.php?t=20050
;;Mouse.dll plugin by NighthawkSLO | https://github.com/NighthawkSLO/Mouse.dll
;;Color Tool by Material Design | https://material.io/resources/color/

```

`RunCommand.curl.lua`

```lua
--20210220
--UTF-16LE BOM / UCS-2 LE BOM

function setHEIGHT(MeterName, VariableName)
	local m = SKIN:GetMeter(MeterName)
	SKIN:Bang('!SetVariable', VariableName, (nil~=m and m:GetH() or 0))
end

```

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>