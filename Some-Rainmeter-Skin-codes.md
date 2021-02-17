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

<details><summary>Code</summary>

`RunCommand.curl.ini`

```ini

;;20210217
;;UTF-16LE BOM / UCS-2 LE BOM

[Variables]
FONT_HEIGHT=18
CRNT_Y=0
INIT_Y=0
CONTENT_HEIGHT=0
SKIN_WIDTH=480
SKIN_HEIGHT=320
URL=https://twitter.com/
USER_AGENT=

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
FinishAction=[!SetOptionGroup groupResponse String "[#CURRENTSECTION#]"][!UpdateMeasureGroup groupResponse]

[msResponseHeader]
Measure=String
RegExpSubstitute=1
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.
Substitute="^([\s\S]+?)[\n]{2,}(?(?!(?:HTTP\/))[\s\S]+)$":"\1"
Group=groupResponse

[msResponseBody]
Measure=String
RegExpSubstitute=1
;;The following regular expression is NOT strict. This code might cause Rainmeter.exe to crash.
Substitute="^[\s\S]+?[\n]{2,}(?(?!(?:HTTP\/))([\s\S]+))$":"\1"
Group=groupResponse
OnUpdateAction=[!UpdateMeter mtContent][!Redraw][!CommandMeasure msScript "setCONTENT_HEIGHT('mtContent')"]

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

[mtURL]
Meter=String
Text=#URL#
X=10
AntiAlias=1
FontColor=FFFFFF99
FontFace=Segoe UI
FontSize=10
FontWeight=700
LeftMouseUpAction=["#URL#"]
MouseLeaveAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFF99"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseOverAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFFDE"][!UpdateMeter #CURRENTSECTION#][!Redraw]

[mtButtonHeader]
Meter=String
Text=Header
X=([mtBackground:W]-95)
W=50
AntiAlias=1
FontColor=FFFFFF99
FontFace=Segoe UI
FontSize=10
FontWeight=700
StringAlign=Center
LeftMouseUpAction=[!SetOption mtContent MeasureName "msResponseHeader"][!SetVariable CRNT_Y #INIT_Y#][!SetOption mtContent Y #INIT_Y#][!UpdateMeter mtContent][!Redraw][!CommandMeasure msScript "setCONTENT_HEIGHT('mtContent')"]
MouseLeaveAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFF99"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseOverAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFFDE"][!UpdateMeter #CURRENTSECTION#][!Redraw]

[mtButtonBody]
Meter=String
Text=Body
X=([mtBackground:W]-50-10+25)
W=50
AntiAlias=1
FontColor=FFFFFF99
FontFace=Segoe UI
FontSize=10
FontWeight=700
StringAlign=Center
LeftMouseUpAction=[!SetOption mtContent MeasureName "msResponseBody"][!SetVariable CRNT_Y #INIT_Y#][!SetOption mtContent Y #INIT_Y#][!UpdateMeter mtContent][!Redraw][!CommandMeasure msScript "setCONTENT_HEIGHT('mtContent')"]
MouseLeaveAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFF99"][!UpdateMeter #CURRENTSECTION#][!Redraw]
MouseOverAction=[!SetOption #CURRENTSECTION# FontColor "FFFFFFDE"][!UpdateMeter #CURRENTSECTION#][!Redraw]

[mtHeader]
Meter=Image
X=0
Y=[mtBar:YH]
W=[mtBackground:W]
H=40
Solidcolor=445963FF

[mtHeaderTitle]
Meter=String
Text=Plugin RunCommand.dll & curl.exe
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
H=([mtBackground:H]-[mtBar:H]-[mtHeader:H]-20)
SolidColor=FFFFFFFF
MouseScrollDownAction=[!SetVariable CRNT_Y "([#CONTENT_HEIGHT]>[#CURRENTSECTION#:H]?(Clamp(([#CRNT_Y]-(#FONT_HEIGHT#*2)),(-([#CONTENT_HEIGHT]-[#CURRENTSECTION#:H])),#INIT_Y#)):#INIT_Y#)"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw]
MouseScrollUpAction=[!SetVariable CRNT_Y "([#CONTENT_HEIGHT]>[#CURRENTSECTION#:H]?(Clamp(([#CRNT_Y]+(#FONT_HEIGHT#*2)),(-([#CONTENT_HEIGHT]-[#CURRENTSECTION#:H])),#INIT_Y#)):#INIT_Y#)"][!SetOption mtContent Y [#CRNT_Y]][!UpdateMeter mtContent][!Redraw]

[mtContent]
Meter=String
MeasureName=msResponseHeader
Y=#INIT_Y#
W=[mtContentContainer:W]
AntiAlias=1
ClipString=2
Container=mtContentContainer
FontColor=000000DE
FontFace=Segoe UI
FontSize=10
FontWeight=500

[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1
ContextTitle=https://news.yahoo.com/
ContextAction=[!WriteKeyValue Variables URL "https://news.yahoo.com/"][!Refresh]
ContextTitle2=https://twitter.com/
ContextAction2=[!WriteKeyValue Variables URL "https://twitter.com/"][!Refresh]
ContextTitle3=https://www.nintendo.com/
ContextAction3=[!WriteKeyValue Variables URL "https://www.nintendo.com/"][!Refresh]
ContextTitle4=https://www.playstation.com/
ContextAction4=[!WriteKeyValue Variables URL "https://www.playstation.com/"][!Refresh]
ContextTitle5=https://checkip.amazonaws.com/
ContextAction5=[!WriteKeyValue Variables URL "https://checkip.amazonaws.com/"][!Refresh]
ContextTitle6=-
ContextAction6=[]
ContextTitle7=curl <default>
ContextAction7=[!WriteKeyValue Variables USER_AGENT ""][!Refresh]
ContextTitle8=Chrome 88 (Windows 10)
ContextAction8=[!WriteKeyValue Variables USER_AGENT """"-A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.150 Safari/537.36"""""][!Refresh]
ContextTitle9=Firefox 85 (Windows 10)
ContextAction9=[!WriteKeyValue Variables USER_AGENT """"-A "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:85.0) Gecko/20100101 Firefox/85.0"""""][!Refresh]
ContextTitle10=Chrome 88 (Android 11)
ContextAction10=[!WriteKeyValue Variables USER_AGENT """"-A "Mozilla/5.0 (Linux; Android 11) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.152 Mobile Safari/537.36"""""][!Refresh]
ContextTitle11=Safari (iOS 14)
ContextAction11=[!WriteKeyValue Variables USER_AGENT """"-A "Mozilla/5.0 (iPhone; CPU iPhone OS 14_4 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/14.0 Mobile/15E148 Safari/604.1"""""][!Refresh]
ContextTitle12=-
ContextAction12=[]
ContextTitle13=Skin Size: 300 x 200
ContextAction13=[!WriteKeyValue Variables SKIN_WIDTH 300][!WriteKeyValue Variables SKIN_HEIGHT 200][!Refresh]
ContextTitle14=Skin Size: 480 x 320
ContextAction14=[!WriteKeyValue Variables SKIN_WIDTH 480][!WriteKeyValue Variables SKIN_HEIGHT 320][!Refresh]
ContextTitle15=Skin Size: 600 x 400
ContextAction15=[!WriteKeyValue Variables SKIN_WIDTH 600][!WriteKeyValue Variables SKIN_HEIGHT 400][!Refresh]
ContextTitle16=Skin Size: 800 x 600
ContextAction16=[!WriteKeyValue Variables SKIN_WIDTH 800][!WriteKeyValue Variables SKIN_HEIGHT 600][!Refresh]
ContextTitle17=-
ContextAction17=[]
ContextTitle18=Skin menu...
ContextAction18=[!SkinMenu]
ContextTitle19=&Edit skin
ContextAction19=[!EditSkin]
ContextTitle20=&Refresh skin
ContextAction20=[!Refresh]
ContextTitle21=&Unload skin
ContextAction21=[!DeactivateConfig]
RightMouseUpAction=[!SkinCustomMenu]
OnRefreshAction=[!CommandMeasure msRunCommand "Run"]

[Metadata]
Name=
Author=https://github.com/nek7u
Version=20210217
License=Creative Commons BY-NC-ND 3.0
Information=Displays HTTP response headers and response body.|Testing a possibility of RunCommand Plugin + curl.exe.
;;Scrolling Text in a Container by jsmorley | https://forum.rainmeter.net/viewtopic.php?t=31531


```

`RunCommand.curl.lua`

```lua
--20210216
--UTF-16LE BOM / UCS-2 LE BOM
function setCONTENT_HEIGHT(MeterName)
	local m = SKIN:GetMeter(MeterName)
	SKIN:Bang('!SetVariable', 'CONTENT_HEIGHT', (nil~=m and m:GetH() or 0))
end
```

</details>
