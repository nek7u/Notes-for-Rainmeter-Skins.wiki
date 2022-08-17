### Windows Accent Color Settings
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/win11_settings_color.png)

<p><br></p>

### Example Skin

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/caption_txt_light.png) ![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/caption_txt_dark.png)  


<details><summary>Rainmeter Skin Code</summary>

#### #1 - basic version
```ini
;; 2022-08-17 | UTF-16 LE BOM

[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

[sAccentColor]
Measure=Registry
RegHKey=HKEY_CURRENT_USER
RegKey=SOFTWARE\Microsoft\Windows\DWM
RegValue=AccentColor
OnUpdateAction=[!DisableMeasure #CURRENTSECTION#]

[sRed]
Measure=Calc
Formula=sAccentColor&255

[sGreen]
Measure=Calc
Formula=(sAccentColor>>8)&255

[sBlue]
Measure=Calc
Formula=(sAccentColor>>16)&255

[aApplyAccentColor]
Measure=Calc
Formula=2*sRed + 5*sGreen + sBlue
Ifcondition=1024 < aApplyAccentColor
IfTrueAction=[!SetOption CaptionText FontColor 0,0,0]
IfFalseAction=[!SetOption CaptionText FontColor 255,255,255]
OnUpdateAction=[!SetOption CaptionText SolidColor "[sRed],[sGreen],[sBlue]"]
;DynamicVariables=1

[CaptionText]
Meter=String
Text=Windows Accent Color
AntiAlias=1
FontFace=Segoe UI
FontSize=18
FontWeight=600
Padding=8,0,8,0
```

#### #2 - advanced version
```ini
;; 2022-08-17 | UTF-16 LE BOM

[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

[sAccentColor]
Measure=Registry
RegHKey=HKEY_CURRENT_USER
RegKey=SOFTWARE\Microsoft\Windows\DWM
RegValue=AccentColor
OnUpdateAction=[!DisableMeasure #CURRENTSECTION#]

[aApplyAccentColor]
Measure=String
IfCondition=1024 < 2*([sAccentColor:]&255) + 5*([sAccentColor:]>>8&255) + ([sAccentColor:]>>16&255)
IfTrueAction=[!SetOption CaptionText FontColor "0,0,0"]
IfFalseAction=[!SetOption CaptionText FontColor "255,255,255"]
OnUpdateAction=[!SetOption CaptionText SolidColor "([sAccentColor:]&255),([sAccentColor:]>>8&255),([sAccentColor:]>>16&255)"]
DynamicVariables=1

[CaptionText]
Meter=String
Text=Windows Accent Color
AntiAlias=1
FontFace=Segoe UI
FontSize=18
FontWeight=600
Padding=8,0,8,0
SolidColor=FFFFFF
```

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
```
> [Support Dark and Light themes in Win32 apps](https://docs.microsoft.com/windows/apps/desktop/modernize/apply-windows-themes) - Microsoft Docs  
> **Note** This is not a model for real analysis of color brightness. It is good for quick calculations that require you to determine if a color can be classified as light or dark. Theme colors can often be light but not pure white, or dark but not pure black.

<p><br></p>

#### For your information
```
RsRGB = R8bit/255
GsRGB = G8bit/255
BsRGB = B8bit/255

if RsRGB <= 0.03928 then R = RsRGB/12.92 else R = ((RsRGB+0.055)/1.055) ^ 2.4
if GsRGB <= 0.03928 then G = GsRGB/12.92 else G = ((GsRGB+0.055)/1.055) ^ 2.4
if BsRGB <= 0.03928 then B = BsRGB/12.92 else B = ((BsRGB+0.055)/1.055) ^ 2.4

Luminance(0-1) = 0.2126 * R + 0.7152 * G + 0.0722 * B

```

```
L1 = Luminance of the lighter of the colors
L2 = Luminance of the Darker of the colors

Contrast ratio(1-21) = (L1 + 0.05) / (L2 + 0.05)
```
> [relative luminance](https://www.w3.org/TR/WCAG20/#relativeluminancedef), [contrast ratio](https://www.w3.org/TR/WCAG20/#contrast-ratiodef) - W3C  

> [Understanding Colors and Luminance](https://developer.mozilla.org/docs/Web/Accessibility/Understanding_Colors_and_Luminance) - MDN Web Docs    