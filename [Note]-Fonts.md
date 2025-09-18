### Windows System UI Fonts  

**UI fonts by language/region** 

<!--
Font|EM height<br>EM Size|Line spacing|Cell Ascent<br>Ascent|Cell Descent<br>Descent|Language / Region
:-|:-:|:-:|:-:|:-:|:-
Segoe UI|2048|2724|2210<br>1638|514<br>410|Latin, Cyrillic, Greek, Turkish,<br>Hebrew, Arabic, Vietnamese
Segoe UI Variable|2048|2724|2210<br>1638|514<br>410|Latin, Cyrillic, Greek, Turkish,<br>Hebrew, Arabic, Vietnamese
Segoe UI Emoji|2048|2724|2210<br>1638|514<br>410|
Segoe UI Symbol|2048|2724|2210<br>1638|514<br>410|
Gadugi|2048|2724|2210<br>1638|514<br>410|Cherokee
Yu Gothic UI|2048|2724|2210<br>1638|514<br>410|Japanese
Leelawadee UI|2048|2724|2210<br>1638|514<br>410|Thai, Cambodia (Khmer)
Nirmala UI|2048|2724|2210<br>1638|514<br>410|India (Hindi, Bangla, Marathi,<br>Telugu, Tamil, etc),<br>Sri Lanka (Sinhala)
Malgun Gothic|2048|2724|2229<br>1638|495<br>410|Korean
Microsoft YaHei UI|2048|**2601**|2080<br>1638|521<br>410|Chinese Simplified
Microsoft JhengHei UI|2048|**2601**|2080<br>1823|521<br>225|Chinese Traditional<br>(Taiwan, Hong Kong)
Ebrima|2048|**2781**|2210<br>1638|514<br>410|Ethiopia (Amharic, Tigrinya),<br>Eritrea (Tigrinya)
-->

Font|EM height|Line spacing|Language / Script
:-|:-:|:-:|:-
Segoe UI|2048|2724|Latin, Cyrillic, Greek, Turkish, Hebrew, Arabic, Vietnamese
Segoe UI Variable|2048|2724|Latin, Cyrillic, Greek, Turkish, Hebrew, Arabic, Vietnamese
Segoe UI Emoji|2048|2724|
Segoe UI Symbol|2048|2724|
Segoe MDL2 Assets|2048|**2048**|
Gadugi|2048|2724|Cherokee
Yu Gothic UI|2048|2724|Japanese
Leelawadee UI|2048|2724|Thai, Cambodia (Khmer)
Nirmala UI|2048|2724|India (Hindi, Bangla, Marathi, Telugu, Tamil, etc),<br>Sri Lanka (Sinhala)
Malgun Gothic|2048|2724|Korean
Microsoft YaHei UI|2048|**2601**|Chinese Simplified
Microsoft JhengHei UI|2048|**2601**|Chinese Traditional (Taiwan, Hong Kong)
Ebrima|2048|**2781**|Ethiopia (Amharic, Tigrinya),<br>Eritrea (Tigrinya)

<details><summary>UI Font</summary>

Windows UI Font|Script / Language / Country
:-|:-
Segoe UI|Latin, Cyrillic, Greek, Turkish, Hebrew, Arabic, Vietnamese
Yu Gothic UI|Japanese
Microsoft YaHei UI|Chinese Simplified
Microsoft JhengHei UI|Chinese Traditional (Taiwan, Hong Kong)
Malgun Gothic|Korean
Nirmala UI|India (Hindi, Bangla, Marathi, Telugu, Tamil, etc),<br>Sri Lanka (Sinhala)
Leelawadee UI|Thai, Cambodia (Khmer)
Ebrima|Ethiopia (Amharic, Tigrinya),<br>Eritrea (Tigrinya)

</details>

<p><br></p>

<!-- ![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/note/fonts/ascent
.descent.svg) -->

> **EM height, Line spacing**  
```ps1
# PowerShell
# Add-Type -AssemblyName System.Drawing;(New-Object System.Drawing.Text.InstalledFontCollection).Families|%{"{0}, h={1}, s={2}, a={3}, d={4}" -f $_.GetName(1033), $_.GetEmHeight(0), $_.GetLineSpacing(0), $_.GetCellAscent(0), $_.GetCellDescent(0)}
Add-Type -AssemblyName System.Drawing; [System.Drawing.FontFamily]::Families|%{"{0} - h={1}, l={2}, a={3}, d={4} " -f $_.GetName(1033), $_.GetEmHeight(0), $_.GetLineSpacing(0), $_.GetCellAscent(0), $_.GetCellDescent(0)}
```

<!--
> **EM size, Ascent, Descent**  
> FontForge, Menu > Element > Font Info > General  
> FontForge, Menu > Element > Font Info > OS/2 > Metrics  
> [about Win Ascent, Win Descent](https://fontforge.org/archive/faq.html#linespace)  
-->

> fonts list from [International fonts](https://learn.microsoft.com/windows/apps/design/globalizing/loc-international-fonts) for Win 10/11, [Win 8.1](https://learn.microsoft.com/en-us/windows/win32/menurc/fonts-and-font-metrics)    
> [FontFamily Class](https://learn.microsoft.com/dotnet/api/system.drawing.fontfamily), [How to: Obtain Font Metrics](https://learn.microsoft.com/dotnet/desktop/winforms/advanced/how-to-obtain-font-metrics?view=netframeworkdesktop-4.8)  


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>


**UI font size**
```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Control Panel\Desktop\WindowMetrics]
"MenuFont"=hex:f4,ff,ff,ff,00,00,00,00,00,00,00,00,00,00,00,00,90,01,00,00,00,\
  00,00,01,00,00,05,00,53,00,65,00,67,00,6f,00,65,00,20,00,55,00,49,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00

; "CaptionFont"=
; "IconFont"=
; "MessageFont"=
; "SmCaptionFont"=
; "StatusFont"=
```

**First 4 bytes** and **Font size** (96 dpi)  
```
Font size (in point) = math.round(math.abs([First 4 bytes]) * 72 / [LogPixelsY dpi])
```  

Hex (LE)|Hex (BE)|Pixels|Points
:-:|:-:|:-:|:-:
F4FFFFFF|FFFFFFF4|-12|9
F3FFFFFF|FFFFFFF3|-13|10
F1FFFFFF|FFFFFFF1|-15|11
F0FFFFFF|FFFFFFF0|-16|12
EFFFFFFF|FFFFFFEF|-17|13
EDFFFFFF|FFFFFFED|-19|14
ECFFFFFF|FFFFFFEC|-20|15
EBFFFFFF|FFFFFFEB|-21|16
E9FFFFFF|FFFFFFE9|-23|17
E8FFFFFF|FFFFFFE8|-24|18
E7FFFFFF|FFFFFFE7|-25|19
E5FFFFFF|FFFFFFE5|-27|20

> 💡 Windows Calculator Menu > Programmer, select DEC and hit `-12=`, you can see `FFFF FFF4` in HEX  

Data type is **long**, 4 bytes, -2,147,483,648 to 2,147,483,647  
> [Data Type Ranges](https://learn.microsoft.com/cpp/cpp/data-type-ranges)  
> [Endian(LE, BE)](https://en.wikipedia.org/wiki/Endianness#Overview)  


<details><summary>Calclate font size from first byte</summary>

<p><br></p>

There is no basis for this formula.
```
Font size (in point) = math.round((256 - [first byte]) * 72 / 96)
```

Hex|Dec|Pixels|Points
:-:|:-:|:-:|:-:
F4|244|12|9
F3|243|13|10
F1|241|15|11
F0|240|16|12
EF|239|17|13
ED|237|19|14
EC|236|20|15
EB|235|21|16
E9|233|23|17
E8|232|24|18
E7|231|25|19
E5|229|27|20

</details>

<p><br></p>

How to get LogPixelsY value?

```c++
// C++
GetDeviceCaps(hDC, LOGPIXELSY)
```
> [GetDeviceCaps function (wingdi.h)](https://learn.microsoft.com/windows/win32/api/wingdi/nf-wingdi-getdevicecaps)

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\FontDPI]
"LogPixels"=dword:00000060
```

```cmd
C:\> wmic.exe path Win32_DisplayConfiguration get LogPixels /format:value | find "="
LogPixels=96

C:\> wmic.exe path Win32_DesktopMonitor get PixelsPerYLogicalInch /format:value | find "="
PixelsPerYLogicalInch=96
```


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

**Registry binary data and structure**  

UTF-16 [LE](https://en.wikipedia.org/wiki/Endianness#Overview)  

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Control Panel\Desktop\WindowMetrics]
"MenuFont"=hex:f4,ff,ff,ff,00,00,00,00,00,00,00,00,00,00,00,00,90,01,00,00,00,\
  00,00,01,00,00,05,00,53,00,65,00,67,00,6f,00,65,00,20,00,55,00,49,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00
```


Entry|Value (LE)|Value (BE)|Byte|Type|[Members](https://learn.microsoft.com/windows/win32/api/wingdi/ns-wingdi-logfonta)|Description
:-:|:-:|:-:|:-:|:-:|:-:|:-
1-4|f4,ff,ff,ff|ff,ff,ff,f4|4|Long|lfHeight|-12<br>PointSize = math.round(math.abs(-12)*72/96)
5-8|00,00,00,00|00,00,00,00|4|Long|lfWidth|
9-12|00,00,00,00|00,00,00,00|4|Long|lfEscapement|
13-16|00,00,00,00|00,00,00,00|4|Long|lfOrientation|
17-20|90,01,00,00|00,00,01,90|4|Long|lfWeight|0190(hex)=400(dec),<br>ie. Font weight is **Regular**
21|00|00|1|Byte|lfItalic|00=false, 01=true
22|00|00|1|Byte|lfUnderline|00=false, 01=true
23|00|00|1|Byte|lfStrikeOut|00=false, 01=true
24|01|01|1|Byte|lfCharSet|01=DEFAULT_CHARSET<br>[CharacterSet Enumeration](https://learn.microsoft.com/openspecs/windows_protocols/ms-wmf/0d0b32ac-a836-4bd2-a112-b6000a1b4fc9)
25|00|00|1|Byte|lfOutPrecision|[OutPrecision Enumeration](https://learn.microsoft.com/openspecs/windows_protocols/ms-wmf/28ebf288-63cf-4b64-9113-410a63cf792d)
26|00|00|1|Byte|lfClipPrecision|[ClipPrecision Flags](https://learn.microsoft.com/openspecs/windows_protocols/ms-wmf/c85e4c50-f581-4d22-826c-854e7b50e75d)
27|05|05|1|Byte|lfQuality|05=CLEARTYPE_QUALITY<br>[FontQuality Enumeration](https://learn.microsoft.com/openspecs/windows_protocols/ms-wmf/9518fece-d2f2-4799-9df6-ba3db1d73371)
28|00|00|1|Byte|lfPitchAndFamily|[PitchAndFamily Object](https://learn.microsoft.com/openspecs/windows_protocols/ms-wmf/b73da50d-697d-41bd-bc51-213fd1c68a2e)

Entry|Value (LE)|Value (BE)|Byte|Type|[Members](https://learn.microsoft.com/windows/win32/api/wingdi/ns-wingdi-logfonta)|Description
:-:|:-:|:-:|:-:|:-:|:-:|:-
29-|53,00,65,00,67,00,6f,00,<br>65,00,20,00,55,00,49,00|00,53,00,65,00,67,00,6f,<br>00,65,00,20,00,55,00,49|-|Char|lfFaceName|0053=S ([Unicode](https://en.wikibooks.org/wiki/Unicode/Character_reference/0000-0FFF)),<br>ie. **Segoe UI**

```c++
lfHeight = -MulDiv(PointSize, GetDeviceCaps(hDC, LOGPIXELSY), 72);
```

> [LOGFONTA structure (wingdi.h)](https://learn.microsoft.com/windows/win32/api/wingdi/ns-wingdi-logfonta)  
> [https://superuser.com/a/859430](https://superuser.com/a/859430)  


<!--Windows has **31** characters limit for Font face name length.  -->
The limit for Windows font menu names is **31** characters.  
**MenuFont** REG_BINARY value has total **92** bytes size. UTF-16 LE   

Bytes|Field
:-:|:-
28|LOGFONT Data, Flags 
62|LOGFONT FaceName - 2 byte per charactor ([Unicode](https://en.wikibooks.org/wiki/Unicode/Character_reference/0000-0FFF)), max **31** characters
2|[NUL] 0000, Null-terminated string


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>






<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>


