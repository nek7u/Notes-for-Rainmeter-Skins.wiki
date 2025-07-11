**Learn a basic of Regular Expressions**
* YouTube [Video](https://www.youtube.com/watch?v=EkluES9Rvak) `48:18` by O'Reilly  
* [Learn Regex - The easy way](https://github.com/ziishaned/learn-regex/blob/master/README.md)  

**Resources**  
* [REXEGG](https://www.rexegg.com)
* [Regular-Expressions.info](https://www.regular-expressions.info)
* Perl Compatible Regular Expressions ([PCRE](https://www.pcre.org/))
* [はじめての正規表現とベストプラクティス](https://techracho.bpsinc.jp/hachi8833/2020_11_12/62948) (Japanese)
* [PCRE Regex Cheatsheet](https://www.debuggex.com/cheatsheet/regex/pcre)  
* Online testing tool [https://regex101.com](https://regex101.com)  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**Regular Expressions on Rainmeter**
* **PCRE** [syntax](https://www.pcre.org/original/doc/html/pcresyntax.html) - ([pcre.h](https://github.com/rainmeter/rainmeter/blob/master/Library/pcre/pcre.h), [config.h](https://github.com/rainmeter/rainmeter/blob/master/Library/pcre/config.h) version is PCRE 8.37 (2015-04-28) **not PCRE2**)
* [Differences between PCRE v8.36 and PCRE2 10.39](https://stackoverflow.com/a/73767663) - Stack Overflow  
> PCRE 8.37 corresponds approximately with Perl 5.12, Unicode 6.3.0.  

**PCRE [Metacharacters](https://www.pcre.org/original/doc/html/pcrepattern.html#TOC1)**
`\^$.[|()?*+{` (Outside square brackets), `\^-[]` (In square brackets - character class)  


<details><summary><b>Perl 5.12</b></summary>

<p><br></p>

Link|Description
:-|:-
[perlrequick](https://perldoc.perl.org/5.12.0/perlrequick)|Quick start
[perlretut](https://perldoc.perl.org/5.12.0/perlretut)|Tutorial
[perlre](https://perldoc.perl.org/5.12.0/perlre)|Description, the rest of the story
[perlrebackslash](https://perldoc.perl.org/5.12.0/perlrebackslash)|Backslash sequences
[perlrecharclass](https://perldoc.perl.org/5.12.0/perlrecharclass)|Character classes
[perlreref](https://perldoc.perl.org/5.12.0/perlreref)|Quick reference

<p><br></p>

<b>Japanese</b>

リンク|内容
:-|:-
[perlrequick](https://perldoc.jp/docs/perl/5.12.1/perlrequick.pod)|クイックスタート
[perlretut](https://perldoc.jp/docs/perl/5.12.1/perlretut.pod)|チュートリアル
[perlre](https://perldoc.jp/docs/perl/5.12.1/perlre.pod)|説明
[perlrebackslash](https://perldoc.jp/docs/perl/5.12.1/perlrebackslash.pod)|逆スラッシュシーケンスとエスケープ
[perlrecharclass](https://perldoc.jp/docs/perl/5.12.1/perlrecharclass.pod)|文字クラス
[perlreref](https://perldoc.jp/docs/perl/5.12.1/perlreref.pod)|リファレンス

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

### Testing
[https://regex101.com](https://regex101.com)  

**Settings**  

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/regex101.webparser.regexp.png)  

* WebParser measure [RegExp](https://docs.rainmeter.net/manual/measures/webparser/#RegExp) option<br>
regex101 [settings](https://regex101.com/r/AZUNvH/1): FLAVOR `PCRE (PHP <7.3)` FUNCTION `Match` REGEX FLAGS `none`
* Measure [IfMatch](https://docs.rainmeter.net/manual/measures/general-options/ifmatchactions/#IfMatch) option<br>
regex101 [settings](https://regex101.com/r/AZUNvH/1): FLAVOR `PCRE (PHP <7.3)` FUNCTION `Match` REGEX FLAGS `none`
* Measure [Substitute](https://docs.rainmeter.net/manual/measures/general-options/substitute/) option<br>
regex101 [settings](https://regex101.com/r/AZUNvH/2): FLAVOR `PCRE (PHP <7.3)` FUNCTION `Substitution` REGEX FLAGS `global`
* String meter [InlinePattern](https://docs.rainmeter.net/manual/meters/string/inline/#InlinePattern) option<br>
regex101 [settings](https://regex101.com/r/AZUNvH/3): FLAVOR `PCRE (PHP <7.3)` FUNCTION `Match` REGEX FLAGS `global`

> 💡 These settings are not exactry same with Rainmeter's behavior.  
> rainmeter/Library/[Measure.cpp](https://github.com/rainmeter/rainmeter/blob/cfb214594488630ac5717e273c793fe3cc6f9eab/Library/Measure.cpp#L237)  


I don't understand C++ code at all, **Measure Substitute** and **String meter InliePattern** behaves as something like:
```
str = "test string"
while(match_result is true)
  match_result = str.replace(/regular expressions/g, "replacement")
end
```
> **TEST STRING** `1234ABCD`  
> **REGULAR EXPRESSION** `^\d`  
> 
> * regex101 settings: FLAVOR `PCRE (PHP <7.3)` FUNCTION `Substitution` REGEX FLAGS `global`  
> **RESULT** `234ABCD`
> 
> * Rainmeter Measure Substitute: `RegExpSubstitute=1` `Substitute="^\d":""`  
> **RESULT** `ABCD`




<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

### Tips

**Steps: Smaller number is fast and low cost for parsing.**<br><br>
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/regex101.point1.png)  
<p><br></p>

**Regex Debugger** at the bottom left of the [regex101](https://regex101.com)'s page is useful to learn and improve a regex.<br><br>
![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/regex101.point2.png)  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**`*` and `+` are greedy by default.**<br><br>
Test string `ABCDEFGHIJKLMNOPQRSTUVWXYZ` by [https://regex101.com/](https://regex101.com/)<br>

|Regex|-|Match|Steps|
|:--|:--:|:--|:--:|
|[`.+`](https://regex101.com/r/Ik9e03/1)|Greedy|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|2|
|[`.+?`](https://regex101.com/r/Cu6agd/1)|Ungreedy|`A`|2|
|[`(?U).+`](https://regex101.com/r/yrCnZW/1)|Ungreedy|`A`|3|
|[`(?U).+?`](https://regex101.com/r/QW726H/1)|Greedy|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|3|

> `U` modifier: Ungreedy(**Lazy**). The match becomes **lazy** by default. Now a `?` following a quantifier makes it greedy  
> 💡 If you don't know what `.` `*` `+` `?` means, see also [PCRE Regex Cheatsheet](https://www.debuggex.com/cheatsheet/regex/pcre), [Quantifier Cheat Sheet](https://www.rexegg.com/regex-quantifiers.html#cheat_sheet)  

<br>

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/greedy-ungreedy.gif)  
> 💡 Regular expression engine usually parse a string from left to right..  
> As you can see if the expression is **greedy**, regex engine is parsing from **right to left**.  
> This means you can specify a direction of parsing to the regex engine. `from left to right` (from the beginning to the end) or `from right to left` (from the end to the beginning)

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**Whitespace characters**

`\s` is character class for whitespace. `[\t\n\v\f\r ]`  

For multibyte languages  
> `\h` Matches spaces, tabs, non-breaking/mathematical/ideographic spaces, and so on. Works with Unicode.  
> `[\t\x{00A0}\x{1680}\x{180E}\x{2000}\x{2001}\x{2002}\x{2003}\x{2004}\x{2005}\x{2006}\x{2007}\x{2008}\x{2009}\x{200A}\x{202F}\x{205F}\x{3000}]`  

> `[\s\x{0085}\x{00A0}\x{1680}\x{180E}\x{2000}-\x{200B}\x{2028}-\x{202F}\x{205F}\x{3000}\x{FEFF}]`  
> Unicode character from [here](https://github.com/php/php-src/issues/9216#issuecomment-1201689675)   

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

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
WebParser measure [RegExp](https://docs.rainmeter.net/manual/measures/webparser/#RegExp) option  

> ✔️ **A part of contents**
> ```ini
> RegExp=(?siU)"title"[\t :]+"[^"]*".*"url"[\t :]+"[^"]*"
> ```

> ✔️ **All contents**
> ```ini
> RegExp=^[\s\S]*$
> ```
> ```ini
> RegExp=(?s)^.*$
> ```

> ⁉️ The following regex `(?siU)^(.*)$` is **NOT** a good expression for parsing. It costs high (need more steps) to parse.
> ```ini
> [sWebParser]
> Measure=WebParser
> URL=https://example.com
> RegExp=(?siU)^(.*)$
> StringIndex=1
> ```
>
> Test string `ABCDEFGHIJKLMNOPQRSTUVWXYZ`<br>
>
> |Regex|Match|Steps|Description
> |:--|:--|:--:|:--|
> |`^[\s\S]*$`|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|**4**|The number of steps<br> is NOT affected by character count.|
> |`(?siU)^(.*)$`|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|**59** ⁉️|The number of steps<br> is affected by character count.|

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**2. Trimming whitespace characters at the end of string**  

[`\s+$`](https://regex101.com/r/VxVns6/1) v.s. [`\A[\s\S]*\S\K\s*\z`](https://regex101.com/r/VxVns6/3)  

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/regex.trimeof.gif)

> `^` Beginning of string | Beginning of line when `(?m)` multiline mode  
> `$` End of line string | End of line when `(?m)` multiline mode  
> `\A` Very beginning of string  
> `\z` Very end of string  
> `\s` Whitespace characters `[\r\n\t\f\v ]`  
> `\S` Non-whitespace characters `[^\r\n\t\f\v ]`  
> `\K` Reset current match  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**3. Trimming whitespace character from a string**

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/examples02.png)  


```ini
[sContents]
Measure=String
String=#CRLF#    #CRLF#  ABCDEFGHIJKLM#CRLF#NOPQRSTUVWXYZ  #CRLF#    #CRLF#
RegExpSubstitute=1
Substitute="\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
```
Measure [Substitute](https://docs.rainmeter.net/manual/measures/general-options/substitute/) option

> ✔️ **4+18** steps. Trim the beginning of the contents then trim the end of the contents.
> ```ini
> RegExpSubstitute=1
> Substitute="\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
> ```
> `\K` reset current match  
>  
> `"\A\s+":""` - [https://regex101.com/r/k67YDk/1](https://regex101.com/r/k67YDk/1)  
> `"\A[\s\S]*\S\K\s*\z":""` - [https://regex101.com/r/yk6az1/4](https://regex101.com/r/yk6az1/4)  
> `"\A[\s\S]*\S\K(*SKIP)\s+\z":""` - [https://regex101.com/r/yk6az1/2](https://regex101.com/r/yk6az1/2)  
> `"\A[\s\S]*\S\K(?(?=\s)\s+)\z":""` - [https://regex101.com/r/yk6az1/1](https://regex101.com/r/yk6az1/1)  

<details><summary>Other Regex</summary>
<p><br></p>

> ⁉️ **4+18** steps. Trim the beginning of the contents then trim the end of the contents. The `^[\s\S]*\S\K\s+$` has an issue.
> ```ini
> RegExpSubstitute=1
> Substitute="^\s+":"", "^[\s\S]*\S\K\s+$":""
> ```
> `\K` resets the starting point of the reported match. Any previously consumed characters are no longer included in the final match  
>  
> `"^\s+":""` - [https://regex101.com/r/ZN1AKY/1](https://regex101.com/r/ZN1AKY/1)  
> `"^[\s\S]*\S\K\s+$":""` - [https://regex101.com/r/ns6SnH/1](https://regex101.com/r/ns6SnH/1)  
> 
> 🚩 What is the issue of `^[\s\S]*\S\K\s+$`  
> If target string for parsing has not **whitespace characters** at the end of the string, It will take more steps. Unnesessary backtracking occurs. [https://regex101.com/r/ZgU4kH/1](https://regex101.com/r/ZgU4kH/1)  

> ⁉️ **4+21** steps. `([\s\S]*\S)` capturing is not good for performance.
> ```ini
> RegExpSubstitute=1
> Substitute="^\s+":"", "^([\s\S]*\S)\s+$":"\1"
> ```

> ⁉️ **4+32** steps. The expression `\s+$` costs high (32 steps), because regex engine parse at the beginning of the string. See also Greedy/Ungreedy animation above of this page.
> ```ini
> RegExpSubstitute=1
> Substitute="^\s+":"", "\s+$":""
> ```

> ⁉️ **96** steps. This expression is simple and looks good, but it costs high, especially a part of `\s+$`.
> ```ini
> RegExpSubstitute=1
> Substitute="(?:^\s+|\s+$)":""
> ```

</details>

> 💡 Trimming whitespace characters for mulibyte languages  
> ```ini
> RegExpSubstitute=1
> Substitute="\A[\s\x{0085}\x{00A0}\x{1680}\x{180E}\x{2000}-\x{200B}\x{2028}-\x{202F}\x{205F}\x{3000}\x{FEFF}]+":"", "\A[\s\S]*[^\s\x{0085}\x{00A0}\x{1680}\x{180E}\x{2000}-\x{200B}\x{2028}-\x{202F}\x{205F}\x{3000}]\K[\s\x{0085}\x{00A0}\x{1680}\x{180E}\x{2000}-\x{200B}\x{2028}-\x{202F}\x{205F}\x{3000}]*\z":""
> ```
> 
> 
> 
> 

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**4. Trimming whitespace characters at each line**

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/examples03.png)  


```ini
[sContents]
Measure=String
String=#CRLF#  Line1: ABCDEF  #CRLF#  Line2: GHIJKL  #CRLF#  Line3: MNOPQR  #CRLF#  Line4: STUVWX  #CRLF#  Line5: YZ  #CRLF#
RegExpSubstitute=1
Substitute="(?m).*\S\K\s+":"[\10]", "\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
```
Measure [Substitute](https://docs.rainmeter.net/manual/measures/general-options/substitute/) option

> ✔️ **51+4+10** steps. Trim each line, trim the beginning of the contents then trim the end of the contents.
> ```ini
> RegExpSubstitute=1
> Substitute="(?m).*\S\K\s+":"[\10]", "\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
> ```
> `\K` resets the starting point of the reported match. Any previously consumed characters are no longer included in the final match  
> `[\10]` newline character. It is same as [`#CRLF#`](https://docs.rainmeter.net/manual/variables/built-in-variables/#CRLF). See also [Character Variables](https://docs.rainmeter.net/manual/variables/character-variables/) in Rainmeter  
>  
> `"(?m).*\S\K\s*":"[\10]"` - [https://regex101.com/r/LtDpNR/2](https://regex101.com/r/LtDpNR/2)  
> `"\A\s+":""` - [https://regex101.com/r/yxIVLs/1](https://regex101.com/r/yxIVLs/1)  
> `"\A[\s\S]*\S\K\s*\z":""` - [https://regex101.com/r/akhacM/3](https://regex101.com/r/akhacM/3)  

<details><summary>Other Regex</summary>
<p><br></p>

> ⁉️ **19+88+4+10** steps. Trim each line, trim the beginning of the contents then trim the end of the contents.
> ```ini
> RegExpSubstitute=1
> Substitute="\n\s+":"[\10]", "\s+\n":"[\10]", "\s*\n\s*":"[\10]", "\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
> ```

>  
> `"\n\s+":"[\10]"` - [https://regex101.com/r/aHGzQr/1](https://regex101.com/r/aHGzQr/1)  
> `"\s+\n":"[\10]"` - [https://regex101.com/r/vCUoyz/1](https://regex101.com/r/vCUoyz/1)  
> `"\A\s+":""` - [https://regex101.com/r/U20zKc/1](https://regex101.com/r/U20zKc/1)  
> `"[\s\S]*\K\s\z":""` - [https://regex101.com/r/31g44q/1](https://regex101.com/r/31g44q/1)  

> ⁉️ **123+18+4+10** steps. Trim each line, trim the beginning of the contents then trim the end of the contents.
> ```ini
> RegExpSubstitute=1
> Substitute="\s+\n":"[\10]", "\n\s+":"[\10]", "\s*\n\s*":"[\10]", "\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
> ```

>  
> `"\s+\n":"[\10]"` - [https://regex101.com/r/KifLmx/1](https://regex101.com/r/KifLmx/1)  
> `"\n\s+":"[\10]"` - [https://regex101.com/r/KNfkkc/1](https://regex101.com/r/KNfkkc/1)  
> `"\A\s+":""` - [https://regex101.com/r/U20zKc/1](https://regex101.com/r/U20zKc/1)  
> `"[\s\S]*\K\s\z":""` - [https://regex101.com/r/31g44q/1](https://regex101.com/r/31g44q/1)  

> ⁉️ **157+4+10** steps. Trim each line, trim the beginning of the contents then trim the end of the contents.
> ```ini
> RegExpSubstitute=1
> Substitute="\s*\n\s*":"[\10]", "\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
> ```
>  
> `"\s*\n\s*":"[\10]"` - [https://regex101.com/r/4fXaqs/1](https://regex101.com/r/4fXaqs/1)  
> `"\A\s+":""` - [https://regex101.com/r/yxIVLs/1](https://regex101.com/r/yxIVLs/1)  
> `"\A[\s\S]*\S\K\s*\z":""` - [https://regex101.com/r/akhacM/1](https://regex101.com/r/akhacM/1)  

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**5. Matching 1st and last line**

![](https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/tips/regular-expressions/examples04.png)  

```ini
[Text]
Meter=String
AntiAlias=1
FontColor=171717
InlinePattern=\A.+
InlineSetting=Color|DC2626
InlinePattern2=\A.+\z|\A[\s\S]*\n\K.+\z
InlineSetting2=Color|DC2626
Text=Line1: ABCDEF#CRLF#Line2: GHIJKL#CRLF#Line3: MNOPQR#CRLF#Line4: STUVWX#CRLF#Line5: YZ
```
String meter [InlinePattern](https://docs.rainmeter.net/manual/meters/string/inline/#InlinePattern) option  

> ✔️ **4** steps. Matching 1st line.
> ```ini
> InlinePattern=\A.+
> ```
> `\A` Beginning of String  
>  
> `\A.+` - [https://regex101.com/r/cFLeba/1](https://regex101.com/r/cFLeba/1)  

> ✔️ **22** steps. Matching last line.
> ```ini
> InlinePattern2=\A.+\z|\A[\s\S]*\n\K.+\z
> ```
> `\z` Very End of String `\K` Reset match  
> 💡 On the Windows OS, PCRE will treat `\n` as `\r\n`. If you write a `\r\n` in regex, it will be failed.  
>  
> `\A.+\z|\A[\s\S]*\n\K.+\z` - [https://regex101.com/r/ucqPuw/1](https://regex101.com/r/ucqPuw/1)  

<details><summary>Other Regex</summary>
<p><br></p>

> ⁉️ **23** steps. Matching last line. This expression is simple but regex engine parse from the beginning of the string. If there are tons of lines, it will take more time to parse.
> ```ini
> InlinePattern2=(?m)^.*\z
> ```
> `(?m)` Multi line. Causes ^ and $ to match the begin/end of each line. `\z` Very End of String

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

**6. Patterns for measure substitute option**

```ini
[sWebParserChild1]
Measure=WebParser
URL=[sWebParser]
StringIndex=1
RegExpSubstitute=1
Substitute="A":"B"
```
Title|Code|Description
:-|:-|:-
Removing html tags|`"<[^>]+>":""`|`"(?s)<.+?>":""` `"<[\s\S]+?>":""` are not better.
Left trim|`"\A\s+":""`|Trimming whitespace characters at the beginning of the string.
Right trim|`"\A(?:\s+\|[\s\S]*\S\K\s*)\z":""`|Trimming whitespace characters at the end of the string. <br>`"\s+$":""` is not better.
`<` or `>`|`"\A(?(?=[^<>]*[<>])[\s\S]+\|(*FAIL))":""`|Replace the whole string with blank (empty string) <br>if the string contains a `<` or `>`. (possibly html tags)
New line character|`"\A(?(?=\N+\z)(*FAIL)\|[\s\S]+)":""`|Replace the whole string with blank (empty string) <br>if the string contains a new line character.
Validate url|`'\A(?(?=https?:\/\/[^"\s<>]+\z)(*FAIL)\|[\s\S]+)':""`<br>`'\A(?(?=https?:\/\/example\.com\/path[^"\s<>]*\z)(*FAIL)\|[\s\S]+)':""`|Replace the whole string with blank (empty string) <br>if the string is not a valid url.
Numbers|`"\A(?(?=-?(?:\d+\.){0,1}\d+\z)(*FAIL)\|[\s\S]+)":""`|Replace the whole string with blank (empty string) <br>if the string is not a number.
Tail|`"\A[\s\S]+\n":""`|Getting last line of a string. `"\A[\s\S]*\n(\N*)\z":"\1"`

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>



### Practices

**Case 1. Display Bluetooth connected device names from a command line output**  

<details><summary>Show</summary>

<p><br></p>

> Rainmeter Forum [post](https://forum.rainmeter.net/viewtopic.php?t=41370)  
```
Start discovering devices for 10 seconds
-------------------------------------------------------------------------
|LE|2e:57:e1:dc:b7:c3|Paired   |<Unknown>                               |
|LE|6d:cd:be:4c:9f:d4|         |<Unknown>                               |
|LE|41:e0:9e:5d:62:d2|         |<Unknown>                               |
|LE|46:b9:de:50:c3:09|         |<Unknown>                               |
|  |be:00:8e:00:14:36|Paired   |BW-FYE5 R                               |
|  |be:19:7c:00:14:94|Paired   |BW-FYE5 R                               |
|  |68:66:7f:b2:76:c7|Paired   |KN320                                   |
|  |20:92:9d:00:1f:9e|Paired   |Logitech K810                           |
|LE|ae:74:9c:c1:56:68|Paired   |MX Master                               |
|  |cf:d3:32:98:09:93|Connected|OnePlus Bullets Wireless Z              |
|LE|cf:d3:32:98:09:93|Connected|OP Headset                              |
|  |2e:57:e1:dc:b7:c3|Paired   |POCO X3 NFC                             |
|  |c1:e0:c0:d0:bc:a6|Paired   |Wireless Controller                     |
-------------------------------------------------------------------------
```

> ✏️ Replace lines that do not begin with `|` with `\n`  
> Regular expression `(?m)^[^|]+` Substitution `\n` - [https://regex101.com/r/GOIRC4/1](https://regex101.com/r/GOIRC4/1)

```

|LE|2e:57:e1:dc:b7:c3|Paired   |<Unknown>                               |
|LE|6d:cd:be:4c:9f:d4|         |<Unknown>                               |
|LE|41:e0:9e:5d:62:d2|         |<Unknown>                               |
|LE|46:b9:de:50:c3:09|         |<Unknown>                               |
|  |be:00:8e:00:14:36|Paired   |BW-FYE5 R                               |
|  |be:19:7c:00:14:94|Paired   |BW-FYE5 R                               |
|  |68:66:7f:b2:76:c7|Paired   |KN320                                   |
|  |20:92:9d:00:1f:9e|Paired   |Logitech K810                           |
|LE|ae:74:9c:c1:56:68|Paired   |MX Master                               |
|  |cf:d3:32:98:09:93|Connected|OnePlus Bullets Wireless Z              |
|LE|cf:d3:32:98:09:93|Connected|OP Headset                              |
|  |2e:57:e1:dc:b7:c3|Paired   |POCO X3 NFC                             |
|  |c1:e0:c0:d0:bc:a6|Paired   |Wireless Controller                     |


```

> ✏️ Insert a newline character before device name which is connected.  
> Regular expression `\|Connected\|(.+)\|` Substitution `\n\1` - [https://regex101.com/r/1nG7ww/1](https://regex101.com/r/1nG7ww/1)  

```

|LE|2e:57:e1:dc:b7:c3|Paired   |<Unknown>                               |
|LE|6d:cd:be:4c:9f:d4|         |<Unknown>                               |
|LE|41:e0:9e:5d:62:d2|         |<Unknown>                               |
|LE|46:b9:de:50:c3:09|         |<Unknown>                               |
|  |be:00:8e:00:14:36|Paired   |BW-FYE5 R                               |
|  |be:19:7c:00:14:94|Paired   |BW-FYE5 R                               |
|  |68:66:7f:b2:76:c7|Paired   |KN320                                   |
|  |20:92:9d:00:1f:9e|Paired   |Logitech K810                           |
|LE|ae:74:9c:c1:56:68|Paired   |MX Master                               |
|  |cf:d3:32:98:09:93
OnePlus Bullets Wireless Z              
|LE|cf:d3:32:98:09:93
OP Headset                              
|  |2e:57:e1:dc:b7:c3|Paired   |POCO X3 NFC                             |
|  |c1:e0:c0:d0:bc:a6|Paired   |Wireless Controller                     |


```

> ✏️ Delete lines that begin with `|`  
> Regular expression `\n\|.+` Substitution `` - [https://regex101.com/r/QS1J9w/1](https://regex101.com/r/QS1J9w/1)

```

OnePlus Bullets Wireless Z              
OP Headset                              


```

> ✏️ Remove whitespace characters at the end of each line.  
> Regular expression `(?m).*\S\K\s*` Substitution `\n` - [https://regex101.com/r/QS1J9w/3](https://regex101.com/r/QS1J9w/3)

```

OnePlus Bullets Wireless Z
OP Headset

```

> ✏️ Remove whitespace characters at the very beginning of the string.  
> Regular expression `\A\s+` Substitution `` - [https://regex101.com/r/9TgfB2/1](https://regex101.com/r/9TgfB2/1)

```
OnePlus Bullets Wireless Z
OP Headset

```

> ✏️ Remove whitespace characters at the very end of the string.  
> Regular expression `\A[\s\S]*\S\K\s*\z` Substitution `` - [https://regex101.com/r/gRKFXn/3](https://regex101.com/r/gRKFXn/3)

```
OnePlus Bullets Wireless Z
OP Headset
```


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>


> 📜 Rainmeter skin Measure substitute option is  

```ini
RegExpSubstitute=1
Substitute="(?m)^[^|]+":"[\10]", "\|Connected\|(.+)\|":"[\10]\1", "\n\|.+":"", "(?m).*\S\K\s*":"[\10]", "\A\s+":"", "\A[\s\S]*\S\K\s*\z":""
```
> 💡 Substitution `\n` on the regex101.com, `[\10]` or `#CRLF#` in Rainmeter skin.  

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

