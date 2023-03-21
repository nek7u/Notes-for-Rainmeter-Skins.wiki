Rainmeter is implementing Lua 5.1.

* [Lua Basics Tutorial](https://www.tutorialspoint.com/lua/lua_overview.htm)
* [Tutorial Directory](http://lua-users.org/wiki/TutorialDirectory)

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>

String pattern matching, string.find, string.match, string.gmatch, string.gsub
|exp|description|characters|
|:-:|:-|:-|
|`.`|any character||
|`%a`|any letter|ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz|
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

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/Notes-for-Rainmeter-Skins/main/m/arrow_up.svg" /></a></p>
