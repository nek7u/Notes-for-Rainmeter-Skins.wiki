### Image meter OnUpdateAction does not be executed on skin load or refresh
> [[MeterImage] OnUpdateAction doesn't be executed on skin load.](https://forum.rainmeter.net/viewtopic.php?f=5&t=37129) - Rainmeter Forum  

* If Image meter have a `DynamicVariables=1` (include temporary) `OnUpdateAction` will be executed.  

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/ImageMeter.OnUpdateAction.png)  

<details><summary>code</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1
OnRefreshAction=[!About Log]

[MeterShape]
Meter=Shape
Shape=Rectangle 0,0,20,20 | StrokeWidth 0 | Fill Color 00FFFF80
OnUpdateAction=[!Log "#CURRENTSECTION# Update"]



[MeterString]
Meter=String
Text=One
X=0R
Antialias=1
FontSize=12
SolidColor=FFFFFF80
OnUpdateAction=[!Log "#CURRENTSECTION# Update"]

[MeterImage]
Meter=Image
X=0R
W=20
H=20
SolidColor=FF00FF80
OnUpdateAction=[!Log "#CURRENTSECTION# Update"]

[MeterButton1]
Meter=String
X=0
Y=10R
Text=[Button] Update MeterImage | This does not work
Antialias=1
SolidColor=FFFF0080
LeftMouseUpAction=[!UpdateMeter MeterImage]

[MeterButton2]
Meter=String
X=0
Y=10R
Text=[Button] Update MeterImage | This works
Antialias=1
SolidColor=FFFF0080
LeftMouseUpAction=[!SetOption MeterImage DynamicVariables 0][!UpdateMeter MeterImage]

```

</details>

Log: there is not `MeterImage Update` on skin load.  
```
MeterString Update
MeterShape Update
Refreshing skin
```
