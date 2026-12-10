# Task 1: lab setup(pre-req)
<img width="1552" height="1480" alt="image" src="https://github.com/user-attachments/assets/eea05faa-2173-462e-a5f9-942e8d6a2ec0" />
## Probes: 
- Probing into port 88 ensures that the host has Kerberos open, allowing us to work on Kerberoasting and forging our own golden tickets
- Probing into port 389 lets us know that LDAP is open on that port, meaning we can do enumeration of the AD.
- Probing into port 445 gives us SMB access for payload staging &/ exection.

## Handwritten network map (very poorly):
<img width="1404" height="2008" alt="image" src="https://github.com/user-attachments/assets/2fbf892e-bb28-414c-9aa9-f03eb3c0819d" />


# Task 2: Kerberos (pre-req)
For drawing the three step dance, I decided to save both my and y'alls eyes from me having to try to draw that out via my trackpad, so i ended up just using google draw so I could understand what I've written down the line:
<img width="960" height="720" alt="image" src="https://github.com/user-attachments/assets/755e1d01-8b7f-4462-8a0d-8fd49a987f6e" />

As for the question, the PAC claims who the ticket is (group membership, uid, validity period), and is signed by the krdc. Any domain user will be able to kerberoast, as any user is able to request a service ticket,  which will be signed & encrypted by the hash of the SPN’s password.



# Task 3: Establishing Foothold (Req)
<img width="2042" height="850" alt="image" src="https://github.com/user-attachments/assets/33a7ab89-ad8c-4f43-b324-6bc67137a89c" />
For access, I ended up using the standard meterpreter reverse_tcp payload attached at port 4567.

# Task 5: Hash breakdown (Req)
## Hash 1: svc_sql
$krb5tgs (hash token format) $23 (etype) $*svc_sql (account name) $ws08.local (realm) $MSSQLSvc/ws08-sql.ws08.local:1433@ws08.local* (spn this ticket was generated for )$D85350F97B7ED2A92CD115C938718FF2(checksum) $123456789ABCDEF<Shortened for readability sake> (encrypted blob, key using the SPN account)

## Hash 2: svc_iis 
$krb5tgs(token type)$23(etype)$*svc_iis(account name)$ws08.loca(realm)[l$HTTP/intranet.ws08.local@ws08.local*(spn](about:blank) that this ticket was generated for) $864415EAC111B74CE27F2D063303B8D2(checksum)$abcdef<shortened for readability>(encrypted blob using the spn password)

## Hash 3: svc_backup
$krb5tgs(token type)$23(etype)$*svc_backup(account name)$ws08.local([realm_$HTTP/ws08-backup.ws08.local@ws08.local*(spn](about:blank) this ticket was generated for )$5A17FD81A993C83D2491F66CDFA38505(hash)$abcdef<shortened for readability>(encrypted blob using the spn’s account password)

# Task 6 (Req)
<img width="2042" height="812" alt="image" src="https://github.com/user-attachments/assets/dc2dad61-bc4d-4bdd-a355-b3c2ccb8363e" />
Passwords:
`Svc_iis:chocolate1!`
`Svc_backup:trustno1!`

# Task 7 (Elec)
```
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:194b9b8917e7cbf0cd8dbbaeafd99d5c:::
krbtgt:aes128-cts-hmac-sha1-96:4fc93834568e123da78153f7c741b79c
krbtgt:aes256-cts-hmac-sha1-96:e6c098c63b3bdda30bfc64da76890b37dd10608adc2fb556feb534b921ca2e30
krbtgt:0x17:194b9b8917e7cbf0cd8dbbaeafd99d5c
WS08-DC$:1001:aad3b435b51404eeaad3b435b51404ee:14a4790a090a21e905b4cd11967b84dd:::


svc_backup:0x14:bd2f44ff2ca947192b368473be6de628756b9eb793a1a587118acbbf25abd8ab
svc_backup:0x13:817bf34784e8d33419f7d0454b83a366
svc_backup:aes256-cts-hmac-sha1-96:186d8ae2b1de242c1dcb26e1fdf81e32e7f95650b3cca1f06ace9826ebdb4332
svc_backup:aes128-cts-hmac-sha1-96:d2e524deca867974fa78df73b9c447bb
svc_backup:0x17:8d7d16aaca4ce189e04f3155e704fafe
svc_backup:1107:aad3b435b51404eeaad3b435b51404ee:8d7d16aaca4ce189e04f3155e704fafe:::
WS08-DC$:aes256-cts-hmac-sha1-96:6aeaff68357aea217ac90d7591c108a0ba45f679b9650fb511718b6674dff2f7
WS08-DC$:aes128-cts-hmac-sha1-96:70f51467d70519e224194624c6ad194b
WS08-DC$:0x17:14a4790a090a21e905b4cd11967b84dd
```
DCSync traffic is harder to spot because it’s traffic is identical to what domain controllers do to sync with each other. It’s not actively running code on the DC, just instead asking it to do what it already does. The largest telltale is that the requester of the sync isn’t a DC.

# Task 8 (Req)
<img width="2047" height="1899" alt="image" src="https://github.com/user-attachments/assets/fecbbe26-1c00-447f-9951-bb240519a233" />

# Task 9 (Elec)
<img width="2046" height="700" alt="image" src="https://github.com/user-attachments/assets/e8c69d7d-c643-4ecd-a0e0-49d4b237dbd8" />

##Golden Tickets vs Silver tickets:
Golden tickets are similar to a universal nfc tag, while silver tickets are analagous to finding a singular skeleton key randomly. Both will give you unambiguous access to the hosts that they can touch, however golden tickets can by nature touch more than silver can. This increased access that golden tickets bring can come at a cost, however. Because golden tickets only forge a TGT, they still have to talk to the KDC every time they want to generate a service ticket, leaving the opportunity for more logs to be generated. Silver tickets, however, are forged service tickets, and don't have to interact with the KDC at all. This means that Silver tickets have increased stealth, at the cost of breadth of access.  
# Task 10 (Elec)

# Task 11 (Req)
# Task 13 (Req)