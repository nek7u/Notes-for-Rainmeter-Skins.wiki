### Topics  

* [How to reduce a cpu and memory usage of Rainmeter skins](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Reduce-a-cpu-and-memory-usage)  
* [Sections load order on Skin load](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Sections-load-order-on-Skin-load)  
* [Advanced Usage of Nesting Variables](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Advanced-Usage-of-Nesting-Variables)  
* [Some Rainmeter Skin codes](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Some-Rainmeter-Skin-codes)  
* [What is the best Regular expressions for WebaParser measure to fetch a whole contents?](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-RegExp)  
* [WebParser measure and curl.exe features comparation](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-v.s.-curl.exe)  

***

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

<details><summary>Animated Preview</summary>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/RunCommand.curl.gif)  

</details>

<details><summary>Download</summary>

[RunCommand+curl_20210227.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/20210227/RunCommand+curl_20210227.rmskin)  (120 KB, github.com)  
SHA256 `0ad7d6c1ee9896bb7340094216d9bbea72cc9a0103498d27175c847df4303e51`

</details>

<details><summary>A part of codes</summary>

* `Update=-1` in the [Rainmeter] section.
* There are not sections having a `DynamicVariables=1`
* Using a Mouse.dll plugin to grab the scrollbar button.
* Advanced context menus with tree structures.

`RunCommand.curl.ini`

```ini

;;20210227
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
URL=https://twitter.com/
USER_AGENT="-A "Mozilla/5.0 (iPhone; CPU iPhone OS 14_4 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/14.0 Mobile/15E148 Safari/604.1""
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
FinishAction=[!EnableMeasure msAction_Toggle_ScrollBar][!EnableMeasure msAction_UpdateContent][!EnableMeasureGroup groupResponse][!SetOptionGroup groupResponse String "[#CURRENTSECTION#]"][!UpdateMeasureGroup groupResponse]

;;Substitute | https://docs.rainmeter.net/manual/measures/general-options/substitute/
[msResponseHeader]
Measure=String
RegExpSubstitute=1
;;Newline | https://en.wikipedia.org/wiki/Newline | Unix \n, Windows \r\n, Mac \r
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.
Substitute="^(?(?!HTTP\/\d)[\s\S]+)":"","^([\s\S]+?)[\n]{2,}(?(?!(?:HTTP\/\d))[\s\S]+)$":"\1"
Disabled=1
Group=groupResponse

[msResponseBody]
Measure=String
RegExpSubstitute=1
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.
Substitute="^(?(?!HTTP\/\d)[\s\S]+)":"","^[\s\S]+?[\n]{2,}(?(?!(?:HTTP\/\d))([\s\S]+))$":"\1"
Disabled=1
Group=groupResponse
OnUpdateAction=[!UpdateMeasure msAction_UpdateContent]

[msAction_UpdateContent]
Measure=String
OnUpdateAction=[!SetVariable CRNT_Y "#INIT_Y#"][!CommandMeasure msScript "setHEIGHT('mtFontHeight','FONT_HEIGHT')"][!SetOption mtContent Y #INIT_Y#][!UpdateMeter mtContent][!CommandMeasure msScript "setHEIGHT('mtContent','CONTENT_HEIGHT')"][!SetOption msMouse DynamicVariables 0][!UpdateMeasure msMouse][!SetOption mtVrtScrollBarButton Y "[mtHeader:YH]"][!SetOptionGroup grDynamicMeters DynamicVariables 0][!UpdateMeterGroup grDynamicMeters][!SetOption msAction_Toggle_ScrollBar DynamicVariables 0][!UpdateMeasure msAction_Toggle_ScrollBar][!Redraw]
Disabled=1

;;IfConditions | https://docs.rainmeter.net/manual/measures/general-options/ifconditions/
[msAction_LOCK_SKIN]
Measure=String
IfCondition=1=#LOCK_SKIN#
IfTrueAction=[!Draggable 0][!SetVariable MENU1 "Lock the skin [\x2714]"]
IfFalseAction=[!Draggable 1][!SetVariable MENU1 "Lock the skin"]

[msAction_Toggle_ScrollBar]
Measure=String
IfCondition=#CONTENT_HEIGHT#>[mtContentContainer:H]
IfTrueAction=[!EnableMouseAction mtContentContainer "MouseScrollDownAction|MouseScrollUpAction"][!ShowMeterGroup grScrollBar]
IfFalseAction=[!DisableMouseAction mtContentContainer "MouseScrollDownAction|MouseScrollUpAction"][!HideMeterGroup grScrollBar]
Disabled=1

;;Mouse plugin | https://github.com/NighthawkSLO/Mouse.dll/wiki/Documentation
[msMouse]
Measure=Plugin
Plugin=Mouse
RelativeToSkin=1
RequireDragging=1
;;60=[mtBar:H]+[mtHeader:H]
LeftMouseDragAction=[!SetOption mtVrtScrollBarButton Y "(Clamp($MouseY$-#SCROLLBAR_BUTTON_HEIGHT#/2,60,#SKIN_HEIGHT#-#SCROLLBAR_BUTTON_HEIGHT#))"][!UpdateMeter mtVrtScrollBarButton][!Redraw]
LeftMouseUpAction=[!CommandMeasure #CURRENTSECTION# "Stop"][!SetVariable CRNT_Y "(Clamp(-((#CONTENT_HEIGHT#-[mtContentContainer:H])*(([mtVrtScrollBarButton:Y]-60)/([mtVrtScrollBarArea:H]-#SCROLLBAR_BUTTON_HEIGHT#))),(-(#CONTENT_HEIGHT#-[mtContentContainer:H])),#INIT_Y#))"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw][!Delay 100][!EnableMouseAction mtVrtScrollBarArea "LeftMouseUpAction"]
;DynamicVariables=1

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

;;Image Meter | https://docs.rainmeter.net/manual/meters/image/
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

;;Tooltips | https://docs.rainmeter.net/manual/meters/general-options/tooltips/
[mtURL]
Meter=String
MeterStyle=stButton
Text=#URL#
X=10
W=([mtBackground:W]-140)
LeftMouseUpAction=["#URL#"]
ToolTipText=#URL#
ClipString=1

;;StringAlign | https://docs.rainmeter.net/manual/meters/string/#StringAlign
[mtButtonHeader]
Meter=String
MeterStyle=stButton
Text=Header
X=([mtBackground:W]-95)
W=50
StringAlign=Center
LeftMouseUpAction=[!SetVariable CURRENT_CONTENT "msResponseHeader"][!UpdateMeter mtContent][!UpdateMeasure msAction_UpdateContent]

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

;;Container | https://docs.rainmeter.net/manual/meters/general-options/container/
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
Group=grScrollBar|grDynamicMeters
Hidden=1
SolidColor=FFFFFF33
LeftMouseDownAction=[]
LeftMouseUpAction=[!SetOption mtVrtScrollBarButton Y "(Clamp(60+$MouseY$-#SCROLLBAR_BUTTON_HEIGHT#/2,60,#SKIN_HEIGHT#-#SCROLLBAR_BUTTON_HEIGHT#))"][!UpdateMeter mtVrtScrollBarButton][!SetVariable CRNT_Y "(Clamp(-((#CONTENT_HEIGHT#-[mtContentContainer:H])*(([mtVrtScrollBarButton:Y]-60)/([mtVrtScrollBarArea:H]-#SCROLLBAR_BUTTON_HEIGHT#))),(-(#CONTENT_HEIGHT#-[mtContentContainer:H])),#INIT_Y#))"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw]

;;Button Height is fixed.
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

;;Context options | https://docs.rainmeter.net/manual/skins/rainmeter-section/#Context
;;OnRefreshAction | https://docs.rainmeter.net/manual/skins/rainmeter-section/#OnRefreshAction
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

[Metadata]
Name=RunCommand+curl
Author=https://github.com/nek7u
Version=20210227
License=Feel free to copy and use these codes.
Information=Displays HTTP response headers and response body.|Testing a possibility of RunCommand Plugin + curl.exe.|Requires Windows 10 1803 or later, Rainmeter4.3 or later.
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
