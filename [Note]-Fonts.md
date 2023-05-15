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


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>
