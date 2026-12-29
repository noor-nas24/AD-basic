if it give you an error for name when join device to domain do the following :

. On the Windows Server (PowerShell as Administrator), make sure DNS has your domain records:

powershell
```Get-DnsServerZone
ipconfig /registerdns
Restart-Service DNS
Restart-Service Netlogon
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.mydomain.local -Server 127.0.0.1
```

The zone list should include mydomain.local, and the last command should return your server's name.

. On Windows 10, test again:

powershell
```
ipconfig /flushdns
nslookup mydomain.local
```
