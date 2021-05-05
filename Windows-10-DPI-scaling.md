### DPI Awareness status definitions 
#### DPI Unaware
These are apps that are always rendered assuming **100% Scaling (96 DPI)**. There is no effort made to compensate for the scale by the app itself.
#### System DPI Aware
These are apps that know the DPI of the main display at the time the **user logged in** to their computer (called the “System DPI”). These apps scale well on the main display but look blurry on a secondary display at a different DPI.
#### Per Monitor DPI Aware
These are apps that are rendering content at different DPIs and can change the DPI scaling on the fly as the applications are moved between monitors with different DPIs. If well made, these apps look good regardless of the monitor DPI.
#### Mixed Mode DPI Aware
These are apps where there may be multiple top level windows, each with its own DPI awareness, that can be shown on different displays. This is just a mix of the 3 DPI awareness listed above, each window will be impacted by GDI scaling as a single window app of the same DPI Awareness.

> [Improving the high-DPI experience...](https://blogs.windows.com/windowsdeveloper/2017/05/19/improving-high-dpi-experience-gdi-based-desktop-apps/) - Microsoft Blogs  

* [Process Explorer](https://docs.microsoft.com/sysinternals/downloads/process-explorer) displays (Unaware/System Aware/Per-Monitor Aware) each apps - Microsoft [Sysinternals](https://docs.microsoft.com/sysinternals/)  
View > Select Columns... > "DPI Awareness"  
* Rainmeter.exe is a **DPI Unaware** application. DPI Unaware applications UI are automatically scaled by Windows 10. This is why Rainmeter skins are blurred on High Resolution Monitors.

### How to get a display resolution?

||Actual size|Scaled size|
|:----|:--:|:--:|
|Rainmeter Built-In Variables #SCREENAREAWIDTH#  #SCREENAREAHEIGHT#||:heavy_check_mark:|
|Rainmeter Plugin SysInfo SCREEN_WIDTH SCREEN_HEIGHT||:heavy_check_mark:|
|wmic desktopmonitor get ScreenWidth,ScreenHeight|:heavy_check_mark:||
|wmic path Win32_VideoController get CurrentHorizontalResolution,CurrentVerticalResolution|:heavy_check_mark:||
> [wmic.exe](https://docs.microsoft.com/windows/win32/wmisdk/wmic) - Microsoft Docs  
> [WMI Explorer](https://github.com/vinaypamnani/wmie2)  

**{Skin scaled factor} by Windows automatic scaling = {Acutual resolution} divided by {Scaled resolution}**  

#### Rainmeter skin
[Monitor variables](https://docs.rainmeter.net/manual/variables/built-in-variables/#MonitorVariables), [SysInfo plugin](https://docs.rainmeter.net/manual/plugins/sysinfo/) - Rainmeter Docs  
```ini
[msSysInfo_NumMonitors]
Measure=Plugin
Plugin=SysInfo
SysInfoType=NUM_MONITORS

[msSysInfo_ScreenSize]
Measure=Plugin
Plugin=SysInfo
SysInfoType=SCREEN_SIZE
;SysInfoData=1

[msSysInfo_ScreenWidth]
Measure=Plugin
Plugin=SysInfo
SysInfoType=SCREEN_WIDTH
;SysInfoData=1

[msSysInfo_ScreenHeight]
Measure=Plugin
Plugin=SysInfo
SysInfoType=SCREEN_HEIGHT
;SysInfoData=1
```
#### Command prompt (cmd.exe)

```cmd
C:\>wmic.exe desktopmonitor get ScreenWidth,ScreenHeight /format:value | find "="
ScreenHeight=1080
ScreenWidth=1920

C:\>wmic.exe wmic.exe path Win32_DesktopMonitor get ScreenWidth,ScreenHeight /format:value | find "="
ScreenHeight=1080
ScreenWidth=1920

C:\>wmic.exe path Win32_VideoController get CurrentHorizontalResolution,CurrentVerticalResolution /format:value | find "="
CurrentHorizontalResolution=1920
CurrentVerticalResolution=1080

C:\>wmic.exe path Win32_DisplayConfiguration get LogPixels /format:value | find "="
LogPixels=96

C:\>wmic path Win32_PnPEntity where "Service="monitor" and Status="OK""
C:\>wmic path Win32_PnPEntity where "Service="monitor" and Status="OK"" get DeviceID /format:value
```

##### VMware
```cmd
C:\>wmic.exe desktopmonitor get ScreenWidth,ScreenHeight /format:value | find "="
ScreenHeight=
ScreenWidth=

C:\>wmic.exe path Win32_VideoController get CurrentHorizontalResolution,CurrentVerticalResolution /format:value | find "="
CurrentHorizontalResolution=3840
CurrentVerticalResolution=2160
```


#### PowerShell

```ps1
PS C:\> Get-WmiObject -list | Select-String Display

\\COMPUTER_NAME\ROOT\cimv2:CIM_Display
\\COMPUTER_NAME\ROOT\cimv2:Win32_DisplayConfiguration
\\COMPUTER_NAME\ROOT\cimv2:Win32_DisplayControllerConfiguration


PS C:\> Get-WmiObject -list | Select-String Monitor

\\COMPUTER_NAME\ROOT\cimv2:CIM_DesktopMonitor
\\COMPUTER_NAME\ROOT\cimv2:Win32_DesktopMonitor
\\COMPUTER_NAME\ROOT\cimv2:CIM_MonitorResolution
\\COMPUTER_NAME\ROOT\cimv2:CIM_MonitorSetting

PS C:\> Get-WmiObject -list | Select-String Video

\\COMPUTER_NAME\ROOT\cimv2:CIM_VideoControllerResolution
\\COMPUTER_NAME\ROOT\cimv2:Win32_VideoConfiguration
\\COMPUTER_NAME\ROOT\cimv2:CIM_VideoSetting
\\COMPUTER_NAME\ROOT\cimv2:Win32_VideoSettings
\\COMPUTER_NAME\ROOT\cimv2:CIM_VideoBIOSFeature
\\COMPUTER_NAME\ROOT\cimv2:CIM_VideoController
\\COMPUTER_NAME\ROOT\cimv2:CIM_PCVideoController
\\COMPUTER_NAME\ROOT\cimv2:Win32_VideoController
\\COMPUTER_NAME\ROOT\cimv2:CIM_VideoBIOSElement
\\COMPUTER_NAME\ROOT\cimv2:CIM_VideoBIOSFeatureVideoBIOSElements

PS C:\> Get-WmiObject -Class Win32_VideoController | Select-Object CurrentHorizontalResolution,CurrentVerticalResolution

CurrentHorizontalResolution CurrentVerticalResolution
--------------------------- -------------------------
                       1920                      1080

PS C:\> Get-WmiObject -Class Win32_DesktopMonitor | Select-Object ScreenWidth,ScreenHeight
ScreenHeight  ScreenWidth
1080          1920

PS C:\> Get-WmiObject -Class Win32_DisplayConfiguration | Select-Object LogPixels
LogPixels
---------
       96
```

***
### Rainmeter skin and Windows 10
DPI unaware applications (Rainmeter skin, designed for 96 DPI / scale factor 100%) will be appearing blurry by Windows 10 automatic DPI scaling.  
To change this behavior...

***

### Disabling Windows 10 automatic application scaling of Rainmeter.exe
#### 1. Rainmeter.exe Properties > Compatibility > Change High DPI settings
  - [x] Override high DPI scaling behavior Scaling perfomed by: Application
<details><summary>Registry entry</summary>

```reg
[HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers]
or
[HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers]

; Application
"{Path}\\Rainmeter.exe"="~ HIGHDPIAWARE"
; System
"{Path}\\Rainmeter.exe"="~ DPIUNAWARE"
; System (Enhanced)
"{Path}\\Rainmeter.exe"="~ GDIDPISCALING DPIUNAWARE"
```
</details>

#### 2. Windows Policy

<details><summary>Registry entry</summary>

```reg
[HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\Display]
"DisableGdiDPIScaling"="example1.exe;example2.exe"
;"EnableGdiDPIScaling"="example1.exe"
```

```reg
[HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Control Panel\Desktop]
or
[HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\Control Panel\Desktop]
"EnablePerProcessSystemDPI"=dword:00000001
;"EnablePerProcessSystemDPI"=dword:00000000

[HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Display]
or
[HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows\Display]
"DisablePerProcessSystemDPIForProcesses"="example1.exe;example2.exe"
;"EnablePerProcessSystemDPIForProcesses"="example1.exe;example2.exe"
```
</details>



#### 3. Plugin [Scale.dll](https://github.com/Borck/Rainmeter-Simple-HiDPI-Aware) by [Borck](https://github.com/Borck)  

<details><summary>Scale.dll</summary>

```ini
[MeasurePluginScale]
Measure=Plugin
Plugin=Scale
Type=scale
```
</details>

#### 4. Plugin [ReScale.dll](https://github.com/nicegamer7/PluginReScale-Rainmeter) by [nicegamer7](https://github.com/nicegamer7)

<details><summary>ReScale.dll</summary>
* MeasureName does not be supported.

```ini
;;* this does not work.
[MeasurePluginReScale]
Measure=Plugin
Plugin=ReScale

[MeterText]
Meter=Text
Text=%1
MeasureName=MeasurePluginReScale

;;* this will work.
[MeasurePluginReScale]
Measure=Plugin
Plugin=ReScale

[MeasureScaleFactor]
Measure=Calc
Formula=Round(MeasurePluginReScale,2)

[MeterText]
Meter=Text
Text=%1
MeasureName=MeasureScaleFactor
```
</details>

***

### How to get a Windows 10 current scale factor (single monitor)

#### 1. Registry (failed)

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Control Panel\Desktop\WindowMetrics]
; 96 DPI
"AppliedDPI"=dword:00000060

[HKEY_CURRENT_USER\Control Panel\Desktop\PerMonitorSettings\{MonitorID}]
"DpiValue"=dword:00000000

```

||DpiValue||examples|examples|
|:--:|:--:|:--|:--:|:--:|
|-2|0xFFFFFFFE|{Default Scale Factor}-50/100|100%|150%|
|-1|0xFFFFFFFF|{Default Scale Factor}-25/100|125%|175%|
|0|0x00000000|{Default Scale Factor}|150%|200%|
|1|0x00000001|{Default Scale Factor}+25/100|175%|225%|
|2|0x00000002|{Default Scale Factor}+50/100|200%|250%|
|3|0x00000003|{Default Scale Factor}+75/100|225%|275%|

> I have no idea how to get {MonitorID}  

#### 2. Use a Plugin for Rainmeter
* [Scale.dll](https://github.com/Borck/Rainmeter-Simple-HiDPI-Aware) by [Borck](https://github.com/Borck)  
* [ReScale.dll](https://github.com/nicegamer7/PluginReScale-Rainmeter) by [nicegamer7](https://github.com/nicegamer7)

> These plugins force exclude Rainmeter.exe from Windows automatic scaling. This means all skins those are designed as 96 DPI / 100% scale, does not support DPI aware, will be displayed much smaller.  
> Rainmeter.exe keeps scaled #SCREENAREAWIDTH# #SCREENAREAHEIGHT#, even if windows automatic scaling is disabled of Rainmeter.exe by plugins.  

#### 3. {Acutual resolution} divided by {Scaled resolution}(Rainmeter skin be applied)

```ini
[Rainmeter]
Update=-1
DefaultUpdateDivider=-1
AccurateText=1
OnRefreshAction=[!EnableMeasure msRunCommand_ScreenHeight][!CommandMeasure msRunCommand_ScreenHeight "Run"]

[Variables]
ScaleFactor_SkinApplied=1

[msRunCommand_ScreenHeight]
Measure=Plugin
Plugin=RunCommand
Parameter=wmic.exe path Win32_VideoController get CurrentVerticalResolution /format:value | find "="
OutputType=ANSI
Timeout=-1
Disabled=1
RegExpSubstitute=1
;Substitute="\s[\s\S]*":"","CurrentVerticalResolution=":"","^(?(?!\d+$)[\s\S]+)":"#SCREENAREAHEIGHT#"
Substitute="(?si).*?CurrentVerticalResolution=(\d+).*":"\1","^(?(?!\d+$)[\s\S]+)":"#SCREENAREAHEIGHT#"
FinishAction=[!SetVariable ScaleFactor_SkinApplied ([#CURRENTSECTION#]/#SCREENAREAHEIGHT#)][!SetOption mtString1 DynamicVariables 0][!UpdateMeter mtString1][!Redraw]

[mtString1]
Meter=String
Text=Skin applied scale factor is #ScaleFactor_SkinApplied# by Windows automatic scaling.
AntiAlias=1
FontColor=FFFFFF99
FontFace=Consolas
FontSize=12
FontWeight=700
Padding=4,0,4,0
SolidColor=000000DE
```



#### Misc

**DPI and Scale factor**
|DPI|Scale factor|DPI|Scale factor|
|:--:|:--:|:--:|:--:|
|96|100%|312|325%|
|120|125%|336|350%|
|144|150%|360|375%|
|168|175%|384|400%|
|192|200%|408|425%|
|216|225%|432|450%|
|240|250%|456|475%|
|264|275%|480|500%|
|288|300%|||

[Force 100 DPI Scale.ps1](https://gist.github.com/itsho/cc4f0c66d3283a6b54582fde31b70a26)  

#### References
> [Win10 AppliedDPI Registry Value for Scaling (Single Monitor)](https://forum.rainmeter.net/viewtopic.php?t=31395) - Rainmeter Forum  
> [High DPI Desktop Application Development on Windows](https://docs.microsoft.com/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows) - Microsoft Docs  
> [DPI-related APIs and registry settings](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/dpi-related-apis-and-registry-settings) (Windows 8) - Microsoft Docs  
> [Improving the high-DPI experience in GDI based Desktop Apps](https://blogs.windows.com/windowsdeveloper/2017/05/19/improving-high-dpi-experience-gdi-based-desktop-apps/)  