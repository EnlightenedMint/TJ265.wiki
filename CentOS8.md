### nmcli:
Setting/changing an IPv4 addr:
1. `sudo nmcli con edit ens192`

2. `remove ipv4.addresses`

3. `set ipv4.addresses 10.0.0.5.234/24`

4. `save`

5. `activate`

6. `quit`

7. `ip a` - ensure IP was changed