### Windows Accent Color Settings
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/win11_settings_color.png)

<p><br></p>

### Example Skin

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/caption_txt_light.png) ![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/caption_txt_dark.png)  


<details><summary>Skin.ini</summary>

#### #1 - basic version
```ini
;; 2022-08-18 | UTF-16 LE BOM
[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

; Show accent color on title bars and windows borders - off(0) on(1)
[sRegistry_ColorPrevalence]
Measure=Registry
RegHKey=HKEY_CURRENT_USER
RegKey=SOFTWARE\Microsoft\Windows\DWM
RegValue=ColorPrevalence
IfAboveValue=0
IfAboveAction=[!EnableMeasure sRegistry_AccentColor][!EnableMeasure aApplyAccentColor]
OnUpdateAction=[!DisableMeasure #CURRENTSECTION#]

[sRegistry_AccentColor]
Measure=Registry
RegHKey=HKEY_CURRENT_USER
RegKey=SOFTWARE\Microsoft\Windows\DWM
RegValue=AccentColor
OnUpdateAction=[!DisableMeasure #CURRENTSECTION#]
Disabled=1

;; [HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\DWM]
;; "AccentColor"=dword:ffd77800
;; ; ff(255) alpha?, d7(215) blue, 78(120) green, 00(0) red
;; ; `0xffd77800` is 4292311040 in decimal number.
;; ; `0xffd77800` is 1111 1111 1101 0111 0111 1000 0000 0000 in binary number.

[sRed]
Measure=Calc
Formula=sRegistry_AccentColor&255

[sGreen]
Measure=Calc
Formula=(sRegistry_AccentColor>>8)&255

[sBlue]
Measure=Calc
Formula=(sRegistry_AccentColor>>16)&255

[aApplyAccentColor]
Measure=Calc
Formula=2*sRed + 5*sGreen + sBlue
Ifcondition=1024 < aApplyAccentColor
IfTrueAction=[!SetOption CaptionText FontColor 0,0,0]
IfFalseAction=[!SetOption CaptionText FontColor 255,255,255]
OnUpdateAction=[!SetOption CaptionText SolidColor "[sRed],[sGreen],[sBlue]"]
Disabled=1
;DynamicVariables=1

[CaptionText]
Meter=String
Text=Windows Accent Color
AntiAlias=1
FontColor=23,23,23
FontFace=Segoe UI
FontSize=18
FontWeight=600
Padding=8,0,8,0
SolidColor=239,239,239
```

#### #2 - advanced version
```ini
;; 2022-08-18 | UTF-16 LE BOM

[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

; Show accent color on title bars and windows borders - off(0) on(1)
[sRegistry_ColorPrevalence]
Measure=Registry
RegHKey=HKEY_CURRENT_USER
RegKey=SOFTWARE\Microsoft\Windows\DWM
RegValue=ColorPrevalence
IfAboveValue=0
IfAboveAction=[!EnableMeasure sRegistry_AccentColor][!EnableMeasure aApplyAccentColor]
OnUpdateAction=[!DisableMeasure #CURRENTSECTION#]

[sRegistry_AccentColor]
Measure=Registry
RegHKey=HKEY_CURRENT_USER
RegKey=SOFTWARE\Microsoft\Windows\DWM
RegValue=AccentColor
OnUpdateAction=[!DisableMeasure #CURRENTSECTION#]
Disabled=1

;; [HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\DWM]
;; "AccentColor"=dword:ffd77800
;; ; ff(255) alpha?, d7(215) blue, 78(120) green, 00(0) red
;; ; `0xffd77800` is 4292311040 in decimal number.
;; ; `0xffd77800` is 1111 1111 1101 0111 0111 1000 0000 0000 in binary number.

[aApplyAccentColor]
Measure=String
IfCondition=1024 < 2*([sRegistry_AccentColor:]&255) + 5*([sRegistry_AccentColor:]>>8&255) + ([sRegistry_AccentColor:]>>16&255)
IfTrueAction=[!SetOption CaptionText FontColor "0,0,0"]
IfFalseAction=[!SetOption CaptionText FontColor "255,255,255"]
OnUpdateAction=[!SetOption CaptionText SolidColor "([sRegistry_AccentColor:]&255),([sRegistry_AccentColor:]>>8&255),([sRegistry_AccentColor:]>>16&255)"]
DynamicVariables=1
Disabled=1

[CaptionText]
Meter=String
Text=Windows Accent Color
AntiAlias=1
FontColor=23,23,23
FontFace=Segoe UI
FontSize=18
FontWeight=600
Padding=8,0,8,0
SolidColor=239,239,239
```

<p><br></p>

> 📗 [Measure Registry](https://docs.rainmeter.net/manual/measures/registry/), [IfActions](https://docs.rainmeter.net/manual/measures/general-options/ifactions/), [\[MeasureName:\]](https://docs.rainmeter.net/manual/variables/section-variables/#Colon)  

</details>

<p><br></p>


### Getting the Windows Accent Color

Windows Registry  
```reg
[HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\DWM]
"AccentColor"=dword:ffd77800
; ff(255) alpha?, d7(215) blue, 78(120) green, 00(0) red
; `0xffd77800` is 4292311040 in decimal number.
; `0xffd77800` is 1111 1111 1101 0111 0111 1000 0000 0000 in binary number.
```

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/bitwise_op.png)  

<p><br></p>

### Adapting the Title Bar Text Color to Accent Color  

```c++
inline bool IsColorLight(Windows::UI::Color& clr)
{
    return (((5 * clr.G) + (2 * clr.R) + clr.B) > (8 * 128));
}
// the order is GRB not RGB!
```
> [Support Dark and Light themes in Win32 apps](https://docs.microsoft.com/windows/apps/desktop/modernize/apply-windows-themes) - Microsoft Docs  
> **Note** This is not a model for real analysis of color brightness. It is good for quick calculations that require you to determine if a color can be classified as light or dark. Theme colors can often be light but not pure white, or dark but not pure black.

As it is mentioned in the Microsoft Docs, in some cases text color does not match with accent color brightness.  
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/caption_text_light_ef6915.png) ![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/caption_text_dark_ef6916.png)  

<details><summary>Failed contrast for text</summary>

|HEX|RGB|Text Color|
|:-:|:-:|:-|
|FF6600|255,102,0|Light|
|FF6700|255,103,0|Dark|
|FF6604|255,102,4|Light|
|FF6605|255,102,5|Dark|
|EF6915|239,105,21|Light|
|EF6916|239,105,22|Dark|
|FE4D83|254,77,131|Light|
|FE4D84|254,77,132|Dark|
|FF33FF|255,51,255|Light|
|FF34FF|255,52,255|Dark|
|50A232|80,162,50|Light|
|50A332|80,163,50|Dark|
|52A232|82,162,50|Light|
|53A232|83,162,50|Dark|
|ED3BFF|237,59,255|Light|
|ED3CFF|237,60,255|Dark|
</details>


<p><br></p>

#### For your information
```
RsRGB = R8bit/255
GsRGB = G8bit/255
BsRGB = B8bit/255

if RsRGB <= 0.04045 then R = RsRGB/12.92 else R = ((RsRGB+0.055)/1.055) ^ 2.4
if GsRGB <= 0.04045 then G = GsRGB/12.92 else G = ((GsRGB+0.055)/1.055) ^ 2.4
if BsRGB <= 0.04045 then B = BsRGB/12.92 else B = ((BsRGB+0.055)/1.055) ^ 2.4

Luminance(0-1) = 0.2126 * R + 0.7152 * G + 0.0722 * B
```

```
L1 = Luminance of the lighter of the colors
L2 = Luminance of the Darker of the colors

Contrast ratio(1-21) = (L1 + 0.05) / (L2 + 0.05)
```
<!-- draft and old
> [relative luminance](https://www.w3.org/TR/WCAG20/#relativeluminancedef), [contrast ratio](https://www.w3.org/TR/WCAG20/#contrast-ratiodef) - W3C  
-->

> [Understanding Colors and Luminance](https://developer.mozilla.org/docs/Web/Accessibility/Understanding_Colors_and_Luminance) - MDN Web Docs    