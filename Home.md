[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/Rainmeter/Rainmeter?color=%23028D68&include_prereleases&label=Rainmeter&logo=Rainmeter)](https://www.rainmeter.net/) 
<!--[![GitHub release (latest by date including pre-releases)](https://img.shields.io/github/v/release/Rainmeter/Rainmeter?color=123A6F&label=Rainmeter&logo=Rainmeter)](https://www.rainmeter.net/)  -->
### Something about Rainmeter skins for creators, who knows how to write a basic skin codes.

Wiki
---
```ini
[Rainmeter]
Update=1000
DefaultUpdateDivider=-1
AccurateText=1
MouseActionCursor=0
```
### [Rainmeter]
[Rainmeter Documentation](https://docs.rainmeter.net/)  
[How a skin is updated](https://forum.rainmeter.net/viewtopic.php?t=34774) - Rainmeter Forum  
[About a `Update=1000`](https://forum.rainmeter.net/viewtopic.php?t=28548#p148890) - Rainmeter Forum  

### Color
[Color options](https://docs.rainmeter.net/manual/skins/option-types/#Color) - Rainmeter Docs  
[HTML color codes and names](https://www.computerhope.com/htmcolor.htm)  
[Color Tool](https://material.io/resources/color/) - Material Design  
[contrast ratio](https://contrast-ratio.com/)  
[8 Tips for Dark Theme Design](https://uxplanet.org/8-tips-for-dark-theme-design-8dfc2f8f7ab6)  

<table><tr><td><details><summary>Alpha channel table</summary>  

```
```
    
|Hex|Dec|Alpha|
|:---:|---:|---:|
|FF|255|100%|
|E6|230|90%|
|CC|204|80%|
|B3|179|70%|
|99|153|60%|
|80|128|50%|
|66|102|40%|
|4D|77|30%|
|33|51|20%|
|1A|26|10%|
|00|0|0%|

01: clickable alpha value, invisible  

|Hex|Dec|Alpha||
|:---:|---:|---:|---|
|FF|255|100%|Default|
|DE|222|87%|High Emphasis|
|99|153|60%|Middle Empashis|
|61|97|38%|Disabled|

Material Design recommendation
</details>  
</td></tr></table>

### Fonts
[Fonts Guide](https://docs.rainmeter.net/tips/fonts-guide/) - Rainmeter Docs  
[Windows 10 font list](https://docs.microsoft.com/en-us/typography/fonts/windows_10_font_list) - Microsoft Docs  
[Windows 10 system font by language](https://docs.microsoft.com/en-us/windows/uwp/design/globalizing/loc-international-fonts) - Microsoft Docs  
<details><summary>Windows 11 Pro Version 21H2 (OS Build 22000.194) - release date: 2021-10-04</summary>

|Font Family|Version|Weight|Designed Languages|Link|
|:-|:-|:-|:-|:-:|
|Cascadia Code|2102.025|ExtraLight, Light, SemiLight, Regular, SemiBold, Bold|Latin|[Document](https://docs.microsoft.com/en-us/windows/terminal/cascadia-code), [GitHub](https://github.com/microsoft/cascadia-code#readme)|
|Cascadia Mono|2102.025|ExtraLight, Light, SemiLight, Regular, SemiBold, Bold|Latin|[Document](https://docs.microsoft.com/en-us/windows/terminal/cascadia-code), [GitHub](https://github.com/microsoft/cascadia-code#readme)|
|Segoe Fluent Icons|1.00||Symbols|[Document](https://docs.microsoft.com/windows/apps/design/style/segoe-fluent-icons-font), [Download](https://aka.ms/SegoeFluentIcons), [Icon Preview](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/Fonts/SegoeFluentIcons_1.00.png)|
|Segoe UI Variable|2.00|Small Light, Small Semilight, Small, Small Semibold, Small Bold, Text Light, Text Semilight, Text, Text Semibold, Text Bold, Display Light, Display Semilight, Display, Display Semibold, Display Bold|Latin, Cyrillic, Greek|[Document](https://docs.microsoft.com/windows/apps/design/signature-experiences/typography), [Download](https://aka.ms/SegoeUIVariable)|

**Cascadia Code, Cascadia Mono** fonts are bundled with Windows Terminal.

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Fonts\Microsoft.WindowsTerminal_1.6.10571.0_x64__8wekyb3d8bbwe]
"Cascadia.ttf"="C:\\Program Files\\WindowsApps\\Microsoft.WindowsTerminal_1.6.10571.0_x64__8wekyb3d8bbwe\\Cascadia.ttf"
"CascadiaMono.ttf"="C:\\Program Files\\WindowsApps\\Microsoft.WindowsTerminal_1.6.10571.0_x64__8wekyb3d8bbwe\\CascadiaMono.ttf"
```

<!-- 11.0.2000194 beta release
```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Fonts\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe]
"CascadiaCode.ttf"="C:\\Program Files\\WindowsApps\\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\\CascadiaCode.ttf"
"CascadiaCodeItalic.ttf"="C:\\Program Files\\WindowsApps\\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\\CascadiaCodeItalic.ttf"
"CascadiaMono.ttf"="C:\\Program Files\\WindowsApps\\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\\CascadiaMono.ttf"
"CascadiaMonoItalic.ttf"="C:\\Program Files\\WindowsApps\\Microsoft.WindowsTerminal_1.10.2383.0_x64__8wekyb3d8bbwe\\CascadiaMonoItalic.ttf"
```
-->
</details>

[List of monospaced typefaces](https://en.wikipedia.org/wiki/List_of_monospaced_typefaces) - Wikipedia  
[Displays all glyphs in the font on the web](https://torinak.com/font/lsfont.html) - List glyphs in font 

<details><summary>Typography</summary>
    
[Font Typography Features](https://docs.rainmeter.net/tips/font-features/) - Rainmeter Docs  
```ini
[String1]
Meter=String
InlineSetting=Typography | code | index
```
[Feature Tag](https://docs.microsoft.com/en-us/typography/opentype/spec/featurelist) - Microsoft Docs  
[Feature Preview](https://helpx.adobe.com/fonts/using/open-type-syntax.html) - Adobe  
</details>


### Locale & Languages  
[Language Code Identifier (LCID)](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/a9eac961-e77d-41a6-90a5-ce1a8b0cdb9c#5-appendix-a-product-behavior) - Microsoft Docs  
[Units of Measurement by LCID](https://source.chromium.org/chromium/chromium/src/+/master:third_party/icu/source/data/unit/en.txt)  
[Date format by country](https://en.wikipedia.org/wiki/Date_format_by_country) - Wikipedia  
[Terminology Serarch](https://www.microsoft.com/en-us/language/Search) - Microsoft  
[DeepL](https://www.deepl.com/) - translator  
[Abbreviations.com](https://www.abbreviations.com/)  

### Network protocol & tools
[HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) - MDN Web Docs  
[HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) - MDN Web Docs  
[Latest user agents](https://www.whatismybrowser.com/guides/the-latest-user-agent/) - WhatIsMyBrowser.com  

<details><summary>Default HTTP Request headers and User-Agent by application.</summary>
　  

**WebParser measure** | Rainmeter 4.4.0.3410 beta
```  
GET / HTTP/1.1
Host: github.com
User-Agent: Rainmeter WebParser plugin
```  
**FeedReader.dll plugin** | FeedReader 2.3.0.0
```  
GET / HTTP/1.1
Host: github.com
Connection: Keep-Alive
```  
**curl.exe** | curl 7.55.1 (Windows) libcurl/7.55.1 WinSSL | Windows 10 1909  
```  
GET / HTTP/1.1
Host: github.com
User-Agent: curl/7.55.1
Accept: */*
```  
**powershell.exe** | 5.1.18362.1171 (Invoke-WebRequest / Invoke-RestMethod) | Windows 10 1909  
```
GET / HTTP/1.1
Host: github.com
User-Agent: Mozilla/5.0 (Windows NT; Windows NT 10.0; en-US) WindowsPowerShell/5.1.18362.1171
Connection: Keep-Alive
```


</details>


<details><summary>curl.exe command line options</summary>

　
```
Usage: curl [options...] <url>
     --compressed    Request compressed response | not supported ver.7.55.1
 -b, --cookie <data> Send cookies from string/file
 -c, --cookie-jar <filename> Write cookies to <filename> after operation
 -d, --data <data>   HTTP POST data
 -I, --head          Show document info only
 -i, --include       Include protocol response headers in the output
 -L, --location      Follow redirects
 -o, --output <file> Write to file instead of stdout
 -e, --referer <URL> Referrer URL
 -O, --remote-name   Write output to a file named as the remote file
 -X, --request <command> Specify request command to use
 -s, --silent        Silent mode
     --url <url>     URL to work with
 -u, --user <user:password> Server user and password
 -A, --user-agent <name> Send User-Agent <name> to server
 -w, --write-out <format> Use output FORMAT after completion
 -v, --verbose       Make the operation more talkative
```

```
#### utf-8
> chcp 65001
#### download a file
> curl -O -L https://example.com/something.zip 
#### Respose Header & Body
> curl -s -i https://github.com
#### Respose Header
> curl -s -I https://github.com
#### HTTP response status codes
> curl -s -I -w "%{response_code}" -o nul https://github.com
#### Respose Header ETag
> curl -s -I https://github.com | findstr /r /i /c:"^ETag: .*$"
```

> [-w "%{variables}"](https://curl.se/docs/manpage.html#-w) - curl Docs  

</details>

### Data formats
[JSON.org](https://www.json.org/json-en.html)  
[JSON Viewer](https://codebeautify.org/jsonviewer) - Code Beautify  
[XML Viewer](https://codebeautify.org/xmlviewer) - Code Beautify  

### Regular expressions
[Online Tools](https://regex101.com/) - regular espressions 101  

<details><summary>Regex101 settings for Rainmeter suitable</summary>

　
**1. WebParser measure** `RegExp=`
```ini
[MeasureWebParser]
Measure=Webparser
URL=https://example.com/
RegExp=^[\s\S]*$
```

![](https://github.com/nek7u/Notes-for-Rainmeter-Skins/blob/main/m/regex101.WebParser.RegExp.png)  
FLAVOR **`PCRE(PHP <7.3)`** FUNCTION **`Match`** REGEX FLAGS **`none`**  

**2. Measures** `Substitute=`
```ini
[MeasureString]
Measure=String
String=something
RegExpSubstitute=1
Substitute="(?:^\s+|\s+$)":""
```
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/regex101.Measure.Substitute.png)  
FLAVOR **`PCRE(PHP <7.3)`** FUNCTION **`Substitution`** REGEX FLAGS **`g`**  

</details>

[PCRE Regex Cheatsheet](https://www.debuggex.com/cheatsheet/regex/pcre)  
[about Regular Expressions](https://www.regular-expressions.info/)  
[はじめての正規表現とベストプラクティス](https://techracho.bpsinc.jp/hachi8833/2020_11_12/62948)  
[PCRE (backtrack|backtracking)](https://www.google.com/search?q=PCRE%20(backtrack|backtracking)&hl=en&nfpr=1&lr=lang_en) - Google search   

### Lua
[Online Lua](https://www.tutorialspoint.com/execute_lua_online.php)  
[Lua Scripting](https://docs.rainmeter.net/manual/lua-scripting/) - Rainmeter Docs  
[Lua 5.1 Reference Manual](https://www.lua.org/manual/5.1/)  
[LuaDirectory](http://lua-users.org/wiki/LuaDirectory)  
[Date and Time Format](https://www.lua.org/pil/22.1.html)  
[Pattern Match Functions](https://fhug.org.uk/kb/kb-article/understanding-lua-patterns/#ftoc-heading-2)  
[lua](https://stackoverflow.com/questions/tagged/lua) [lua-table](https://stackoverflow.com/questions/tagged/lua-table) [lua-patterns](https://stackoverflow.com/questions/tagged/lua-patterns) - Stack Overflow Tags  
[time - search](https://gist.github.com/search?l=Lua&q=time) [Lua](https://gist.github.com/search?q=language%3ALua) - GitHub Gist

### Misc
[Unicode一覧](https://ja.wikipedia.org/wiki/Unicode一覧_0000-0FFF) - ja.Wikipedia  
[Unicode Character reference](https://en.wikibooks.org/wiki/Unicode/Character_reference) - Wikibooks  
[Rainmeter and DPI in Windows 10](https://forum.rainmeter.net/viewtopic.php?t=22272) - Rainmeter Forum  
[DPI-related APIs and registry settings - Windows 8.1](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/dpi-related-apis-and-registry-settings) - Microsoft Docs  
[(cc) Creative Commons](https://creativecommons.org/licenses/), [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), [LegalCode](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode), [LegalCode.txt](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.txt)  
[Public APIs](https://github.com/public-apis/public-apis) - A collective list of free APIs  

### Resources
<!--[Material Icons](https://material.io/resources/icons/) - Google  -->
* [Material Icons](https://fonts.google.com/icons), [Resources](https://material.io/resources) - Google  
* [Shields.io](https://shields.io/) (badges)  
* [Simple Icons](https://simpleicons.org/) (SVG)

**Rainmeter**  
**General**  
* [Rainmeter Logo and Icons](https://forum.rainmeter.net/viewtopic.php?t=28819) - Rainmeter Forum  
* [VectorConverter](https://forum.rainmeter.net/viewtopic.php?t=25334) (svg to shape meter) - Rainmeter Forum  

**Plugins**  
* [Mouse.dll](https://github.com/NighthawkSLO/Mouse.dll) by NighthawkSLO  


