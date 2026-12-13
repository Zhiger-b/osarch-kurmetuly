# Lab 7 — CLI dojo

Pair: Bolat Zhiger      Driver first half: Bolat Zhiger
Machine: PC
Date: 13.12.2026

## What I did

|#|Challenge|Command|Est. time|
|---|---|---|---|
|1|Print the current directory|`cd`|00:10|
|2|Show computer name and account|`hostname & whoami`|00:35|
|3|Create both folders with one command|`mkdir C:\dojo\logs\old C:\dojo\backup`|01:25|
|4|Create notes.txt with text and time|`(echo dojo started& time /t) > C:\dojo\notes.txt`|03:30|
|5|Show the full path of ping|`where ping`|04:00|
|6|Show only IPv4, gateway and DNS|`ipconfig /all \| findstr /i /c:"IPv4" /c:"Default Gateway" /c:"DNS Servers"`|08:10|
|7|Save processes and count lines|`tasklist > C:\dojo\procs.txt & find /c /v "" C:\dojo\procs.txt`|09:55|
|8|Start Notepad and end it by PID|`start notepad`, `tasklist /fi "imagename eq notepad.exe"`, `taskkill /pid 1234`|12:30|
|9|Print ERROR lines|`findstr "ERROR" C:\dojo\app.log`|13:30|
|10|Count non-INFO lines|`findstr /v "INFO" C:\dojo\app.log \| find /c /v ""`|16:05|
|11|Back up app.log and compare sizes|`copy C:\dojo\app.log C:\dojo\backup\ & dir C:\dojo\app.log C:\dojo\backup\app.log`|18:20|
|12|Save the dir error silently|`dir C:\nothing-here >nul 2>C:\dojo\errors.txt`|20:25|
|13|Check the gateway|`ping -n 1 192.168.1.1 \| find "TTL=" >nul && echo gateway OK \| echo gateway DOWN`|25:35|
|14|Find user1 with line numbers|`findstr /n /i "user1" C:\dojo\app.log`|28:20|
|15|Sort scores from high to low|`powershell -c "gc C:\dojo\scores.txt \| sort {[int](-split $_)[-1]} -Descending"`|33:30|
|16|List processes over 50 MB|`tasklist /fi "memusage gt 51200"`|35:35|
|17|Find the process on port 135|`netstat -ano -p tcp \| findstr /c:":135 " \| findstr "LISTENING"`, `tasklist /svc /fi "pid eq 1234"`|39:45|
|18|Add dojo.test, test, undo, test|`copy C:\Windows\System32\drivers\etc\hosts C:\dojo\hosts.bak`, `(echo.& echo 127.0.0.1 dojo.test)>> C:\Windows\System32\drivers\etc\hosts`, `ping -n 1 dojo.test`, `copy /y C:\dojo\hosts.bak C:\Windows\System32\drivers\etc\hosts`, `ipconfig /flushdns`, `ping -n 1 dojo.test`|48:00|
|19|List all files with sizes|`for /r C:\dojo %f in (*) do @echo %~zf bytes %f`|51:05|
|20|Mirror logs and check exit codes|`echo test> C:\dojo\logs\new.txt`, `robocopy C:\dojo\logs C:\dojo\backup\logs /mir /log:C:\dojo\robocopy.log`, `echo %errorlevel%`, `del C:\dojo\logs\new.txt`, `robocopy C:\dojo\logs C:\dojo\backup\logs /mir /log+:C:\dojo\robocopy.log`, `echo %errorlevel%`, `robocopy C:\dojo\logs C:\dojo\backup\logs /mir /log+:C:\dojo\robocopy.log`, `echo %errorlevel%`|60:20|

## Evidence

- [evidence/screenshots](evidence/screenshots) — The screenshots of challenges
- [evidence/output-all-challenges.txt](evidence/output-all-challenges.txt) — The screenshots of challenges
