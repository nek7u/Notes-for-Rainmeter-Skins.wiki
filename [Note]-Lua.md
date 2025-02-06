Rainmeter is implementing Lua 5.1.

<!-- **`http://lua-users.org`** site is down from year 2024.  -->

**Learn**
* [Lua Basics Tutorial](https://www.tutorialspoint.com/lua/lua_overview.htm)
* [Tutorial Directory](http://lua-users.org/wiki/TutorialDirectory)

**Documentation**
* [Lua Scripting](https://docs.rainmeter.net/manual/lua-scripting/) - Rainmeter Docs  
* [Lua 5.1 Reference Manual](https://www.lua.org/manual/5.1/)  
* [LuaDirectory](http://lua-users.org/wiki/LuaDirectory) 
* [Date and Time Format](https://www.lua.org/pil/22.1.html) 
* [Lua 5.1 Quick Reference (PDF)](https://github.com/nek7u/Notes-for-Rainmeter-Skins/raw/main/m/Lua/luarefv51.pdf)

**Code Search**
* [Sample Code](http://lua-users.org/wiki/SampleCode)
* [Lua](https://gist.github.com/search?q=language%3ALua) - GitHub Gist
* [time - search](https://gist.github.com/search?l=Lua&q=time) - GitHub Gist

**Code Optimization**
* [Lua Performance](https://springrts.com/wiki/Lua_Performance)

**Tools**
* [Lua OneCompiler](https://onecompiler.com/lua/)  
* [Online Lua](https://www.tutorialspoint.com/execute_lua_online.php)  

**Q&A**
* [lua](https://stackoverflow.com/questions/tagged/lua)  - Stack Overflow
* [lua-table](https://stackoverflow.com/questions/tagged/lua-table)  - Stack Overflow
* [lua-patterns](https://stackoverflow.com/questions/tagged/lua-patterns)  - Stack Overflow
* [Lua Scripting](https://forum.rainmeter.net/viewforum.php?f=99) - Rainmeter Forums

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

[Pattern Match Functions](https://fhug.org.uk/kb/kb-article/understanding-lua-patterns/#ftoc-heading-2)  
string.find, string.match, string.gmatch, string.gsub
|exp|description|characters|
|:-:|:-|:-|
|`.`|any character||
|`%a`|any letter|ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz|
|`%b`|`%b()` `%b""` `%b<>`|See http://www.lua.org/pil/20.2.html|
|`%c`|any control character||
|`%d`|any digit|0123456789|
|`%l`|any lowercase letter|abcdefghijklmnopqrstuvwxyz|
|`%p`|any punctuation character|!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~|
|`%s`|any whitespace character||
|`%u`|any uppercase letter|ABCDEFGHIJKLMNOPQRSTUVWXYZ|
|`%w`|any alphanumeric character|0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz|
|`%x`|any hexadecimal digit||
|`%z`|the byte value zero||

`%A` any non-letter.  
To make `^$()%.[]*+-?` literal use `%` like `%^`.

> [Patterns Tutorial](http://lua-users.org/wiki/PatternsTutorial)  
> [Frontier Pattern](http://lua-users.org/cgi-bin/wiki.pl?action=search&string=FrontierPattern&body=1)  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>
