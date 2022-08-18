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

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/accent_color_improved.png)  
<details><summary>Improved Version</summary>

**Skin.ini**
```ini
;; 2022-08-18 | UTF-16 LE BOM

[Rainmeter]
Update=-1
;DefaultUpdateDivider=-1
AccurateText=1

[Variables]
COLOR_TEXT_DARK=171717
COLOR_TEXT_LIGHT=FFFFFF

[sScript]
Measure=Script
ScriptFile=Script.lua
Disabled=1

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
Disabled=1

;; [HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\DWM]
;; "AccentColor"=dword:ffd77800
;; ; ff(255) alpha?, d7(215) blue, 78(120) green, 00(0) red
;; ; `0xffd77800` is 4292311040 in decimal number.
;; ; `0xffd77800` is 1111 1111 1101 0111 0111 1000 0000 0000 in binary number.

[aApplyAccentColor]
Measure=String
IfCondition=[&sScript:is_color_light_abgr([&sRegistry_AccentColor:])]
IfTrueAction=[!SetOption CaptionText FontColor "#COLOR_TEXT_DARK#"]
IfFalseAction=[!SetOption CaptionText FontColor "#COLOR_TEXT_LIGHT#"]
OnUpdateAction=[!SetOption CaptionText SolidColor "[&sScript:abgr2hex([&sRegistry_AccentColor:])]"]
DynamicVariables=1
Disabled=1

[CaptionText]
Meter=String
Text=Windows Accent Color
AntiAlias=1
FontColor=171717
FontFace=Segoe UI
FontSize=18
FontWeight=600
Padding=8,0,8,0
SolidColor=EFEFEF
```
**Script.lua**

```lua
-- 2022-08-18 | UTF-16 LE BOM | Lua 5.1

--[=====[

 @returns {number} 0-1 - 0=dark(0,0,0), 1=light(255,255,255)
 @see Calculating Relative Luminance | https://developer.mozilla.org/en-US/docs/Web/Accessibility/Understanding_Colors_and_Luminance#calculating_relative_luminance
 @see relative luminance (old) | https://www.w3.org/TR/WCAG20/#relativeluminancedef

--]=====]
function luminance_wcag(r, g, b)

	r = r/255; g = g/255; b = b/255

	local R, G, B

	-- WCAG 2.0 draft
	--R = r<=0.03928 and r/12.92 or ((r+0.055)/1.055)^2.4
	--G = g<=0.03928 and g/12.92 or ((g+0.055)/1.055)^2.4
	--B = b<=0.03928 and b/12.92 or ((b+0.055)/1.055)^2.4

	-- WCAG 2.1
	R = r<=0.04045 and r/12.92 or ((r+0.055)/1.055)^2.4
	G = g<=0.04045 and g/12.92 or ((g+0.055)/1.055)^2.4
	B = b<=0.04045 and b/12.92 or ((b+0.055)/1.055)^2.4

	return (0.2126 * R + 0.7152 * G + 0.0722 * B)

end

--[=====[

 @param   {table} fgc - foreground color {r,g,b}
 @param   {table} bgc - background color {r,g,b}
 @returns {number} 1-21 (1:1 to 21:1)
 @see contrast ratio (old) | https://www.w3.org/TR/WCAG20/#contrast-ratiodef
 @see https://www.myndex.com/WEB/LuminanceContrast
 @see https://github.com/Myndex/SAPC-APCA
 @description about contrast
    3:1   - MINIMUM contrast.
    4.5.1 - MINIMUM contrast for text.
    7:1   - PREFERRED or recommended contrast
    15:1  - MAXIMUM contrast.

--]=====]
function contrast_ratio(fgc, bgc)

	local fgl = luminance_wcag(unpack(fgc))
	local bgl = luminance_wcag(unpack(bgc))

	-- WCAG 2.1
	return (math.max(fgl,bgl)+0.05) / (math.min(fgl,bgl)+0.05)

	-- https://www.myndex.com/WEB/LuminanceContrast
	--return (math.max(fgl,bgl)-math.min(fgl,bgl)) / (math.max(fgl,bgl)+0.05)
	--return (math.max(fgl,bgl)-math.min(fgl,bgl)) / (math.max(fgl,bgl)+0.125)*8

end

--[=====[

 @param   {number}  num - 4292311040 (0xffd77800 | 0,120,215  )
 @returns {boolean} - returns the accent color is light or not. Whether it should be applied dark color to text.
 @description "AccentColor"=dword:ffd77800 - alpha?-blue-green-red
 @see Simulate Bitwise Shift Operators | https://ebens.me/post/simulate-bitwise-shift-operators-in-lua

--]=====]
function is_color_light_abgr(num)

	local r, g, b
	--r = SKIN:ParseFormula('('..num..'&255)')
	--g = SKIN:ParseFormula('('..num..'>>8&255)')
	--b = SKIN:ParseFormula('('..num..'>>16&255)')
	r = num % 2^8
	g = math.floor(num / 2^8) % 2^8
	b = math.floor(num / 2^16) % 2^8

	local lum = luminance_wcag(r, g, b)

	if 0.29<lum then  -- 0.29 is to get results close to Windows dark/light formula
		local crl, crd
		crl = contrast_ratio({r,g,b}, {255,255,255})
		crd = contrast_ratio({r,g,b}, {0,0,0})
		return math.abs(7-crd) < math.abs(7-crl)
	else
		return false
	end

end

--[=====[

 @see Support Dark and Light themes | https://docs.microsoft.com/windows/apps/desktop/modernize/apply-windows-themes
 @description This formula is match with Accent color and title bar text color in win10, win11.

--]=====]
function is_color_light_ms(r, g, b)
	return (2*r + 5*g + b) > 8*128
end

--[=====[

 @param   {number}  num - 4292311040 (0xffd77800)
 @returns {string} - returns HEX color code 0078D7
 @see Simulate Bitwise Shift Operators | https://ebens.me/post/simulate-bitwise-shift-operators-in-lua
 @description "AccentColor"=dword:ffd77800 - alpha?-blue-green-red

--]=====]
function abgr2hex(num)

	local r, g, b
	--r = SKIN:ParseFormula('('..num..'&255)')
	--g = SKIN:ParseFormula('('..num..'>>8&255)')
	--b = SKIN:ParseFormula('('..num..'>>16&255)')
	r = num % 2^8
	g = math.floor(num / 2^8) % 2^8
	b = math.floor(num / 2^16) % 2^8

	return string.format('%02X%02X%02X', r, g, b)

end
```

</details>

<p><br></p>

#### For your information
```
// Relative Luminance

RsRGB = R8bit/255
GsRGB = G8bit/255
BsRGB = B8bit/255

if RsRGB <= 0.04045 then R = RsRGB/12.92 else R = ((RsRGB+0.055)/1.055) ^ 2.4
if GsRGB <= 0.04045 then G = GsRGB/12.92 else G = ((GsRGB+0.055)/1.055) ^ 2.4
if BsRGB <= 0.04045 then B = BsRGB/12.92 else B = ((BsRGB+0.055)/1.055) ^ 2.4

Luminance(0-1) = 0.2126 * R + 0.7152 * G + 0.0722 * B
```

```
// Contrast ratio

L1 = Luminance of the lighter of the colors
L2 = Luminance of the Darker of the colors

Contrast ratio(1-21) = (L1 + 0.05) / (L2 + 0.05)
```
<!-- draft and old
> [relative luminance](https://www.w3.org/TR/WCAG20/#relativeluminancedef), [contrast ratio](https://www.w3.org/TR/WCAG20/#contrast-ratiodef) - W3C  
-->

> [Understanding Colors and Luminance](https://developer.mozilla.org/docs/Web/Accessibility/Understanding_Colors_and_Luminance) - MDN Web Docs    
> [APCA - Accessible Perceptual Contrast Algorithm](https://github.com/Myndex/SAPC-APCA)  