### Topics  

* [How to reduce a cpu and memory usage of Rainmeter skins](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Reduce-a-cpu-and-memory-usage)  
* [Sections load order on Skin load](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Sections-load-order-on-Skin-load)  
* [Advanced Usage of Nesting Variables](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Advanced-Usage-of-Nesting-Variables)  
* [Some Rainmeter Skin codes](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Some-Rainmeter-Skin-codes)  
* [What is the best Regular expressions for WebaParser measure to fetch a whole contents?](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-RegExp)  
* [WebParser measure and curl.exe features comparation](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-v.s.-curl.exe)  

***

```ini
[MeasureParent]
Measure=WebParser
URL=https://example.com/
RegExp=^[\s\S]*$
```

### `.*` and `.+` are greedy by default.
Test string `ABCDE` by <https://regex101.com/>  
|RegExp|-|match|steps|
|:--|:--:|:--|:--:|
|`.*`|greedy|`ABCDE`|2|
|`.*?`|ungreedy||2|
|`(?U).*`|ungreedy||3|
|`(?U).*?`|greedy|`ABCDE`|3|

> **a\***: Zero or more of a  
> **a+**: One or more of a  
> **U** modifier: Ungreedy. The match becomes lazy by default. Now a ? following a quantifier makes it greedy  

### What is the best Regular expressions for WebaParser measure to fetch a whole contents?
#### 1. Online tool for testing
[https://regex101.com/](https://regex101.com/)  
FLAVOR `PCRE(PHP <7.3)` FUNCTION `Match` REGEX FLAGS `none`  
> [PCRE in the Rainmeter](https://github.com/rainmeter/rainmeter/blob/master/Library/pcre/pcre.h) not PCRE2  

#### 2. Sample text
(300 byte, LF)  
```txt
Rainmeter allows you to display customizable skins on your desktop, from hardware usage meters to fully functional audio visualizers.
You are only limited by your imagination and creativity.


Rainmeter is open source software distributed free of charge under the terms of the GNU GPL v2 license.
xyz
```

#### 3. Results

**Capture with `()`**
|RegExp|steps|
|:----------|:--:|
|`(?siU)^(.*)$`|607|
|`(?siU)^(.*?)$`|7|
|`(?s)^(.*)$`|7|
|`(?s)^(.*?)$`|607|
|`^([\s\S]*)$`|6|
|`^([\s\S]*?)$`|606|
|`\A([\s\S]*)\Z`|6|
|`\A([\s\S]*?)\Z`|606|
|`([\s\S]*)`|4|
|`(?s)(?(?=.)(.+))`|10|
|`(?s)^(?(?=.)(.+))$`|12|

**Non-Capture**
|RegExp|steps|
|:----------|:--:|
|`(?siU)^.*$`|305|
|`(?siU)^.*?$`|5|
|`(?s)^.*$`|5|
|`(?s)^.*?$`|305|
|`^[\s\S]*$`|4|
|`^[\s\S]*?$`|304|
|`\A[\s\S]*\Z`|4|
|`\A[\s\S]*?\Z`|304|
|`[\s\S]*`|2|
|`(?s)(?(?=.).+)`|8|
|`(?s)^(?(?=.).+)$`|10|

> **(?siU)**  
> **s** modifier: single line. Dot matches newline characters  
> **i** modifier: insensitive. Case insensitive match (ignores case of [a-zA-Z])  
> **U** modifier: Ungreedy. The match becomes lazy by default. Now a ? following a quantifier makes it greedy  

> Steps by step **Regex debugger** on [https://regex101.com/](https://regex101.com/)  

Basically, it desn't be required to use the capture expression `()` in the WebParser measure to get the all strings.  
`(?s)^.*$` and `^[\s\S]*$` are faster than others.
```ini
[MeasureParent]
Measure=WebParser
URL=https://example.com/
RegExp=^[\s\S]*$
```

#### 4. References
> [PCRE Regex Cheatsheet](https://www.debuggex.com/cheatsheet/regex/pcre)  
> [WebParser measure](https://docs.rainmeter.net/manual/measures/webparser/), [Resources for regular expressions](https://docs.rainmeter.net/manual/skins/option-types/#Resources) - Rainmeter Docs  
> [PCRE backreference (backtrack|backtracking)](https://www.google.com/search?q=PCRE%20backreference%20(backtrack|backtracking)&hl=en&nfpr=1&lr=lang_en) - Google search   


