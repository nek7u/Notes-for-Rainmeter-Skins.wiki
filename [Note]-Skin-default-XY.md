
**X and Y position at the first skin loading.**

<p><br></p>

**Default**  

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/00.default.png)

<p><br></p>

> **Rainmeter Documentation**  
> [Rainmeter] section [DefaultAnchorX,DefaultAnchorY](https://docs.rainmeter.net/manual/skins/rainmeter-section/defaults/#DefaultAnchorXY), [DefaultWindowX, DefaultWindowY](https://docs.rainmeter.net/manual/skins/rainmeter-section/defaults/#DefaultWindowXY) option  
> [!SetWindowPosition](https://docs.rainmeter.net/manual/bangs/#SetWindowPosition), [!SetAnchor](https://docs.rainmeter.net/manual/bangs/#SetAnchor) bang   
> [Monitor variables](https://docs.rainmeter.net/manual/variables/built-in-variables/#MonitorVariables)  

```ini
[Rainmeter]
; DefaultAnchorX=
; DefaultAnchorY=
; DefaultWindowX=
; DefaultWindowY=
```

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**Top-Left**  

```ini
[Rainmeter]
DefaultWindowX=#WORKAREAX#
DefaultWindowY=#WORKAREAY#
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/01.top-left.png)

<p><br></p>

**Top-Center**  

```ini
[Rainmeter]
DefaultAnchorX=50%
DefaultAnchorY=0%
DefaultWindowX=50%
DefaultWindowY=#WORKAREAY#
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/02.top-center.png)

<p><br></p>

**Top-Right**  

```ini
[Rainmeter]
DefaultAnchorX=0R
DefaultAnchorY=0
DefaultWindowX=(#WORKAREAX#+#WORKAREAWIDTH#)
DefaultWindowY=#WORKAREAY#
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/03.top-right.png)

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**Center-Left**  

```ini
[Rainmeter]
DefaultAnchorX=0%
DefaultAnchorY=50%
DefaultWindowX=#WORKAREAX#
DefaultWindowY=50%
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/04.center-left.png)

<p><br></p>

**Center-Center**  

```ini
[Rainmeter]
DefaultAnchorX=50%
DefaultAnchorY=50%
DefaultWindowX=50%
DefaultWindowY=50%
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/05.center-center.png)

<p><br></p>

**Center-Right**  

```ini
[Rainmeter]
DefaultAnchorX=0R
DefaultAnchorY=50%
DefaultWindowX=(#WORKAREAX#+#WORKAREAWIDTH#)
DefaultWindowY=50%
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/06.center-right.png)

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**Bottom-Left**  

```ini
[Rainmeter]
DefaultAnchorX=0
DefaultAnchorY=0B
DefaultWindowX=#WORKAREAX#
DefaultWindowY=(#WORKAREAY#+#WORKAREAHEIGHT#)
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/07.bottom-left.png)

<p><br></p>

**Bottom-Center**  

```ini
[Rainmeter]
DefaultAnchorX=50%
DefaultAnchorY=0B
DefaultWindowX=50%
DefaultWindowY=(#WORKAREAY#+#WORKAREAHEIGHT#)
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/08.bottom-center.png)

<p><br></p>

**Bottom-Right**  

```ini
[Rainmeter]
DefaultAnchorX=0R
DefaultAnchorY=0B
DefaultWindowX=(#WORKAREAX#+#WORKAREAWIDTH#)
DefaultWindowY=(#WORKAREAY#+#WORKAREAHEIGHT#)
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/refs/heads/main/wiki/images/note/skin_default_xy/09.bottom-right.png)

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>
