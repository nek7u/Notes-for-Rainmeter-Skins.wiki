**System fonts in Windows** 

Font|Line spacing|EM height|Language / Region
:-|:-:|:-:|:-
Segoe UI|2724|2048|Latin, Cyrillic, Greek, Turkish, Hebrew, Arabic, Vietnamese
Segoe UI Variable|2724|2048|Latin, Cyrillic, Greek, Turkish, Hebrew, Arabic, Vietnamese
Gadugi|2724|2048|Cherokee
Yu Gothic UI|2724|2048|Japanese
Leelawadee UI|2724|2048|Thai, Cambodia (Khmer)
Malgun Gothic|2724|2048|Korean
Nirmala UI|2724|2048|India (Hindi, Bangla, Marathi, Telugu, Tamil, etc),<br>Sri Lanka (Sinhala)
Microsoft YaHei UI|**2601**|2048|Chinese Simplified
Microsoft JhengHei UI|**2601**|2048|Chinese Traditional (Taiwan, Hong Kong)
Ebrima|**2781**|2048|Ethiopia (Amharic, Tigrinya), Eritrea (Tigrinya)

> [International fonts](https://learn.microsoft.com/windows/apps/design/globalizing/loc-international-fonts)  

> ![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/note/fonts/various-font-metrics.png)  
> image file from [How to: Obtain Font Metrics](https://learn.microsoft.com/dotnet/desktop/winforms/advanced/how-to-obtain-font-metrics?view=netframeworkdesktop-4.8)  

<!--

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>


**Windows UI**
```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Control Panel\Desktop\WindowMetrics]
"MenuFont"=hex:f4,ff,ff,ff,00,00,00,00,00,00,00,00,00,00,00,00,90,01,00,00,00,\
  00,00,01,00,00,05,00,53,00,65,00,67,00,6f,00,65,00,20,00,55,00,49,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00
```

> Font size is defind at the first byte
> https://superuser.com/a/1069328  

**First byte** and **Font size** in point (96 dpi)
Hex|F4|F3|F1|F0|EF|ED|EC|EB|E9|E8|E7|E5
:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
(Dec)|244|243|241|240|239|237|236|235|233|232|231|229
**Font size**|9|10|11|12|13|14|15|16|17|18|19|20

Calculate font size in point? ... There is no basis.  
❓ `Font size = math.round((256 - [First byte]) * 72 / [dpi])`  

-->

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

**Registry binary string and data structure**  

UTF-16 [LE](https://en.wikipedia.org/wiki/Endianness#Overview)  

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Control Panel\Desktop\WindowMetrics]
"MenuFont"=hex:f4,ff,ff,ff,00,00,00,00,00,00,00,00,00,00,00,00,90,01,00,00,00,\
  00,00,01,00,00,05,00,53,00,65,00,67,00,6f,00,65,00,20,00,55,00,49,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,\
  00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00,00
```


Entry|Value(LE)|Value(BE)|Byte|Type|[Members](https://learn.microsoft.com/windows/win32/api/wingdi/ns-wingdi-logfonta)|Description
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
25|00|00|1|Byte|lfOutPrecision|
26|00|00|1|Byte|lfClipPrecision|
27|05|05|1|Byte|lfQuality|05=CLEARTYPE_QUALITY<br>[FontQuality Enumeration](https://learn.microsoft.com/openspecs/windows_protocols/ms-wmf/9518fece-d2f2-4799-9df6-ba3db1d73371)
28|00|00|1|Byte|lfPitchAndFamily|[PitchAndFamily Object](https://learn.microsoft.com/openspecs/windows_protocols/ms-wmf/22dbe377-aec4-4669-88e6-b8fdd9351d76)

Entry|Value(LE)|Value(BE)|Byte|Type|[Members](https://learn.microsoft.com/windows/win32/api/wingdi/ns-wingdi-logfonta)|Description
:-:|:-:|:-:|:-:|:-:|:-:|:-
29-|53,00,65,00,67,00,6f,00,<br>65,00,20,00,55,00,49,00|00,53,00,65,00,67,00,6f,<br>00,65,00,20,00,55,00,49|-|Char|lfFaceName|0053=S ([Unicode](https://en.wikibooks.org/wiki/Unicode/Character_reference/0000-0FFF)),<br>ie. **Segoe UI**

```c++
lfHeight = -MulDiv(PointSize, GetDeviceCaps(hDC, LOGPIXELSY), 72);
```

> [LOGFONTA structure (wingdi.h)](https://learn.microsoft.com/windows/win32/api/wingdi/ns-wingdi-logfonta)  
> [Endian(LE, BE)](https://en.wikipedia.org/wiki/Endianness#Overview)  
> [Data Type Ranges](https://learn.microsoft.com/cpp/cpp/data-type-ranges)  
> [https://superuser.com/a/859430](https://superuser.com/a/859430)  




<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>
