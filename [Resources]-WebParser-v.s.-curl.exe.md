### WebParser Measure vs. RunCommand plugin + curl.exe[^1]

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
gzip not avairable | curl 7.55.1 (Windows) libcurl/7.55.1 | Windows 10 1909, Windows 11 21H2 (OS Build 22000.194)  
gzip avairable | curl 7.70.0 (x86_64-pc-win32) libcurl/7.70.0  

> [WebParser Measure](https://docs.rainmeter.net/manual/measures/webparser/), [RunCommand plugin](https://docs.rainmeter.net/manual/plugins/runcommand/) - Rainmeter Docs  
> [curl.exe for windows](https://curl.haxx.se/windows/)  

2020-05-28 Windows 10 1909  
2021-10-04 Windows 11 20H2 11.0.22000.194  
