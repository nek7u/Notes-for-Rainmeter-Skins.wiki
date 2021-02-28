### Topics  

* [How to reduce a cpu and memory usage of Rainmeter skins](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Reduce-a-cpu-and-memory-usage)  
* [Sections load order on Skin load](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Sections-load-order-on-Skin-load)  
* [Advanced Usage of Nesting Variables](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Advanced-Usage-of-Nesting-Variables)  
* [Some Rainmeter Skin codes](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/Some-Rainmeter-Skin-codes)  
* [What is the best Regular expressions for WebaParser measure to fetch a whole contents?](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-RegExp)  
* [WebParser measure and curl.exe features comparation](https://github.com/nek7u/Notes-for-Rainmeter-Skins/wiki/WebParser-v.s.-curl.exe)  

***

WebParser Measure vs. RunCommand plugin + curl.exe[^1]

||WebParser Measure|RunCommand plugin + curl.exe|
|:----------:|:----------:|:----------:|
|HTTP/HTTPS|:heavy_check_mark:|:heavy_check_mark:|
|HTTP GET request|:heavy_check_mark:|:heavy_check_mark:|
|HTTP POST request||:heavy_check_mark:|
|HTTP HEAD request||:heavy_check_mark:|
|HTTP Request Headers|:heavy_check_mark:|:heavy_check_mark:|
|Accept-Encoding: gzip, deflate||[^2]|
|UserAgent|:heavy_check_mark:|:heavy_check_mark:|
|Cookie||:heavy_check_mark:|
|via Proxy server|:heavy_check_mark:|:heavy_check_mark:|
|UTF-8|:heavy_check_mark:|:heavy_check_mark:|
|Response Header||:heavy_check_mark:|

[^1]: curl.exe need to be allowed to access network by Windows Defender Firewall.  
[^2]: curl.exe --compressed option  
gzip not avairable | curl 7.55.1 (Windows) libcurl/7.55.1 | Windows 10 1909  
gzip avairable | curl 7.70.0 (x86_64-pc-win32) libcurl/7.70.0  

> [WebParser Measure](https://docs.rainmeter.net/manual/measures/webparser/), [RunCommand plugin](https://docs.rainmeter.net/manual/plugins/runcommand/) - Rainmeter Docs  
> [curl.exe for windows](https://curl.haxx.se/windows/)  

2020-05-28 Windows 10 1909

