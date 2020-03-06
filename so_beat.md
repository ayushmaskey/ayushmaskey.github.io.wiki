## [beat](https://logz.io/blog/windows-event-log-analysis/)

* edit winlogbeat.yml 
https://www.elastic.co/guide/en/beats/winlogbeat/current/winlogbeat-configuration.html
```powershell
Get-EventLog *

winlogbeat.event_logs:
  - name: Application
    ignore_older: 72h
  - name: Security
  - name: System

add log types

```
* copy beats folder to c:\
```powershell
PowerShell.exe -ExecutionPolicy Unrestricted -File .\install-beat.ps1
```

* onion server
```bash
so-allow
option - b
ip of client
```

