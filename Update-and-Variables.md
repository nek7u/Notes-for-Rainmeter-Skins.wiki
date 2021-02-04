<details>

```ini
[Rainmeter]
;Update=1000
Update=-1
DefaultUpdateDivider=-1
AccurateText=1
OnRefreshAction=[!About Log]

[Variables]
VAR=0

[Style1]
X=4R
Antialias=1
FontFace=Courier New
FontSize=48
DynamicVariables=1
SolidColor=EFEFEFFF
FontColor=171717FF
FontWeight=700

[Meter1]
Meter=String
MeterStyle=Style1
LeftMouseUpAction=[!Log "#CURRENTSECTION# | Click | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"]
MouseScrollUpAction=[!SetVariable VAR "(#VAR#+1)"][!Log "#CURRENTSECTION# | ScrollUp | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"]
MouseScrollDownAction=[!SetVariable VAR "(#VAR#-1)"][!Log "#CURRENTSECTION# | ScrollDown | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"]
Text=1

[Meter2]
Meter=String
MeterStyle=Style1
LeftMouseUpAction=[!Log "#CURRENTSECTION# | Click | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"]
MouseScrollUpAction=[!SetVariable VAR "(#VAR#+1)"][!Log "#CURRENTSECTION# | ScrollUp | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"][!UpdateMeter #CURRENTSECTION#]
MouseScrollDownAction=[!SetVariable VAR "(#VAR#-1)"][!Log "#CURRENTSECTION# | ScrollDown | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"][!UpdateMeter #CURRENTSECTION#]
Text=2

[Meter3]
Meter=String
MeterStyle=Style1
LeftMouseUpAction=[!Log "#CURRENTSECTION# | Click | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"]
MouseScrollUpAction=[!SetVariable VAR "([#VAR]+1)"][!Log "#CURRENTSECTION# | ScrollUp | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"]
MouseScrollDownAction=[!SetVariable VAR "([#VAR]-1)"][!Log "#CURRENTSECTION# | ScrollDown | #*VAR*#=#VAR#, [#*VAR*]=[#VAR]"]
Text=3
```
</details>


> [Update](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Update) - Rainmeter Docs  
> [Nesting Variables](https://docs.rainmeter.net/manual/variables/nesting-variables/) - Rainmeter Docs  
> [Mouse Actions](https://docs.rainmeter.net/manual/mouse-actions/) - Rainmeter Docs  