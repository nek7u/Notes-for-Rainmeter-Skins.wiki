**Resources**  
* [PCRE Regex Cheatsheet](https://www.debuggex.com/cheatsheet/regex/pcre)  
* Online testing tool [https://regex101.com](https://regex101.com)
* [Regular-Expressions.info](https://www.regular-expressions.info)
* Perl Compatible Regular Expressions ([PCRE](https://www.pcre.org/))
* [はじめての正規表現とベストプラクティス](https://techracho.bpsinc.jp/hachi8833/2020_11_12/62948)

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

**Regular Expressions in Rainmeter**
* **PCRE** [8.37](http://www.rexegg.com/pcre-doc/08.37/) (2015-04-28) - ([pcre.h](https://github.com/rainmeter/rainmeter/blob/master/Library/pcre/pcre.h), [config.h](https://github.com/rainmeter/rainmeter/blob/master/Library/pcre/config.h) **not PCRE2**)

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

### Testing
<details><summary><a target="_blank" href="https://regex101.com" rel="noopener">regex101</a> settings example</summary>

<br><br>
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/regex101.webparser.regexp.png)

</details>

**Settings**
* WebParser measure [RegExp](https://docs.rainmeter.net/manual/measures/webparser/#RegExp) option<br>
regex101 settings: FLAVOR `PCRE (PHP <7.3)` Function `Match` REGEX FLAGS `none`
* Measure [IfMatch](https://docs.rainmeter.net/manual/measures/general-options/ifmatchactions/#IfMatch) option<br>
regex101 settings: FLAVOR `PCRE (PHP <7.3)` Function `Match` REGEX FLAGS `none`
* Measure [Substitute](https://docs.rainmeter.net/manual/measures/general-options/substitute/) option<br>
regex101 settings: FLAVOR `PCRE (PHP <7.3)` Function `Substitution` REGEX FLAGS `global`
* String meter [InlinePattern](https://docs.rainmeter.net/manual/meters/string/inline/#InlinePattern) option<br>
regex101 settings: FLAVOR `PCRE (PHP <7.3)` Function `Match` REGEX FLAGS `global`

**Tips**  
* Steps: Smaller numbers are fast and low cost for parsing.<br><br>
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/regex101.point1.png)  

* [regex101](https://regex101.com) - **Regex Debugger** at the bottom left of the page is useful to learn and improve a regex.<br><br>
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/regex101.point2.png)  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

### Examples


**1. Getting remote contents by WebParser measure**  

```ini
[sWebParser]
Measure=WebParser
URL=https://example.com
Flags=Resync|NoCookies
RegExp=^[\s\S]*$
UserAgentDefault=Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:112.0) Gecko/20100101 Firefox/112.0
FinishAction=[!UpdateMeasure aWebParserFinish]
```
> ✔️ **A part of contents**
> ```ini
> RegExp=(?siU)"title"[\t :]+"(.*)".*"url"[\t :]+"(.*)"
> ```

> ✔️ **All contents**
> ```ini
> RegExp=^[\s\S]*$
> ```

> 💡 The following regex `(?siU)^(.*)$` is not a good expression for parsing. It cost high (need more steps) to parse.
> ```ini
> [sWebParser]
> Measure=WebParser
> URL=https://example.com
> RegExp=(?siU)^(.*)$
> StringIndex=1
> ```


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

<!--
**Measure IfMatch=`    `**

```ini
[sDayofWeek]
Measure=Time
Format=%a
IfMatch=(?:Sat|Sun)
IfMatchAction=[!SetOption DayofWeek FontWeight "600"][!UpdateMeter DayofWeek]
```
-->
**2. Trim - remove whitespaces and new line characters**

**From:**<br>
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/examples01.png)  
**To:**<br>
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/examples02.png)  

```ini
[sContents]
Measure=String
String=String=#CRLF##CRLF#    ABCDEFGHIJKLMNOPQRSTUVWXYZ    #CRLF##CRLF#
RegExpSubstitute=1
Substitute=
```
> ✔️ **6+18** steps. Trim start of the contents then trim end of contents.
> ```ini
> RegExpSubstitute=1
> Substitute="(?s)^\s+":"", "(?s)^(.*\S)\s+$":"\1"
> ```

> 💡 **92** steps. This expression is simple and looks good, but it cost high, especially a part of `\s+$`.
> ```ini
> RegExpSubstitute=1
> Substitute="(?:^\s+|\s+$)":""
> ```



<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>


