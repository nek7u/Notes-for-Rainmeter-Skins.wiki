
## How to reduce a cpu and memory usage of Rainmeter skins.


* [Define a proper skin update interval](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Reduce-a-cpu-and-memory-usage#define-a-proper-skin-update-interval)
* [Use the `DefaultUpdateDivider=-1`](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Reduce-a-cpu-and-memory-usage#use-the-defaultupdatedivider-1)
* Use the `DynamicVariables=1` (measures or meters) only when necessary.
* Remove the unnecessary `measures` and `meters`
* Don't load a lot of high resolution images.

***

### Define a proper skin update interval
```ini
[Rainmeter]
Update=1000
```
Default value `1000` (milliseconds, 1000ms = 1sec)  

|Update(ms)|UpadateDivider|Skin Type|
|:---:|:-:|------|
|-1|-|lanuncher, static panel, static wallpaper, image viewer, search box, volume controller|
|16~100|1|audio visualizer, accurate clock with (milli)seconds|
|<1000|-|
|1000|1|clock, audio player|
|1000|2|cpu usage, gpu usage|
|1000|5|memory usage, network stats|
|1000|10|disk usage|
|60000|1|weather, rss feed (`UpdateRate=10` for WebParser measure)|

> [Update](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Update) - Rainmeter Docs  
> [How a skin is updated](https://forum.rainmeter.net/viewtopic.php?t=34774) - Rainmeter Forum  
> [About a `Update=1000`](https://forum.rainmeter.net/viewtopic.php?t=28548#p148890) - Rainmeter Forum  

***

### Use the `DefaultUpdateDivider=-1`
```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
```
> All measures and meters are only updated once when the skin is loaded or refreshed by **`DefaultUpdateDivider=-1`**

<img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/DefaultUpdateDivider.clock.png" alt="left" align="left" width="107" height="45">  
Digital clock skin

```
```
ONLY 1 measure: [MeasureSec] requires to be defined the **`UpdateDivider=1`**  
<details><summary>Skin.ini</summary>

```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
AccurateText=1

[MeasureSec]
Measure=Time
Format=%S
OnChangeAction=[!UpdateMeasure "MeasureTime"]
UpdateDivider=1

[MeasureTime]
Measure=Time
Format=%H:%M
OnChangeAction=[!UpdateMeter "MeterTime"]

[MeterTime]
Meter=String
MeasureName=MeasureTime
Text=%1
AntiAlias=1
FontColor=171717FF
FontFace=Segoe UI
FontSize=48
SolidColor=00000001
```
</details>

> [DefaultUpdateDivider](https://docs.rainmeter.net/manual/skins/rainmeter-section/#DefaultUpdateDivider) - Rainmeter Docs  
> [OnChangeAction](https://docs.rainmeter.net/manual/measures/general-options/#OnChangeAction) - Rainmeter Docs  


 
