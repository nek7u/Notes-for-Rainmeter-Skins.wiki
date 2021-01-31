```ini
[MeasureParent]
Measure=WebParser
URL=https://example.com/
RegExp=(?s)^.*$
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
`PCRE (PHP < 7.3)` `REGEX FLAGS: none`  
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

|RegExp=|capture|steps|
|:----------|:--:|:--:|
|`(?siU)^.*$`||305|
|`(?siU)^(.*)$`|:heavy_check_mark:|607|
|`(?siU)^.*?$`||5|
|`(?siU)^(.*?)$`|:heavy_check_mark:|7|
|`(?s)^.*$`||5|
|`(?s)^(.*)$`|:heavy_check_mark:|7|
|`(?s)^.*?$`||305|
|`(?s)^(.*?)$`|:heavy_check_mark:|607|
|`^[\s\S]*$`||4|
|`^([\s\S]*)$`|:heavy_check_mark:|6|
|`^[\s\S]*?$`||304|
|`^([\s\S]*?)$`|:heavy_check_mark:|606|
|`(?s)(?(?=.).+)`||8|
|`(?s)^(?(?=.).+)$`||10|
|`(?s)^((?(?=.).+))$`|:heavy_check_mark:|12|

> **(?siU)**  
> **s** modifier: single line. Dot matches newline characters  
> **i** modifier: insensitive. Case insensitive match (ignores case of [a-zA-Z])  
> **U** modifier: Ungreedy. The match becomes lazy by default. Now a ? following a quantifier makes it greedy  

> Steps by step **Regex debugger** on [https://regex101.com/](https://regex101.com/)  

Basically, it desn't required to use the capture expression `()` in the WebParser measure to get the all strings.  
`(?s)^.*$` and `^[\s\S]*$` are faster than others.
```ini
[MeasureParent]
Measure=WebParser
URL=https://example.com/
RegExp=(?s)^.*$
```

#### 4. References
> [PCRE Regex Cheatsheet](https://www.debuggex.com/cheatsheet/regex/pcre)  
> [WebParser measure](https://docs.rainmeter.net/manual/measures/webparser/) - Rainmeter Docs  
> [Resources for regular expressions](https://docs.rainmeter.net/manual/skins/option-types/#Resources) - Rainmeter Docs  
> [PCRE backreference (backtrack|backtracking)](https://www.google.com/search?q=PCRE%20backreference%20(backtrack|backtracking)&hl=en&nfpr=1&lr=lang_en) - Google search   


