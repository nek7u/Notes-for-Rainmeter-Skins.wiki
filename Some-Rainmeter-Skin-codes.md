![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/ToggleN.png) Skin: Toggle a number by scrolling the mouse wheel.
<details><summary>Code</summary>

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

***

<img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/RunCommand.curl.png" width="240" height="160" /> Skin: Displays HTTP response headers and response body. Testing a possibility of RunCommand Plugin + curl.exe.  

<details><summary>Animated Demo</summary>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/RunCommand.curl.gif)  

</details>

<details><summary>Download</summary>

[RunCommand+curl_20210219.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/20210219/RunCommand+curl_20210219.rmskin)  (120 KB, github.com)  
SHA256 `1644b91b28a2d49acf696cda95878ee140e506d8c76fe38d0521fde363928435`

</details>

<details><summary>Code</summary>

* `Update=-1` in the [Rainmeter] section.
* There are not sections those have a `DynamicVariables=1`
* Using a Mouse.dll plugin to grab a scrollbar button.
* Advanced context menus with tree structures.

`RunCommand.curl.ini`

```ini

;;20210219
;;UTF-16LE BOM / UCS-2 LE BOM

[Variables]
FONT_HEIGHT=18
CRNT_Y=0
INIT_Y=0
CONTENT_HEIGHT=0
FONT_NAME=Segoe UI
FONT_SIZE=10
FONT_WEIGHT=500
SKIN_WIDTH=480
SKIN_HEIGHT=320
LOCK_SKIN=1
URL=https://twitter.com/
USER_AGENT="-A "Mozilla/5.0 (Linux; Android 11) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.152 Mobile Safari/537.36""
ACT0=[!WriteKeyValue Variables CALLER_CONFIG "#CURRENTCONFIG#" "[#*FP*]"][!WriteKeyValue Variables CALLER_FILE "#CURRENTFILE#" "[#*FP*]"]

;;Script measure | https://docs.rainmeter.net/manual/measures/script/
[msScript]
Measure=Script
ScriptFile=#CURRENTPATH#RunCommand.curl.lua
Disabled=1

;;RunCommand plugin | https://docs.rainmeter.net/manual/plugins/runcommand/
[msRunCommand]
Measure=Plugin
Plugin=RunCommand
Parameter=curl.exe -s -i -L --url #URL# #USER_AGENT#
OutputType=UTF8
Timeout=-1
FinishAction=[!CommandMeasure msScript "setFONT_HEIGHT('mtFontHeight')"][!HideMeter mtFontHeight][!EnableMeasureGroup groupResponse][!SetOptionGroup groupResponse String "[#CURRENTSECTION#]"][!UpdateMeasureGroup groupResponse]

;;Substitute | https://docs.rainmeter.net/manual/measures/general-options/substitute/
[msResponseHeader]
Measure=String
RegExpSubstitute=1
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.
Substitute="^([\s\S]+?)[\n]{2,}(?(?!(?:HTTP\/))[\s\S]+)$":"\1"
Group=groupResponse
Disabled=1

[msResponseBody]
Measure=String
RegExpSubstitute=1
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.
Substitute="^[\s\S]+?[\n]{2,}(?(?!(?:HTTP\/))([\s\S]+))$":"\1"
Group=groupResponse
OnUpdateAction=[!UpdateMeter mtContent][!CommandMeasure msScript "setCONTENT_HEIGHT('mtContent')"][!SetOption msAction_Toggle_ScrollBar DynamicVariables 0][!UpdateMeasure msAction_Toggle_ScrollBar][!Redraw]
Disabled=1

[msAction_LOCK_SKIN]
Measure=String
IfCondition=1=#LOCK_SKIN#
IfTrueAction=[!Draggable 0][!SetVariable MENU1 "Lock the skin [\x2714]"]
IfFalseAction=[!Draggable 1][!SetVariable MENU1 "Lock the skin"]

[msAction_Toggle_ScrollBar]
Measure=String
;;60=[mtBar:H]+[mtHeader:H], 20=#SKIN_HEIGHT#-[mtBar:H]-[mtHeader:H]-[mtContentContainer:H]
IfCondition=#CONTENT_HEIGHT#>(#SKIN_HEIGHT#-60-20)
IfTrueAction=[!ShowMeterGroup grScrollBar]
IfFalseAction=[!HideMeterGroup grScrollBar]

;;Mouse plugin | https://github.com/NighthawkSLO/Mouse.dll/wiki/Documentation
[msMouse]
Measure=Plugin
Plugin=Mouse
;;10=[mtVrtScrollBarButton:H]/2, 60=[mtBar:H]+[mtHeader:H], 20=[mtVrtScrollBarButton:H]
LeftMouseDragAction=[!SetOption mtVrtScrollBarButton Y "(Clamp($MouseY$-10,60,#SKIN_HEIGHT#-20))"][!UpdateMeter mtVrtScrollBarButton][!Redraw]
LeftMouseUpAction=[!CommandMeasure #CURRENTSECTION# "Stop"][!SetVariable CRNT_Y "(Clamp(-(([#CONTENT_HEIGHT]-[mtContentContainer:H])*(([mtVrtScrollBarButton:Y]-60)/([mtVrtScrollBarArea:H]-[mtVrtScrollBarButton:H]))),(-([#CONTENT_HEIGHT]-[mtContentContainer:H])),#INIT_Y#))"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw][!Delay 100][!EnableMouseAction mtVrtScrollBarArea "LeftMouseUpAction"]
RelativeToSkin=1
RequireDragging=1
;DynamicVariables=1

[stContent]
FontColor=000000DE
FontFace=#FONT_NAME#
FontSize=#FONT_SIZE#
FontWeight=#FONT_WEIGHT#

[mtFontHeight]
Meter=String
MeterStyle=stContent
FontColor=00000000
Text=.[\x3000]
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

;;Mouse Actions | https://docs.rainmeter.net/manual/mouse-actions/
[stButton]
AntiAlias=1
FontColor=FFFFFF99
FontFace=Segoe UI
FontSize=10
FontWeight=700
MouseActionCursor=1
MouseLeaveAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFF99"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseOverAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFFDE"][!UpdateMeter #CURRENTSECTION#][!Redraw]

[mtURL]
Meter=String
MeterStyle=stButton
Text=#URL#
X=10
LeftMouseUpAction=["#URL#"]

[mtButtonHeader]
Meter=String
MeterStyle=stButton
Text=Header
X=([mtBackground:W]-95)
W=50
StringAlign=Center
LeftMouseUpAction=[!SetOption mtContent MeasureName "msResponseHeader"][!SetVariable CRNT_Y #INIT_Y#][!SetOption mtContent Y #INIT_Y#][!UpdateMeter mtContent][!SetOption mtVrtScrollBarButton Y "[mtHeader:YH]"][!UpdateMeter mtVrtScrollBarButton][!CommandMeasure msScript "setCONTENT_HEIGHT('mtContent')"][!SetOption msAction_Toggle_ScrollBar DynamicVariables 0][!UpdateMeasure msAction_Toggle_ScrollBar][!Redraw]

[mtButtonBody]
Meter=String
MeterStyle=stButton
Text=Body
X=([mtBackground:W]-50-10+25)
W=50
StringAlign=Center
LeftMouseUpAction=[!SetOption mtContent MeasureName "msResponseBody"][!SetVariable CRNT_Y #INIT_Y#][!SetOption mtContent Y #INIT_Y#][!UpdateMeter mtContent][!SetOption mtVrtScrollBarButton Y "[mtHeader:YH]"][!UpdateMeter mtVrtScrollBarButton][!CommandMeasure msScript "setCONTENT_HEIGHT('mtContent')"][!SetOption msAction_Toggle_ScrollBar DynamicVariables 0][!UpdateMeasure msAction_Toggle_ScrollBar][!Redraw]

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

;;Container | https://docs.rainmeter.net/manual/meters/general-options/container/
[mtContentContainer]
Meter=Image
X=10
Y=([mtHeader:YH]+10)
W=([mtBackground:W]-20)
H=([mtBackground:H]-[mtBar:H]-[mtHeader:H]-20)
SolidColor=FFFFFFFF
MouseScrollDownAction=[!SetVariable CRNT_Y "([#CONTENT_HEIGHT]>[#CURRENTSECTION#:H]?(Clamp(([#CRNT_Y]-(#FONT_HEIGHT#*3)),(-([#CONTENT_HEIGHT]-[#CURRENTSECTION#:H])),#INIT_Y#)):#INIT_Y#)"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!SetOption mtVrtScrollBarButton Y (60+([mtBackground:H]-[mtBar:H]-[mtHeader:H]-[mtVrtScrollBarButton:H])*(ABS([#CRNT_Y])/([#CONTENT_HEIGHT]-[#CURRENTSECTION#:H])))][!UpdateMeter mtVrtScrollBarButton][!Redraw]
MouseScrollUpAction=[!SetVariable CRNT_Y "([#CONTENT_HEIGHT]>[#CURRENTSECTION#:H]?(Clamp(([#CRNT_Y]+(#FONT_HEIGHT#*3)),(-([#CONTENT_HEIGHT]-[#CURRENTSECTION#:H])),#INIT_Y#)):#INIT_Y#)"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!SetOption mtVrtScrollBarButton Y (60+([mtBackground:H]-[mtBar:H]-[mtHeader:H]-[mtVrtScrollBarButton:H])*(ABS([#CRNT_Y])/([#CONTENT_HEIGHT]-[#CURRENTSECTION#:H])))][!UpdateMeter mtVrtScrollBarButton][!Redraw]

[mtContent]
Meter=String
MeterStyle=stContent
MeasureName=msResponseHeader
Y=#INIT_Y#
W=[mtContentContainer:W]
AntiAlias=1
Container=mtContentContainer
;;If ClipString=1 or 2, It can not get proper CONTENT_HEIGHT with huge strings. It always returns 9985 or 9986.
;;ClipString | https://docs.rainmeter.net/manual/meters/string/#ClipString
;;Wrapping Text | https://docs.rainmeter.net/tips/wrapping-text/
ClipString=0

;;Vertical ScrollBar
[mtVrtScrollBarArea]
Meter=Image
X=(#SKIN_WIDTH#-15)
Y=[mtHeader:YH]
W=15
H=(#SKIN_HEIGHT#-[mtHeader:YH])
SolidColor=FFFFFF33
Group=grScrollBar
Hidden=1
LeftMouseDownAction=[]
LeftMouseUpAction=[!SetOption mtVrtScrollBarButton Y "(Clamp(60+$MouseY$-10,60,#SKIN_HEIGHT#-[mtVrtScrollBarButton:H]))"][!UpdateMeter mtVrtScrollBarButton][!SetVariable CRNT_Y "(Clamp(-(([#CONTENT_HEIGHT]-[mtContentContainer:H])*(([mtVrtScrollBarButton:Y]-60)/([mtVrtScrollBarArea:H]-[mtVrtScrollBarButton:H]))),(-([#CONTENT_HEIGHT]-[mtContentContainer:H])),#INIT_Y#))"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw]

;;Button Height is fixed.
[mtVrtScrollBarButton]
Meter=Image
X=(#SKIN_WIDTH#-14)
Y=[mtHeader:YH]
W=13
H=20
SolidColor=CDCDCDFF
Group=grScrollBar
Hidden=1
LeftMouseDownAction=[!DisableMouseAction mtVrtScrollBarArea "LeftMouseUpAction"][!CommandMeasure msMouse "Start"]

[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=URL [\x23F5]
ContextAction=[!SetVariable FP "#ROOTCONFIGPATH#@ContextMenus\URL.ini"]#ACT0#[!WriteKeyValue Variables VARIABLE_NAME "URL" "[#FP]"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "URL.ini"]
ContextTitle2=User-Agent [\x23F5]
ContextAction2=[!SetVariable FP "#ROOTCONFIGPATH#@ContextMenus\userAgent.ini"]#ACT0#[!WriteKeyValue Variables VARIABLE_NAME "USER_AGENT" "[#FP]"][!ActivateConfig "#ROOTCONFIG#\@ContextMenus" "userAgent.ini"]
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
ContextTitle14=#MENU1#
ContextAction14=[!WriteKeyValue Variables LOCK_SKIN (1-#LOCK_SKIN#)][!SetVariable LOCK_SKIN (1-#LOCK_SKIN#)][!SetOption msAction_LOCK_SKIN DynamicVariables 0][!UpdateMeasure msAction_LOCK_SKIN]
ContextTitle15=-
ContextAction15=[]
ContextTitle16=Skin menu...
ContextAction16=[!SkinMenu]
ContextTitle17=&Edit skin
ContextAction17=[!EditSkin]
ContextTitle18=&Refresh skin
ContextAction18=[!Refresh]
ContextTitle19=&Unload skin
ContextAction19=[!DeactivateConfig]
RightMouseUpAction=[!SkinCustomMenu]
MouseActionCursor=0
OnRefreshAction=[!CommandMeasure msRunCommand "Run"]

[Metadata]
Name=RunCommand+curl
Author=https://github.com/nek7u
Version=20210219
License=Creative Commons BY-NC-ND 3.0
Information=Displays HTTP response headers and response body.|Testing a possibility of RunCommand Plugin + curl.exe.|Requires Windows 10, Rainmeter4.3 or later.
;;Scrolling Text in a Container by jsmorley | https://forum.rainmeter.net/viewtopic.php?t=31531
;;Mouse.dll plugin by NighthawkSLO | https://github.com/NighthawkSLO/Mouse.dll
;;Color Tool by Material Design | https://material.io/resources/color/
```

`RunCommand.curl.lua`

```lua
--20210218
--UTF-16LE BOM / UCS-2 LE BOM

function setFONT_HEIGHT(MeterName)
	local m = SKIN:GetMeter(MeterName)
	SKIN:Bang('!SetVariable', 'FONT_HEIGHT', (nil~=m and m:GetH() or 0))
end

function setCONTENT_HEIGHT(MeterName)
	local m = SKIN:GetMeter(MeterName)
	SKIN:Bang('!SetVariable', 'CONTENT_HEIGHT', (nil~=m and m:GetH() or 0))
end
```

</details>
