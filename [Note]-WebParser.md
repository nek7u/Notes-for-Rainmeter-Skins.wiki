### Downloader and Parser    

<br>

#### **Download Mode**  

Requires `Download=1` option is set and `RegExp=...` option is **not** set to use **Downloader mode**.  

Name|Value
:-|:-
Available options|URL, UpdateRate, <br>Download, DownloadFile, ProxyServer, <br>FinishAction, OnConnectErrorAction, OnDownloadErrorAction, <br>[General Measure Options](https://docs.rainmeter.net/manual/measures/general-options/)
HTTP Request Method|GET
HTTP Version|HTTP/1.1
HTTP Request Headers|Accept:          \*/\*<br>UA-CPU:          AMD64<br>Accept-Encoding: gzip, deflate<br>User-Agent:      Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 10.0; Win64; x64; Trident/7.0)<br>Host:            example.com<br>Connection:      Keep-Alive

* We can not set any HTTP request headers.  
* `Accept-Encoding: gzip, deflate` header is useful for reducing server side network traffic.  
* `User-Agent` and `UA-CPU` depend on the environment.  


<p><br></p>

#### **Parse Mode (Fetch)**  

Requires `RegExp=...` option to use **Parser mode**.  

Name|Value
:-|:-
Available options|URL, UpdateRate, <br>RegExp, StringIndex, StringIndex2, DecodeCharacterReference, DecodeCodePoints, <br>Debug, Debug2File, ErrorString, LogSubstringErrors, CodePage, ProxyServer, <br>UserAgent, Header, Flags, ForceReload, <br>FinishAction, OnConnectErrorAction, OnRegExpErrorAction, <br>[General Measure Options](https://docs.rainmeter.net/manual/measures/general-options/)
HTTP Request Method|GET
HTTP Version|HTTP/1.1
HTTP Request Headers|User-Agent:   Rainmeter WebParser plugin<br>Host:         example.com

* [wininet](https://learn.microsoft.com/windows/win32/api/wininet/) cache location is `C:\Users\%UserName%\AppData\Local\Microsoft\Windows\INetCache`  
* [WebParser](https://docs.rainmeter.net/manual/measures/webparser/) cache location is `C:\Users\%UserName%\AppData\Local\Temp\Rainmeter-Cache`  
* We can set HTTP request [headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) excepting [`Accept-Encoding`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Encoding) header. WebParser can not parse a encoded data.  

<p><br></p>

```ini
[sWebParser]
Measure=WebParser
URL=https://www.example.com/
RegExp=\A[\s\S]*\z
Flags=Resync | NoCookies
Header=Connection: close
Header2=DNT: 1
Header3=Sec-GPC: 1
UserAgent=Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/120.0
OnConnectErrorAction=...
OnRegExpErrorAction=...
FinishAction=...
```
**Q. Why should it be set `Connection: close` header?**  
**A. Setting header `Connection: close` on a WebParser measure is nice to HTTP/1.1 server and client.**  
* If `Connection: close` header is NOT set on the WebParser measure, `Connection: keep-alive` mode is adopted by default. The network connection (TCP) will be kept 60 - 100 seconds from the last transaction.  
* If `Connection: close` header is set on the WebParser measure, the network connection (TCP) will be immediately disconnected after the last transaction.  

<p><br></p>

> The **Connection** general header controls whether the network connection stays open after the current transaction finishes. If the value sent is `keep-alive`, the connection is persistent and not closed, allowing for subsequent requests to the same server to be done. - [HTTP Header Connection](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Connection) (MDN Web Docs)  

* HTTP Header `Connection` would be set as both request header and response header.  
* HTTP Header `Connection: keep-alive` is set  by default in HTTP/1.1 servers.  
* HTTP Header `Connection: keep-alive` mechanism is designed for a web browser. (html, css, image, script etc. are transferred in the same connection)  



<p><br></p>



> [WebParser measure](https://docs.rainmeter.net/manual/measures/webparser/) (Rainmeter Documentation)  
> [wininet.h](https://learn.microsoft.com/windows/win32/api/wininet/), [InternetOpenUrlA function](https://learn.microsoft.com/windows/win32/api/Wininet/nf-wininet-internetopenurla) (Microsoft Learn)  
> [HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) (MDN Web Docs)  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

### WebParser RegExp option

```ini
[MeasureParent]
Measure=WebParser
URL=https://example.com/
RegExp=\A[\s\S]*\z
```

**`.*` and `.+` are greedy by default.**
Test string `ABCDEFGHIJKLMNOPQRSTUVWXYZ` by <https://regex101.com/>  
|RegExp|-|match|steps|
|:--|:--:|:--|:--:|
|`.*`|greedy|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|2|
|`.*?`|ungreedy||2|
|`(?U).*`|ungreedy||3|
|`(?U).*?`|greedy|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|3|

|RegExp|-|match|steps|
|:--|:--:|:--|:--:|
|`(?siU)^.*$`|ungreedy|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|31|
|`(?si)^.*$`|greedy|`ABCDEFGHIJKLMNOPQRSTUVWXYZ`|5|

> **a\***: Zero or more of a  
> **a+**: One or more of a  
> **U** modifier: Ungreedy. The match becomes lazy by default. Now a ? following a quantifier makes it greedy  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>


**What is the best regular expressions for WebaParser measure to fetch a whole contents?**

1. Online tool for testing
[https://regex101.com/](https://regex101.com/)  
FLAVOR `PCRE(PHP <7.3)` FUNCTION `Match` REGEX FLAGS `none`  
> [PCRE in the Rainmeter](https://github.com/rainmeter/rainmeter/blob/master/Library/pcre/pcre.h) not PCRE2  

2. Sample text
(300 byte, LF)  
```txt
Rainmeter allows you to display customizable skins on your desktop, from hardware usage meters to fully functional audio visualizers.
You are only limited by your imagination and creativity.


Rainmeter is open source software distributed free of charge under the terms of the GNU GPL v2 license.
xyz
```

3. Results

**Capture with `()`** and **Non-Capture**
|RegExp|steps||RegExp|steps|
|:----------|:--:|:--:|:----------|:--:|
|`(?siU)^(.*)$`|607||`(?siU)^.*$`|305|
|`(?siU)^(.*?)$`|7||`(?siU)^.*?$`|5|
|`(?s)^(.*)$`|7||`(?s)^.*$`|5|
|`(?s)^(.*?)$`|607||`(?s)^.*?$`|305|
|`^([\s\S]*)$`|6||`^[\s\S]*$`|4|
|`^([\s\S]*?)$`|606||`^[\s\S]*?$`|304|
|`\A([\s\S]*)\z`|6||`\A[\s\S]*\z`|4|
|`\A([\s\S]*?)\z`|606||`\A[\s\S]*?\z`|304|
|`([\s\S]*)`|4||`[\s\S]*`|2|
|`(?s)(?(?=.)(.+))`|10||`(?s)(?(?=.).+)`|8|
|`(?s)^(?(?=.)(.+))$`|12||`(?s)^(?(?=.).+)$`|10|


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
RegExp=\A[\s\S]*\z
```

4. References
> [PCRE Regex Cheatsheet](https://www.debuggex.com/cheatsheet/regex/pcre)  
> [WebParser measure](https://docs.rainmeter.net/manual/measures/webparser/), [Resources for regular expressions](https://docs.rainmeter.net/manual/skins/option-types/#Resources) - Rainmeter Docs  
> [PCRE backreference (backtrack|backtracking)](https://www.google.com/search?q=PCRE%20backreference%20(backtrack|backtracking)&hl=en&nfpr=1&lr=lang_en) - Google search   


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>
