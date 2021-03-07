`[SectionName:ParameterName]`

> [Section Variables](https://docs.rainmeter.net/manual/variables/section-variables/) - Rainmeter Docs  

***

### Meter and Section Variables  

#### `DynamicVariables=0` is defined, and failed to get meter's position and size.  
<!-- <details><summary></summary></details> -->

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/SectionVariables.DynamicVariables01.png)  
<details><summary>code</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1

[StyleText]
AntiAlias=1
FontColor=FFFFFFDE
FontSize=12
SolidColor=17171DE

[MeterStr1]
Meter=String
MeterStyle=StyleText
Text=Something

[Results]
Meter=String 
Text=MeterStr1 X:[MeterStr1:X] Y:[MeterStr1:Y] W:[MeterStr1:W] H:[MeterStr1:H]
X=0
Y=4R
AntiAlias=1
FontColor=000000DE
FontFace=Consolas
FontSize=16
Padding=4,0,4,0
SolidColor=FFFFFFDE
DynamicVariables=0
```

</details>

> DynamicVariables=1 will always be needed on a measure or meter section where the variable is used in an option value. `Rainmeter Docs`  

#### Defines a `DynamicVariables=1`  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/SectionVariables.DynamicVariables02.png)  
<details><summary>code</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1

[StyleText]
AntiAlias=1
FontColor=FFFFFFDE
FontSize=12
SolidColor=17171DE

[MeterStr1]
Meter=String
MeterStyle=StyleText
Text=Something

[Results]
Meter=String 
Text=MeterStr1 X:[MeterStr1:X] Y:[MeterStr1:Y] W:[MeterStr1:W] H:[MeterStr1:H]
X=0
Y=4R
AntiAlias=1
FontColor=000000DE
FontFace=Consolas
FontSize=16
Padding=4,0,4,0
SolidColor=FFFFFFDE
DynamicVariables=1
```

</details>

***

### Measure and Section Variables  
