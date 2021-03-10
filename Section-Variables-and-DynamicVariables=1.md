`[SectionName:ParameterName]`

> [Section Variables](https://docs.rainmeter.net/manual/variables/section-variables/) - Rainmeter Docs  

***

## Meter and Section Variables  

### String meter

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

#### `DynamicVariables=1`  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/SectionVariables.DynamicVariables02.png?)  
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

### Other meters  

#### `DynamicVariables=1` is not needed.  
![](https://github.com/nek7u/Notes-for-Rainmeter-Skins/blob/main/m/SectionVariables.DynamicVariables03.png)  

<details><summary>code</summary>

```ini
[Rainmeter]
Update=-1
AccurateText=1

[MeterImg1]
Meter=Image
ImageName=#@#image.png

[Results]
Meter=String 
Text=MeterImg1 X:[MeterImg1:X] Y:[MeterImg1:Y] W:[MeterImg1:W] H:[MeterImg1:H]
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
<!--
### Does `DynamicVariables=1` be needed ?  

> DynamicVariables=1 will always be needed on a measure or meter section where the variable is used in an option value. `Rainmeter Docs`  

Rainmeter documents says so, but it seems there are some exceptions.  

#### Meter and Section Variables without DynamicVariables=1  

|Meter|Position (X,Y)|Size (W,H)|
|:--|:--:|:--:|
|String|:heavy_check_mark:||
|Image|:heavy_check_mark:|:heavy_check_mark:|
|Shape|:heavy_check_mark:|:heavy_check_mark:|
|Bar|:heavy_check_mark:|:heavy_check_mark:|
|Bitmap|:heavy_check_mark:|:heavy_check_mark:|
|Button|:heavy_check_mark:|:heavy_check_mark:|
|Histogram|:heavy_check_mark:|:heavy_check_mark:|
|Line|:heavy_check_mark:|:heavy_check_mark:|

***

### Measure and Section Variables  
-->
