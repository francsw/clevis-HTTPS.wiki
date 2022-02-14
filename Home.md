Welcome to the clevis-HTTPS wiki!
## AWK
### grep and display certain columns
```
awk '/midnitemeerkats/ {print $1, $3, $7}' access.log
```
### Dealing with EPOC time, Squid access logs
```
TZ=America/Los_Angeles awk '/midnitemeerkats/ {print strftime("%T", $1), $3, $7}' access.log
```
- This sets the timezone

## Tools
### findbeacons.py
This (usually) means that you will see many requests to the same URL, at fairly consistent time intervals
```
./findbeacons.py  -i 5 -c 10 172.16.42.107 access.log
```

-i interval
-c 10 Minimum of 10 beacons
From host 
Filename


# PCAP file analysis
## Get just the IP's for hosts connecting to dest ip 167.172.201.123

```
tcpdump -n -r falsimentis.pcap dst host 167.172.201.123 | cut -d ' ' -f 3 | cut -d '.' -f 1-4 | sort -u
```

## Powershell
### Calculate hashes
```
 Get-FileHash -Algorithm md5 .\AnalyticsInstaller.exe
Get-FileHash -Algorithm sha256 .\AnalyticsInstaller.exe
```
## Add content to a file
```
Add-Content -Path C:\windows\system32\drivers\etc\hosts -Value "10.10.75.1  www1-google-analytics.com"
```
## Remove scheduled task
```
Unregister-ScheduledTask -TaskName "Analytics Backup"
```


# Python
## Serve a file with python
```
python3 -m http.server 8088
```
