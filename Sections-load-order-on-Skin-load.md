

## Sections load order on Skin load

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/LoadOrder.png)

### Outline
1. Start Skin load
2. Execute function `Initialize()` in the Lua Script.
3. Update All Measures by defined order.
4. Update All Meters by defined order.
5. Exectute `OnUpdateAction` action in the [Rainmeter] section.
6. Exectute `OnRefreshAction` action in the [Rainmeter] section.  
-Next Update-  
7. Update All Measures by defined order.
8. Update All Meters by defined order.
9. Exectute `OnUpdateAction` action in the [Rainmeter] section.  
-Next Update-  
10. Update All Measures by defined order.
11. Update All Meters by defined order.
12. Exectute `OnUpdateAction` action in the [Rainmeter] section.


### Numbering the load order to the sections

<details><summary>Skin.ini</summary>

```ini
[Rainmeter]
Update=1000
AccurateText=1
;;#18 OnUpdateAction
OnUpdateAction=[]
;;#19 OnRefreshAction
OnRefreshAction=[]
OnCloseAction=[]

[Variables]
@Include1=#CURRENTPATH#Alpha.inc

[MeasureCounter]
Measure=Calc
Formula=Counter
;;#4 OnUpdateAction
OnUpdateAction=[]
OnChangeAction=[]

[MeasureString]
Measure=String
;;#5 IfCondition
IfCondition=1=1
IfTrueAction=[]
IfFalseAction=[]
;;#6 IfMatch
IfMatch=.
IfMatchAction=[]
IfNotMatchAction=[]
;;#7 OnUpdateAction
OnUpdateAction=[]

[MeasureScript]
Measure=Script
ScriptFile=#CURRENTPATH#Script.lua
;;#9 OnUpdateAction
OnUpdateAction=[]

[MeasureCalc]
Measure=Calc
Formula=0
;;#10 IfActions(Above, Below, Equal)
IfAboveValue=0
IfAboveAction=[]
IfBelowValue=1
IfBelowAction=[]
;;#11 IfCondition
IfCondition=1=1
IfTrueAction=[]
IfFalseAction=[]
;;#12 OnUpdateAction
OnUpdateAction=[]

[MeterString]
Meter=String
Text=TEMPLATE
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
;;#16 OnUpdateAction
OnUpdateAction=[]

[SectionName]
@Include2=#CURRENTPATH#Beta.inc
```

</details>

<details><summary>Alpha.inc</summary>

```ini
[MeasureString2]
Measure=String
;;#2 OnUpdateAction
OnUpdateAction=[]

[MeasureCalc2]
Measure=Calc
Formula=0
;;#3 OnUpdateAction
OnUpdateAction=[]

[MeterString2]
Meter=String
Text=TEMPLATE
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
;;#15 OnUpdateAction
OnUpdateAction=[]
```

</details>

<details><summary>Beta.inc</summary>

```ini
[MeasureString3]
Measure=String
;;#13 OnUpdateAction
OnUpdateAction=[]

[MeasureCalc3]
Measure=Calc
Formula=0
;;#14 OnUpdateAction
OnUpdateAction=[]

[MeterString3]
Meter=String
Text=TEMPLATE
AntiAlias=1
FontColor=000000DE
FontFace=Segoe UI
FontSize=20
SolidColor=00000001
;;#17 OnUpdateAction
OnUpdateAction=[]
```

</details>

<details><summary>Script.lua</summary>

```lua
--#1 Initialize()
function Initialize()

end

--#8 Update()
function Update()

end
```

</details>

> [@Include Guide](https://docs.rainmeter.net/tips/include-guide/), [`Formula=Counter`](https://docs.rainmeter.net/manual/measures/calc/#Formulas) - Rainmeter Docs  
> [How a skin is updated](https://forum.rainmeter.net/viewtopic.php?t=34774) - Rainmeter Forum  

