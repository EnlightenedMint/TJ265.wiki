# Installing SNMP on fw01:
***
Open pfsense on browser (10.0.5.2) -> Services -> SNMP -> Fill out the settings and make sure to set C. String to SYS265/LAN interface name -> Make sure to bind it to the LAN!!!! -> Save -> Restart SNMP by clicking on the 'refresh' button near the question mark on the lines that says "Services / SNMP"
***
Disable SSH root on nmon: [Securing SSH](https://github.com/EnlightenedMint/TJ/wiki/Securing-SSH:-disable-remote-access-as-root)
SSH into (user)@hostname
***
Install snmp on nmon: `sudo yum install net-snmp-utils`
Snmpd (Snmp server) on web01: `sudo yum install net-snmp-utils net-snmp`
***
SNMP on AD: 
Roles + Features -> skip to features -> SNMP Service
SNMP tools on MGMT:
R + F -> Features -> Remote server adm tools -> Feature adm tools -> SNMP Tools 
Enable remote management on AD

***
Remote into AD from MGMT via PS: `Enter-PSSession -ComputerName ad01-bryan`
Set firewall rule to allow remote management: `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True`
***
SNMP Service Security Properties on AD01: Services -> SNMP -> properties -> Security -> Accept SNMP from these hosts: nmon01-bryan -> ADD community SYS265 -> Restart
***
Port listen: `sudo tcdump -i ens192 port 161 -c10 -AAA`