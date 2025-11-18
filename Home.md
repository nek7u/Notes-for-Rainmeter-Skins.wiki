[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/Rainmeter/Rainmeter?color=%23028D68&include_prereleases&label=Rainmeter&logo=Rainmeter)](https://www.rainmeter.net/) 
<!--[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/Rainmeter/Rainmeter?color=123A6F&label=Rainmeter&logo=Rainmeter)](https://www.rainmeter.net/)  -->

**Something about Rainmeter for skin authors, who knows how to write a basic skin codes.**


```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
AccurateText=1
MouseActionCursor=0
```

<p><br></p>

<img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/note/core_measure/skin_update_cycle.svg" width="80%" />

<p><br></p>

**Skin Type and Core Measures**  


Skin Type|Skin Update|Core Measure|Trigger Action
:-|:-|:-|:-
Date and Time|`Update=1000`|[Time](https://docs.rainmeter.net/manual/measures/time/)<br>`UpdateDivider=1`|[OnChangeAction](https://docs.rainmeter.net/manual/measures/general-options/#OnChangeAction)
Weather|`Update=60000`|[WebParser](https://docs.rainmeter.net/manual/measures/webparser/)<br>`UpdateDivider=1`<br>`UpdateRate=10`|[FinishAction](https://docs.rainmeter.net/manual/measures/webparser/#FinishAction)
Web Feed|`Update=60000`|[WebParser](https://docs.rainmeter.net/manual/measures/webparser/)<br>`UpdateDivider=1`<br>`UpdateRate=10`|[FinishAction](https://docs.rainmeter.net/manual/measures/webparser/#FinishAction)
NowPlaying|`Update=1000`|[NowPlaying](https://docs.rainmeter.net/manual/measures/nowplaying/#PlayerType)<br>PlayerType=State, Position<br>`UpdateDivider=1`|[OnChangeAction](https://docs.rainmeter.net/manual/measures/general-options/#OnChangeAction)


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>


**[Rainmeter]**  
[Rainmeter Documentation](https://docs.rainmeter.net/)  
[How a skin is updated](https://forum.rainmeter.net/viewtopic.php?t=34774) - Rainmeter Forum  
[About a `Update=1000`](https://forum.rainmeter.net/viewtopic.php?t=28548#p148890) - Rainmeter Forum  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>




