## How to reduce a cpu and memory usage of Rainmeter skins.

* Define a proper update interval in the [Rainmeter] section. `Update=`
* Use the `DefaultUpdateDivider=-1` in the [Rainmeter] section.
* Remove the unnecessary `measures` and `meters`.
* Use the `DynamicVariables=1` (measures or meters) only when necessary.
* Don't load a lot of high resolution images.


### Define a proper update interval
```ini
[Rainmeter]
Update=1000
```
Default value `1000` (milliseconds, 1000ms = 1sec)  
> [Update](https://docs.rainmeter.net/manual/skins/rainmeter-section/#Update) - Rainmeter Docs  
> [How a skin is updated](https://forum.rainmeter.net/viewtopic.php?t=34774) - Rainmeter Forum  
> [About a `Update=1000`](https://forum.rainmeter.net/viewtopic.php?t=28548#p148890) - Rainmeter Forum  




 
