![Windows](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/master/wiki/images/misc/badge-windows10-11.svg) [![Rainmeter](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/badge-rainmeter44gt.svg)](https://www.rainmeter.net/) ![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/badge-scalableskin.svg)

<p><br></p>

## Rainmeter.ini Cleaner

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/skin/rainmeter_ini_cleaner/skin.preview.png)  

<details><summary>Animated preview</summary>

<p><br></p>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/skin/rainmeter_ini_cleaner/rainmeter_ini_cleaner.gif)

</details>

**What is this?**
* Rainmeter.ini Cleaner is a [Rainmeter](https://www.rainmeter.net) skin for Microsoft Windows.  
* This is a utility used to keep [Rainmeter.ini](https://docs.rainmeter.net/manual/settings/#RainmeterIni) clean.  
* You can delete skin config name (entire section) in the Rainmeter.ini that is not exist.

**What isn't this?**
* It is not a skin manager.  
* It is not a skin installer/uninstaller.  
* It does not have a 3rd party skin's load/unload/refresh functionality.  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

## Download

📦 [Rainmeter_ini_Cleaner.rmskin](https://github.com/nek7u/Notes-for-Rainmeter-Skins/releases/download/2023-09-02/Rainmeter_ini_Cleaner.rmskin) (207 KB, GitHub.com)  
SHA256 `4ec534d23539ac1629ff940bc2f5d97dfd6352803ffa37a2f255aa633f13356b`  

> 💡 Skin scaling  
> &nbsp;&nbsp;Right-click on the skin: Menu > Settings > Skin scaling >  

> 📍 The default location of the skin installed  
> &nbsp;&nbsp;`C:\Users\%UserName%\Documents\Rainmeter\Skins\Rainmeter.ini Cleaner`  

> ⚙️ Settings are saved in  
> &nbsp;&nbsp;`Rainmeter.ini Cleaner\Config.inc`  
> &nbsp;&nbsp;`Rainmeter.ini Cleaner\Settings.inc`  

> 💡 Desktop shortcut    
> &nbsp;&nbsp;Right-click on the skin: Menu > Settings > Create a desktop shortcut  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

## Changelog  
* 2023-09-02 (YYYY-MM-DD)  
  * Tweaks  
* 2023-07-22  
  * Rewrited code
  * Made skin suitable to Windows app UI
* 2023-06-15  
  * Fixed some small issues
  * Updated UI
* 2023-06-10  
  * Initial release.

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

## Q & A  

**Q. What is Rainmeter?**  
**A.** [Rainmeter](https://www.rainmeter.net) is a desktop customization tool for Microsoft Windows.<br>It is a free and open source software. [Rainmeter on Github](https://github.com/rainmeter/rainmeter)  

**Q. What is the Rainmeter.ini for?**  
**A.** See [Rainmeter.ini](https://docs.rainmeter.net/manual/settings/#RainmeterIni)  

**Q. How can I find the Rainmeter.ini?**  
**A.** Right-click on the skin: Menu > Open Rainmeter Settings folder  
The default location is `C:\Users\%UserName%\AppData\Roaming\Rainmeter`.  

**Q. Where are backup files saved?**  
**A.** `C:\Users\%UserName%\AppData\Roaming\Rainmeter\_backup\`.  

**Q. How does Rainmeter.ini Cleaner skin work?**  
**A.** See below. 
<details><summary>details</summary>

1. Create a folder list  
`cmd.exe /U /C dir "#SKINSPATH#" /AD /B /S`  
2. Read a Rainmeter.ini with WebParser, then parse and create a section name list.  
`[Rainmeter]`, `[TrayMeasure]`, `[@Backup]`, `[Backup]` and `[@Vault]` are excluded.  
3. Create an items for ListBox and display.
4. When <kbd>Clean up</kbd> is clicked, execute `nircmd inidelsec` command to the each selected items.  
`nircmd.exe inidelsec "#SETTINGSPATH#Rainmeter.ini" "{section name}"`  

> `nircmd.exe inidelsec` https://www.nirsoft.net/utils/nircmd2.html#inidelsec  

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

## Acknowledgments

**App**
* [Rainmeter](https://www.rainmeter.net/) by [Developer team](https://github.com/rainmeter), [Brian](https://github.com/brianferguson), [jsmorley](https://github.com/jsmorley), [Community](https://forum.rainmeter.net/)  

**Plugins**
* [ActionTimer](https://docs.rainmeter.net/manual/plugins/actiontimer/), [RunCommand](https://docs.rainmeter.net/manual/plugins/runcommand/) by [Brian](https://github.com/brianferguson)
* [Mouse.dll](https://github.com/NighthawkSLO/Mouse.dll) by [NighthawkSLO](https://github.com/NighthawkSLO)

**Addons**
* [nircmd.exe](https://www.nirsoft.net/utils/nircmd.html) (32 bit) by [NirSoft](https://www.nirsoft.net)  
&nbsp;&nbsp;SHA256 `b994ae5cbfb5ad308656e9a8bf7a4a866fdeb9e23699f89f048d7f92e6bb8577`  

**Fonts**
* [tabler Icons](https://github.com/tabler/tabler-icons) by [Paweł Kuna](https://github.com/codecalm)

**Code & Techniques**
* [Advanced custom skin context menus](https://forum.rainmeter.net/viewtopic.php?t=20050) by [jsmorley](https://github.com/jsmorley)
* [MeterStyle and #CURRENTSECTION#](https://forum.rainmeter.net/viewtopic.php?t=37787) by [Active Colors](https://www.deviantart.com/activecolors)  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" /></a></p>

