# Documentation of LivingOffTheLand Binaries (LOLbins) based off of advisories 
| Binary Name | Path | Intended Use | Abusable Use | Applicable MITRE ATT&CK & ID | Mentioned In |
| :---: | :---: | :--- | :--- | :--- | --- | 
| cmd | `C:\Windows\System32\cmd.exe` | Opening New instances of a command prompt. | adding, retreving, and executing content to/from a ADS, downloading/uploading files to a WebDAV server | T1564.004, T1059.003, T1105, T1048.003 | Both | 
| certutil | `C:\Windows\System32\certutil.exe` | Display and Manage CA | Can allow for an alternative method of downloading/retrieving files, retrieving data in alternative data streams, and encoding/decoding to different formats | T1105, T1564.004, T1027.013, T1140 | Mentioned in both. |
| dnscmd | `C:\Windows\System32\dnscmd.exe` | Modify, and manage DNS servers | enumeration of DNS zones, and possible DLL injection | T1590.002, T1543.003 | both|
| ldifde | `c:\Windows\System32\ldifde.exe` | create,modify,deleting LDAP objects | alternate methods of downloading files | T1105 | Both |
| makecab | `c:\Windows\System32\makecab.exe` | compress/package files into a cabinet (.cab) | hiding compressed data in ADS, executing makecab commands, alternative downloading method  | T1564.004, T1105, T1036  | both |
| net | `c:\Windows\System32\net.exe` | manage aspects of the computer, (users, services, networking) | enumeration of accounts and services | T1590.005,T1591.004 | both |
| netsh | `c:\Windows\System32\netsh.exe` | manage/configure network interfaces | persistent proxy dll execution | T1546.007 | both |
| nltest | `c:\Windows\System32\nltest.exe` | testing and troubleshooting ADDC connnections | enumeration of available DCs & mapping AD structure | T1590.004,T1591.004,T1590.001 | both |
| netstat | `c:\Windows\System32\NETSTAT.exe` | display connection & routing information | enumeration of ports, or any possible communications to exploit | T1590.003,T1590.006,  | both |
| ntdsutil | `c:\Windows\System32\ntdsutil.exe` | export aspects of the AD domain | dumping the NTDS database | T1003.003 | both |
| ping | `c:\Windows\System32\PING.exe` | testing network connections | enumeration of possible network | T1595.001 | both |
| PowerShell | `c:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` | similar to CMD.exe, create new instances of a shell |  adding, retreving, and executing content to/from a ADS, downloading/uploading files to a WebDAV server | T1564.004, T1059.003, T1105, T1048.003 | Both | 
| queser | `c:\Windows\System32\quser.exe` | querying information about user sessions on a RDP server  | Learning about user statistics / habits | T1591.004, T1592.004 | both |
| reg | `c:\Windows\System32\reg.exe` | manipulating the registry | exporting registry keys within a ADS, dumping hives to get password hashes | T1564.004, T1003.002 | both |
| systeminfo | `c:\Windows\System32\systeminfo.exe` | retrieving information about computers and configurations | enumerating system configurations | T1592.004 | both | 
