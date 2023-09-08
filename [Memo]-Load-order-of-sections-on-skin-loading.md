### Outline
0. Start a Skin loading
1. Defines variables.
2. Initialize Meters.
3. Initialize Measures.
4. Execute function `Initialize()` in the Lua Script.
5. Update All Measures by defined order.
6. Update All Meters by defined order.
7. Redraw all meters.
8. Exectute `OnUpdateAction` in the [Rainmeter] section.
9. Exectute `OnRefreshAction` in the [Rainmeter] section.  
-Next Update-  
10. Update All Measures by defined order.
11. Update All Meters by defined order.
12. Exectute `OnUpdateAction` in the [Rainmeter] section.  
-Next Update-  
13. Update All Measures by defined order.
14. Update All Meters by defined order.
15. Exectute `OnUpdateAction` in the [Rainmeter] section.

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/LoadOrder.png)

### Numbering the load order to the sections

`#1` - `#20`

<details><summary>Skin.ini</summary>

```ini
[Rainmeter]
Update=1000
AccurateText=1
;;#19 OnUpdateAction
OnUpdateAction=[]
;;#20 OnRefreshAction
OnRefreshAction=[]
OnCloseAction=[]

;;#1 Defines variables
[Variables]
@Include1=#CURRENTPATH#Alpha.inc

[MeasureCounter]
Measure=Calc
Formula=Counter
;;#5 OnUpdateAction
OnUpdateAction=[]
OnChangeAction=[]

[MeasureString]
Measure=String
;;#6 IfCondition
IfCondition=1=1
IfTrueAction=[]
IfFalseAction=[]
;;#7 IfMatch
IfMatch=.
IfMatchAction=[]
IfNotMatchAction=[]
;;#8 OnUpdateAction
OnUpdateAction=[]

[MeasureScript]
Measure=Script
ScriptFile=#CURRENTPATH#Script.lua
;;#10 OnUpdateAction
OnUpdateAction=[]

[MeasureCalc]
Measure=Calc
Formula=0
;;#11 IfActions(Above, Below, Equal)
IfAboveValue=0
IfAboveAction=[]
IfBelowValue=1
IfBelowAction=[]
;;#12 IfCondition
IfCondition=1=1
IfTrueAction=[]
IfFalseAction=[]
;;#13 OnUpdateAction
OnUpdateAction=[]

[MeterString]
Meter=String
Text=TEMPLATE
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
;;#17 OnUpdateAction
OnUpdateAction=[]

[SectionName]
@Include2=#CURRENTPATH#Beta.inc
```

</details>

<details><summary>Alpha.inc</summary>

```ini
[MeasureString2]
Measure=String
;;#3 OnUpdateAction
OnUpdateAction=[]

[MeasureCalc2]
Measure=Calc
Formula=0
;;#4 OnUpdateAction
OnUpdateAction=[]

[MeterString2]
Meter=String
Text=TEMPLATE
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
;;#16 OnUpdateAction
OnUpdateAction=[]
```

</details>

<details><summary>Beta.inc</summary>

```ini
[MeasureString3]
Measure=String
;;#14 OnUpdateAction
OnUpdateAction=[]

[MeasureCalc3]
Measure=Calc
Formula=0
;;#15 OnUpdateAction
OnUpdateAction=[]

[MeterString3]
Meter=String
Text=TEMPLATE
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
;;#18 OnUpdateAction
OnUpdateAction=[]
```

</details>

<details><summary>Script.lua</summary>

```lua
--#2 Initialize()
function Initialize()

end

--#9 Update()
function Update()

end
```

</details>

> [@Include Guide](https://docs.rainmeter.net/tips/include-guide/), [`Formula=Counter`](https://docs.rainmeter.net/manual/measures/calc/#Formulas) - Rainmeter Docs  
> [How a skin is updated](https://forum.rainmeter.net/viewtopic.php?t=34774) - Rainmeter Forum  

