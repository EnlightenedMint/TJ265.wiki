Networking Server Core:
`Powershell` - Open powershell

`Add-Computer -NewName dfs01-bryan -DomainName bryan.local -Credential bryan.briseno-adm@bryan.local` - Changes name and joins domain

`Shutdown /r /t 0` - Restart the machine to apply changes

`sconfig` - Open sconfig to set up the IP or leave as is to keep DHCP IP.

* Make sure to join DNS and add to MGMT