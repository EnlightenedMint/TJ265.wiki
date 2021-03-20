### nmcli:
Setting/changing an IPv4 addr:
1. `sudo nmcli con edit ens192`

2. `remove ipv4.addresses`

3. `set ipv4.addresses 10.0.0.5.234/24`

4. `save`

5. `activate`

6. `quit`

7. `ip a` - ensure IP was changed


***

### Cockpit:
`systemctl enable --now cockpit.socket` - Enables the web console for the new feature.
* make sure to start it if it hasn't been already

`sudo dnf install cockpit-dashboard` - installs the dash. 
* must restart cockpit

Joining the Domain:
Click on the `Join Domain` link on the overview page then set up the details

* Add the admin account to the wheel (sudo) group with: `sudo usermod -aG wheel name.last-adm@domain.name`

Add machine to dash:
Install cockpit on CentOS7: `sudo yum install cockpit`

Go to the dashboard and the desired machine on the servers bar.
